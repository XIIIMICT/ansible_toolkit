# Аудит ansible_toolkit по практикам Ansible

Дата: 2026-11-29

## Методика

Исследование проводилось через `uv` (без системного Python/pip):

```shell
uv sync --frozen
uv run ansible-galaxy install -r requirements.yaml
uv run ansible-lint --show-relpath
uv run yamllint .
uv run ansible-playbook --syntax-check playbooks/vds_deb.yaml
uv run ansible-playbook --syntax-check playbooks/wsl_arch.yaml
```

Результат формальных проверок:

- `ansible-lint`: **0 ошибок, 0 предупреждений** (39 файлов, профиль `production`).
- `yamllint`: **0 замечаний**.
- `--syntax-check` для обоих плейбуков: **OK**.

То есть с точки зрения синтаксиса и стандартных правил линтера проект чистый. Ниже — то, что линтеры не видят: семантика, идемпотентность, безопасность и соответствие заявленным целям (VDS на Ubuntu + WSL на Arch).

---

## Общий вердикт

Конфигурация написана аккуратно: FQCN везде, есть `assert` на ОС и обязательные переменные, `validate` для sshd, control persist, зафиксированные версии части зависимостей. Но есть **четыре критичные проблемы**, из-за которых заявленный сценарий ломается:

1. Созданный пользователь не может залогиниться по ключу и не может сделать `sudo` — VDS блокируется после первого же успешного запуска.
2. `PasswordAuthentication no` не полностью отключает парольную аутентификацию.
3. Настройка PATH для `pay-respects` в fish применяется к root, а не к пользователю — утилита остаётся неактивной.
4. Поддержка `delete: true` для правил ufw объявлена комментарием, но не реализована — удалённые из списка правила остаются в фаерволе.

---

## Критично

### C1. `user_setup` создаёт пользователя без ключа и без пароля → потеря доступа к VDS

**Где:** `roles/user_setup/tasks/main.yml:9-23`, `inventory/group_vars/all/vars.yaml:2`, `inventory/group_vars/vds_deb.yaml:20`, `playbooks/vds_deb.yaml:29`.

**Что происходит:**

- `ansible.builtin.user` создаёт `scorpion` без `password` и без `key` — аккаунт заблокирован для парольного входа.
- `community.general.sudoers` настроен с `nopassword: false`, то есть `sudo` требует пароль, которого у пользователя нет.
- В `group_vars/all` жёстко задано `ansible_user: "{{ scorpion_user.name }}"`, а `sshd_disable_password_auth: true` отключает парольный вход.
- Ни в одной роли нет `ansible.posix.authorized_key` (проверено grep'ом по всему репозиторию).

**Последствия:**

- Первый запуск работает только с `-u root` (как в README). Второй запуск без `-u root` падает ещё на сборке фактов: пользователь `scorpion` не имеет ни ключа, ни пароля.
- Даже если ключ бы был, `--ask-become-pass` не сработает: пароль пользователю не задан.
- `sshd` перезагружается в конце плейбука, ufw включается до этого — окно для отката остаётся только до финального сброса handler'ов, но после плейбука доступ потерян.

**Как исправить (минимум):**

```yaml
- name: Install SSH key for the user
  ansible.posix.authorized_key:
    user: "{{ user_setup_name }}"
    key: "{{ user_setup_ssh_public_key }}"
    state: present
```

Плюс один из вариантов для sudo: задать `password` через vault, либо `nopassword: true` в `community.general.sudoers`, либо выдать права только на нужные команды. Также стоит вынести `ansible_user` из `group_vars/all` в `host_vars`/`group_vars` конкретного хоста и добавить отдельную bootstrap-стадию под `root`, либо явно документировать, что `-u root` обязателен при каждом первом запуске нового хоста.

---

### C2. Отключение парольной аутентификации неполное

**Где:** `roles/sshd/tasks/main.yml:12-19`.

`PasswordAuthentication no` не отключает `KbdInteractiveAuthentication`, который в современном OpenSSH включён по умолчанию. При `UsePAM yes` (стандарт на Ubuntu) пользователь всё равно получает приглашение ввода пароля через keyboard-interactive. Отдельно отключённый `Include /etc/ssh/sshd_config.d/*.conf` здесь помогает (убирает `50-cloud-init.conf` с `PasswordAuthentication yes`), но не решает проблему PAM.

**Как исправить:** добавить такую же задачу `lineinfile` для `KbdInteractiveAuthentication no` и проверять итог через `sshd -T` (в идеале — отдельной задачей с `command` + `assert`).

---

### C3. `pay-respects` для fish(): PATH пишется в конфиг root

**Где:** `roles/pay_respects/tasks/main.yml:59-64`, `roles/shell_fish/files/config.fish:7-9`.

```yaml
- name: Add pay-respects to PATH (fish)
  ansible.builtin.command: fish -c "fish_add_path {{ pay_respects_bin_path }}"
```

Плейбук выполняется с `become: true`, а у задачи нет `become_user`. Команда запускается от root и меняет `/root/.config/fish/fish_variables`, а не `~/.config/fish/fish_variables` пользователя `scorpion`.

В итоге на VDS бинарник лежит в `/home/scorpion/.local/bin/pay-respects`, но не в PATH пользователя. Условная строка в `config.fish` (`if type -q pay-respects`) всегда ложна → `pay-respects fish --alias | source` никогда не выполняется. Заявленный функционал "Pay Respects для Fish" не работает.

Дополнительно: `changed_when: rc == 0` означает "всегда изменено", а `failed_when: false` скрывает реальные ошибки.

**Как исправить:** не выполнять команду от root. Либо добавить `become: true` + `become_user: "{{ pay_respects_user }}"` с правильным `HOME`, либо (лучше) писать путь в отдельный файл `~/.config/fish/conf.d/pay-respects.fish` через `ansible.builtin.copy`/`lineinfile` с `owner: "{{ pay_respects_user }}"`. Это даст нормальную идемпотентность.

---

### C4. Комментарий про `delete: true` для ufw — неработающая функция

**Где:** `inventory/group_vars/vds_deb.yaml:31`, `roles/ufw/tasks/main.yml:29-39`.

```yaml
- { rule: limit, name: "OpenSSH" } # delete: true to delete rule
```

Задача передаёт в `community.general.ufw` только `rule/name/port/proto/from_ip/to_ip/direction`. Параметр `delete` туда не попадает. У модуля он есть (документация явно предупреждает: просто удаление правила из списка задач оставляет порт открытым).

**Последствия:** если убрать правило из `ufw_rules`, оно останется в фаерволе навсегда — потенциально открытый порт.

**Как исправить:**

```yaml
- name: Configure ufw rules
  community.general.ufw:
    rule: "{{ item.rule }}"
    name: "{{ item.name | default(omit) }}"
    port: "{{ item.port | default(omit) }}"
    proto: "{{ item.proto | default(omit) }}"
    from_ip: "{{ item.from_ip | default(omit) }}"
    to_ip: "{{ item.to_ip | default(omit) }}"
    direction: "{{ item.direction | default(omit) }}"
    delete: "{{ item.delete | default(false) }}"
  loop: "{{ ufw_rules }}"
```

---

## Высокая важность

### H1. Клиентская часть SSH заявлена, но не реализована

**Где:** `inventory/group_vars/all/vars.yaml:26-28`, `roles/ssh_client/tasks/main.yml` (полностью), `README.md:20`.

Переменные `ssh_client_vds_host`, `ssh_client_vds_user`, `ssh_client_vds_identity_file` определены, но **нигде не используются** (grep подтверждает: только объявление). Роль `ssh_client` лишь копирует всё содержимое `~/.ssh` на целевую машину. Никакого `~/.ssh/config` с алиасом на VDS не создаётся.

По сути "client-side SSH setup" из README отсутствует. Если это было задумано, нужно добавить задачу с `ansible.builtin.blockinfile` или `template` в `~/.ssh/config`, например:

```
Host vds
    HostName {{ ssh_client_vds_host }}
    User {{ ssh_client_vds_user }}
    IdentityFile {{ ssh_client_vds_identity_file }}
```

Если же задумки не было — удалите неиспользуемые переменные, чтобы не вводить в заблуждение.

### H2. Ветка `pay-respects` для Arch — мёртвый код; зависимость `jahrik.yay` не используется

**Где:** `roles/pay_respects/tasks/main.yml:41-48`, `playbooks/wsl_arch.yaml:19-24`, `requirements.yaml:3`.

Условная ветка `ansible_facts['pkg_mgr'] == 'pacman'` внутри роли `pay_respects` никогда не выполняется: роль `pay_respects` не включена в `playbooks/wsl_arch.yaml`, а в VDS-плейбуке `pkg_mgr == apt`. Следовательно:

- Роль `jahrik.yay` из `requirements.yaml` ни разу не вызывается — лишняя зависимость (и при этом не закреплённая на тег/коммит, т.к. стоит `main`).
- На WSL `pay-respects` не устанавливается, хотя `config.fish` на него ссылается и README обещает поддержку Fish/Bash.
- Если цель — единый набор ролей на обе ОС, добавьте `pay_respects` в `wsl_arch.yaml`. Если нет — уберите мёртвую ветку и зависимость.

### H3. Fail2Ban может не видеть логи SSH

**Где:** `roles/fail2ban/defaults/main.yml:4`, `roles/fail2ban/templates/jail.local.j2:14`.

`logpath = /var/log/auth.log`. На свежих Ubuntu (24.04+, особенно cloud/minimal-образы) rsyslog может отсутствовать, и `/var/log/auth.log` не создаётся — логи живут только в journald. Fail2Ban тогда не банит ничего, хотя конфиг применяется успешно.

Рекомендация: либо явно ставить `rsyslog` и проверять файл задачей `stat`, либо использовать `backend = systemd` с `journalmatch = _SYSTEMD_UNIT=ssh.service + _COMM=sshd`.

### H4. `allowipv6 = false` при IPv6-слушающем sshd

**Где:** `roles/fail2ban/defaults/main.yml:8`.

Запрет банов IPv6 означает, что при наличии IPv6-адреса злоумышленник может обойти бан, подключившись по IPv6. Если IPv6 на VDS не используется — явно отключите его и в sshd (`AddressFamily inet`), и в ufw. Если используется — поставьте `allowipv6 = true`/`auto`.

### H5. Состояние сервисов не гарантируется

**Где:** `roles/fail2ban/handlers/main.yml`, `roles/sshd/handlers/main.yml`, `roles/ufw/tasks/main.yml:41-43`.

- Fail2Ban запускается **только через handler**, то есть только при изменении шаблона. Если сервис остановлен/отключён, а конфиг не менялся — плейбук его не поднимет.
- Для sshd нет задачи, гарантирующей `state: started, enabled: true`.
- ufw включается задачей — это нормально.

Лучшая практика: разделить «конфигурацию» и «состояние»:

```yaml
- name: Ensure fail2ban is running and enabled
  ansible.builtin.service:
    name: fail2ban
    state: started
    enabled: true
```

А в handler оставить только `restarted` при изменении конфига. Аналогично для sshd.

### H6. Docker установлен, но пользователь не добавлен в группу

**Где:** `playbooks/vds_deb.yaml:27`, `inventory/group_vars/vds_deb.yaml:35`.

`docker_users: []` — пользователь `scorpion` не сможет запускать `docker` без sudo. README заявляет "Docker setup". Если это сделано намеренно — ок, но тогда стоит явно написать ограничение в README; иначе замените на `docker_users: ["{{ scorpion_user.name }}"]` (с учётом C1: добавление в группу даёт root-эквивалентные права).

### H7. Хардкод `ansible_user` в `group_vars/all`

**Где:** `inventory/group_vars/all/vars.yaml:2`.

`ansible_user` — это параметр подключения, а не рольовая переменная. Задание его для **всех** групп означает, что:

- для WSL (`ansible_connection=local`) переменная просто игнорируется;
- для VDS первый запуск возможен только с `-u root` из README;
- при появлении второго VDS с другим пользователем конфигурация сломается.

Лучше: задавать `ansible_user` в `host_vars/<host>` или в `group_vars/vds_deb.yaml`, а bootstrap root-подключение вынести в отдельный плейбук/тег.

---

## Средняя важность / лучшие практики

### M1. Инвертированная логика `changed_when` при импорте ключа Chaotic-AUR

**Где:** `roles/chaotic_aur/tasks/main.yml:16-22`.

```yaml
changed_when: 'not changed' in chaotic_aur_key_receive.stdout
```

`gpg --recv-key` пишет `not changed`, когда ключ **уже есть**, и `imported`, когда ключ **действительно импортирован**. То есть условие перевёрнуто: при реальном изменении задача.report'ит `ok`, а при отсутствии изменения — `changed`.

Плюс проверка `pacman-key --list-keys <id>` с `failed_when: false` может вернуть `rc=0` при пустом выводе, из-за чего импорт будет пропущен, а следующий `--lsign-key` упадёт.

Рекомендация: `changed_when: "'imported' in (stdout + stderr) | lower"` и явная проверка наличия ключа по выводу `gpg --list-keys`, а не только по `rc`.

### M2. `changed_when`/`failed_when` для `fish_add_path`

**Где:** `roles/pay_respects/tasks/main.yml:60-63`.

`changed_when: rc == 0` — задача всегда сообщает об изменении; `failed_when: false` скрывает ошибки. См. C3 — после перехода на декларативные `copy`/`lineinfile` эти хаки можно удалить.

### M3. Обновление пакетов: две разные стратегии и дублирование

**Где:** `roles/base_packages/tasks/main.yml:2-18`, `roles/chaotic_aur/tasks/main.yml:45-48`.

- Для apt используется `ansible.builtin.package: name: "*" state: latest` с `# noqa: package-latest`. Работает, но лучшая практика — `ansible.builtin.apt: upgrade: dist` + `update_cache: true` + `cache_valid_time`.
- Для pacman сначала выполняется `update_cache: true` через generic `package`, затем отдельно `upgrade: true`. Это даёт `pacman -Sy` и `pacman -Su` разными шагами: между ними система остается в состоянии частичного обновления. Лучше одним вызовом: `community.general.pacman: update_cache: true, upgrade: true` (как уже сделано в `chaotic_aur`).
- На Arch полное обновление выполняется **дважды**: в `base_packages` и снова в `chaotic_aur`. Лишнее время и лишние `changed`.

Отдельно: `update_cache: true` без `cache_valid_time` на apt почти всегда сообщает об изменении, что ухудшает читаемость отчётов Ansible.

### M4. Неинформативные имена задач

**Где:** `roles/shell_fish/tasks/main.yml:2`, `roles/pay_respects/tasks/main.yml:2`, `roles/sshd/tasks/main.yml:2`.

Три задачи называются просто `Block`. В `--list-tasks` и в логах это бесполезно. Дайте описательные имена (например, «Configure fish shell for user») или используйте `block` с `name` на уровне плейбука.

### M5. Директории для fish создаются от root

**Где:** `roles/shell_fish/tasks/main.yml:24-30`.

`ansible.builtin.copy` создаёт недостающие родительские каталоги (`~/.config/fish/functions`) от имени root (из-за `become: true` плейбука), с root-владельцем и режимом по umask. Файлы при этом получают `owner: shell_fish_user`. Работает, но лучше явно создать каталоги:

```yaml
- name: Ensure fish config directories exist
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    owner: "{{ shell_fish_user }}"
    group: "{{ shell_fish_user }}"
    mode: "0700"
  loop:
    - "{{ shell_fish_config_dir }}"
    - "{{ shell_fish_config_dir }}/functions"
```

### M6. Незакреплённые источники и цепочка поставок

**Где:** `roles/pay_respects/tasks/main.yml:5`, `requirements.yaml:3`.

- `install.sh` берётся с ветки `main` (`raw.githubusercontent.com/.../main/install.sh`) без проверки checksum и без pin на тег. Ветка может измениться в любой момент. Лучше: тег версии + `checksum` в `get_url`, либо установка из package manager / готового бинарника с подписью.
- `jahrik.yay` в `requirements.yaml` не закреплён (`main`), в то время как `geerlingguy.docker` и `community.general` закреплены. Лучше закрепить коммит/тег.

### M7. Секреты

**Где:** `inventory/group_vars/all/secrets.yaml.example:2`.

В примере указан конкретный IP `5.255.255.242`. Если это реальный адрес VDS — он опубликован в репозитории. Замените на явный плейсхолдер (например, `192.0.2.10`). Сам `secrets.yaml` корректно исключён через `.gitignore`, но хранится в открытом виде: для персонального использования допустимо, лучшая практика — `ansible-vault`.

### M8. Нет `meta/main.yml` и `meta/argument_specs.yml` у локальных ролей

У всех ролей отсутствуют метаданные и спецификации аргументов. Это означает:

- зависимости ролей не объявлены (например, `chaotic_aur` должен выполняться до `pay_respects` на Arch — сейчас это обеспечивается только порядком в плейбуке);
- нет валидации входных переменных;
- нет встроенной документации ролей.

`ansible-lint` это не требует, но для повторно используемых ролей это стандарт. Минимально: `meta/argument_specs.yml` с обязательными `user/home` и `meta/main.yml` с `dependencies`.

### M9. `chaotic_aur` подключён к VDS-плейбуку

**Где:** `playbooks/vds_deb.yaml:32`.

Роль Guard'ится условием `pkg_mgr == 'pacman'`, поэтому на Debian просто пропускается. Но само присутствие Arch-специфичной роли в Debian-плейбуке запутывает читающего. Лучше держать роли по ОС или выносить `when` на уровень `roles:` с `import_role`.

Кроме того, `blockinfile` в `roles/chaotic_aur/tasks/main.yml:37-43` не проверяет, есть ли уже `[chaotic-aur]` в `/etc/pacman.conf` — при ручной настройке возможно дублирование секции. Стоит добавить `marker`/проверку через `ansible.builtin.lineinfile` или `regexp` в `blockinfile`.

### M10. `ssh_client` копирует всё из `~/.ssh` без фильтра

**Где:** `roles/ssh_client/tasks/main.yml:34-50`.

`find` с `recurse: false` берёт **все** файлы верхнего уровня: приватные ключи, `config`, `known_hosts`, `authorized_keys`. Для WSL это может быть намеренно, но:

- копируется `authorized_keys` с хоста-контроллера в другой `~`;
- если локальных файлов нет, `find` вернёт пустой список и задача молча ничего не сделает;
- нет явного списка того, что именно нужно перенести.

Лучшая практика — явный перечень файлов (`ssh_client_copy_files`) и проверка результата (`assert` на ненулевую длину, если копирование обязательно).

### M11. Локаль сгенерирована, но не назначена

**Где:** `playbooks/wsl_arch.yaml:15-17`.

`community.general.locale_gen: name: [en_US.UTF-8]` создаёт локаль, но не выставляет `LANG` в `/etc/locale.conf`. Если цель — реально получить English UTF-8 окружение, добавьте `ansible.builtin.lineinfile` для `LANG=en_US.UTF-8` (или соответствующий модуль) и перелогинивание.

### M12. Прочее по инструментам

- `pyproject.toml`: `requires-python = "==3.14.*"` — излишне жёстко; ansible-core поддерживает более широкий диапазон. Для личного проекта допустимо, но может мешать установке на других машинах.
- `.pre-commit-config.yaml`: `language_version: python3.14` для ansible-lint — та же проблема.
- CI (`linters.yaml`) запускает только линтеры. Полезно добавить `ansible-playbook --syntax-check` с временным `secrets.yaml` (как сделано в этом аудите).
- `dependabot.yaml` с екосистемой `uv` и игнорированием minor/patch — стоит периодически проверять вручную, иначе версии залипнут.
- `# noqa: args[module]` в `roles/ufw/tasks/main.yml:17,23` — стоит проверить, действительно ли подавление нужно; лишние `noqa` скрывают реальные ошибки.

---

## Что сделано хорошо

- FQCN (`ansible.builtin.*`, `community.general.*`) используется последовательно — это эталон.
- `community.general.ufw`, `community.general.pacman`, `community.general.timezone`, `community.general.locale_gen`, `community.general.sudoers` — грамотный выбор вместо `shell`/`command`.
- `assert` на поддерживаемую ОС в обоих плейбуках и на обязательные переменные в ролях.
- `validate: sshd -t -f %s` перед изменением `sshd_config`.
- `ControlMaster/ControlPersist` + `pipelining` в `ansible.cfg` — ускорение и устойчивость SSH-сессий.
- `gathering = smart`, `interpreter_python = auto_silent`.
- Версии `geerlingguy.docker` и `community.general` закреплены.
- Секреты вынесены в отдельный файл и проигнорированы git.
- Handler'ы для sshd/fail2ban/apt-file — правильная идея (нужно лишь гарантировать состояние сервисов — см. H5).
- Чистые `ansible-lint`, `yamllint` и `--syntax-check`.

---

## Приоритетный план исправлений

1. **C1** — выдать ключ пользователю, решить вопрос с паролем sudo, уточнить `ansible_user`/bootstrap.
2. **C2** — `KbdInteractiveAuthentication no` + проверка через `sshd -T`.
3. **C4** — передавать `delete` в модуль ufw.
4. **C3** — перенести PATH для fish в конфиг пользователя декларативно.
5. **H1/H2** — либо реализовать клиентский SSH-конфиг и pay-respects на Arch, либо удалить мёртвые переменные/зависимости и поправить README.
6. **H3/H4/H5** — fail2ban: источник логов, IPv6, гарантированный запуск сервиса.
7. **M1–M3** — идемпотентность и честные `changed` в `chaotic_aur`, `pay_respects`, `base_packages`.
8. **M4–M12** — метаданные ролей, безопасные источники, имена задач, CI.

---

# Приложение. Пользователь, ключи, passphrase, пароли и права

Детальный разбор блока, который пользователь описал отдельно: «создание пользователя с правильными ключами, вводом passphrase и пароля» и «конфиги создаются root, юзер не может их прочитать».

Проверено по исходникам модулей в текущем окружении (`uv run ansible-doc`, исходники `ansible-core 2.x`, `ansible.posix 2.2.2`, `community.crypto 3.6.0`, `community.general 12.6.7`).

## P0. Почему сейчас приходится доделывать руками — карта причин

| Симптом, который вы видите | Реальная причина | Где в проекте |
| --- | --- | --- |
| Пользователь создан, но `ssh scorpion@vds` не работает | Нет ни одного `authorized_key`; `user` не добавляет ключ сам | `roles/user_setup/tasks/main.yml` |
| `sudo` просит пароль, которого нет | `sudoers` явно задаёт `nopassword: false`, а пароль пользователю не задан | `roles/user_setup/tasks/main.yml:18-23` |
| Пароль «не принимается» после `user: password: mypass` | На Linux `user.password` ожидает **хэш**, а не открытый пароль | `roles/user_setup/tasks/main.yml:9-16` |
| Ansible «зависает» на приватном ключе с passphrase | Ansible не запрашивает passphrase — это задача ssh-agent на контроллере | `inventory/host_vars/scorpion_hostvds:2` |
| При повторном запуске пароль/хэш меняется каждый раз | `password_hash()` без фиксированного salt + `update_password: always` по умолчанию | нет задачи |
| Конфиги в `~/.config/fish` принадлежат root | `copy` создаёт недостающие родительские каталоги от имени root | `roles/shell_fish/tasks/main.yml:24-30` |
| `fish_add_path` применяется не к тому пользователю | Задача выполняется с play-level `become: true` и `become_user` по умолчанию = root | `roles/pay_respects/tasks/main.yml:59-64` |
| `authorized_key` «не найден» | Collection `ansible.posix` не установлена: в `requirements.yaml` её нет | `requirements.yaml` |

---

## P1. Пароль пользователя: на Linux module `user` принимает хэш, а не пароль

Документация `ansible.builtin.user` буквально говорит:

> Linux/Unix/POSIX: Enter the hashed password as the value.

Если передать открытый пароль, он уйдёт в `usermod -p` как есть и в `/etc/shadow` окажется строка, которая **не является корректным хэшем** — вход по паролю не заработает. Именно поэтому приходится вручную делать `passwd scorpion`.

Правильный шаблон:

```yaml
- name: Derive a stable salt
  ansible.builtin.set_fact:
    user_setup_salt: >-
      {{ lookup('ansible.builtin.password',
                user_setup_salt_file,
                length=16,
                chars=['ascii_letters', 'digits']) }}
  run_once: true
  no_log: true

- name: Hash the user password
  ansible.builtin.set_fact:
    user_setup_password_hash: >-
      {{ user_setup_password | password_hash('sha512', user_setup_salt) }}
  no_log: true

- name: Create user
  ansible.builtin.user:
    name: "{{ user_setup_name }}"
    home: "{{ user_setup_home }}"
    shell: "{{ user_setup_shell }}"
    groups: "{{ user_setup_groups }}"
    append: true
    create_home: true
    password: "{{ user_setup_password_hash }}"
    update_password: on_create
```

Важные детали:

1. **Фиксированный salt.** `password_hash('sha512')` без `salt` генерирует новый salt при каждом запуске. В сочетании с `update_password: always` (значение по умолчанию) это означает: пароль «меняется» при каждом запуске, задача всегда `changed`. Либо:
   - храните salt в файле на контроллере через `lookup('password', path, ...)` — при первом вызове файл создаётся, дальше читается то же значение; либо
   - храните **уже готовый хэш** `$6$...` в Ansible Vault и передавайте его сразу в `password`, либо
   - ставьте `update_password: on_create` — тогда хэш применяется только при создании пользователя и случайный salt безвреден (но ротация пароля этим способом уже не сработает).
2. `salt` должен подходить под `[./0-9A-Za-z]+` — поэтому в примере ограничены `ascii_letters` и `digits`.
3. `vars_prompt` с `private: true` — допустимый способ ввести пароль интерактивно, но значение всё равно лежит в памяти плейбука. Не выводите его в `debug`, ставьте `no_log: true` на задачах, которые его используют, и не передавайте пароли через `--extra-vars` (видны в `ps`).
4. Привилегия `nopassword` у `community.general.sudoers` **по умолчанию `true`**. В текущем проекте он явно выставлен в `false` — именно это создаёт требование «введите пароль пользователя». Для личного VDS разумнее убрать `nopassword: false` и вообще не хранить пароль пользователя; либо оставить `false`, но тогда пароль должен быть задан хэшем и доступен для `--ask-become-pass`.

---

## P2. Passphrase приватного ключа — это зона ssh-agent, а не Ansible

Ключевой момент, который обычно и вызывает ручные действия:

- `ansible_ssh_private_key_file` указывает Ansible, **какой приватный ключ отдать ssh**.
- Если ключ зашифрован passphrase, Ansible **не умеет его спросить**. ssh пытается запросить пароль у терминала, а Ansible запускает ssh неинтерактивно (`BatchMode`/`-n` в dependent flags) — подключение падает или висит.
- `ansible_ssh_pass` — это пароль **для SSH-логина**, а не passphrase ключа. Пытаться решить проблему через него неправильно.

Поэтому правильные варианты только два:

**Вариант 1 (рекомендуемый для вашего сценария): разблокировать ключ в ssh-agent на контроллере до запуска плейбука.**

```shell
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519        # passphrase вводится один раз
uv run ansible-playbook playbooks/vds_deb.yaml
```

Если не хотите делать это вручную каждый раз — используйте уже стоящий у вас `keychain`: он держит agent между сессиями. Но это настройка **контроллера**, а не таргета: `keychain --eval` в `roles/shell_fish/files/config.fish` работает на VDS/WSL и помогает интерактивным сессиям пользователя, но не помогает Ansible подключиться.

**Вариант 2: генерировать ключ с passphrase на целевой машине через `community.crypto.openssh_keypair`.** Подходит, если пользователю нужен **собственный** ключ на сервере (Git, новые хосты), но не заменяет схему доступа Ansible (см. P3).

Ограничения варианта 2, проверенные по документации модуля:

- `passphrase` работает только с `backend: cryptography` (или `auto`, который переключится на cryptography при наличии passphrase);
- в requirements контроллера нужны `cryptography >= 3.3` (уже есть транзитивно в `uv.lock`) и **`bcrypt`** — его в проекте нет, придётся добавить в `pyproject.toml`;
- нужно явно задать `regenerate: never` (или `partial_idempotence`), иначе модуль может перегенерировать ключ и обесценить уже распространённый публичный ключ;
- `owner/group/mode` нужно указать явно, иначе при выполнении от root ключ останется root-овым.

---

## P3. Две разные задачи, которые часто путают

### Схема A — чтобы Ansible входил на VDS под `scorpion`

Приватный ключ с passphrase остаётся **на контроллере** (разблокируется через ssh-agent, см. P2). На VDS нужен только публичный ключ в `authorized_keys`:

```yaml
# inventory/group_vars/all/vars.yaml
user_setup_public_key_path: "{{ lookup('ansible.builtin.env', 'HOME') }}/.ssh/id_ed25519.pub"

# roles/user_setup/tasks/main.yml
- name: Install controller public key for the user
  ansible.posix.authorized_key:
    user: "{{ user_setup_name }}"
    key: "{{ lookup('ansible.builtin.file', user_setup_public_key_path) }}"
    state: present
    exclusive: false
    manage_dir: true
```

`lookup('file', '~/.ssh/...')` работает: `DataLoader.path_dwim_relative_stack()` вызывает `unfrackpath()`, который делает `expanduser()`. `ansible.posix.authorized_key` сам создаст `~/.ssh` с режимом `0700` и `authorized_keys` с корректным владельцем и правами — даже если задача выполняется от root через `become`. Это важнее ручного `copy`: модуль делает `os.chown(sshdir, uid, gid)` и `os.chown(keysfile, uid, gid)`.

`exclusive: true` ставить осторожно: он удалит все остальные ключи, включая ключи cloud-init/provisioner. На личном VDS это допустимо, но при первом запуске это может выкинуть вас, если вы подключены по другому ключу.

**Обязательное изменение в зависимостях:** `ansible.posix` сейчас не установлен (проверено: `ansible-doc` выдаёт `No module named 'ansible_collections.ansible.posix'`). Добавьте в `requirements.yaml`:

```yaml
collections:
  - name: ansible.posix
    version: ">=2.0,<3"
  - name: community.general
    version: ">=12.3.0,<13"
```

### Схема B — чтобы у пользователя на сервере был свой ключ с passphrase

```yaml
- name: Generate user keypair with passphrase
  community.crypto.openssh_keypair:
    path: "{{ user_setup_home }}/.ssh/id_ed25519"
    type: ed25519
    owner: "{{ user_setup_name }}"
    group: "{{ user_setup_name }}"
    mode: "0600"
    backend: cryptography
    passphrase: "{{ user_setup_key_passphrase }}"
    regenerate: never
    comment: "{{ user_setup_name }}@{{ inventory_hostname }}"
  become: true
  no_log: true

- name: Authorize generated public key
  ansible.posix.authorized_key:
    user: "{{ user_setup_name }}"
    key: "file://{{ user_setup_home }}/.ssh/id_ed25519.pub"
    state: present
    manage_dir: true
  become: true
```

Префикс `file://` у `authorized_key` означает **поиск файла на целевой машине** (не на контроллере), поэтому public key можно не перетаскивать обратно. Для схемы B в `pyproject.toml` нужна зависимость `bcrypt`, а в `requirements.yaml` — `community.crypto`. Passphrase лучше брать из `vars_prompt(private: true)` или Vault, но **не** из открытого `group_vars`.

---

## P4. Три разных «пароля» — их нужно не путать

| Что | Где живёт | Как передаётся | Зачем |
| --- | --- | --- | --- |
| Пароль нового пользователя | `/etc/shadow` на VDS | **только хэш** через `user.password` | Логин/`sudo` пользователя |
| Требуется ли пароль для `sudo` | `/etc/sudoers.d/<name>` | `community.general.sudoers: nopassword` | Управляет запросом пароля у пользователя |
| `--ask-become-pass` / `ansible_become_password` | Контроллер → sudo на таргете | CLI-флаг или Vault | Пароль **текущего** пользователя, от которого Ansible делает `become` |
| Passphrase приватного ключа | Контроллер | ssh-agent / keychain | Разблокировка ключа при подключении |

Сейчас в проекте смешаны первая и вторая строки: `nopassword: false` без заданного пароля. Отдельно стоит помнить, что `become`-плагин `sudo` использует флаги по умолчанию `-H -S -n`: `-S` читает пароль из stdin (поэтому `--ask-become-pass` работает), `-H` выставляет `HOME` целевому пользователю (поэтому `become_user` корректно переключает окружение). Четвёртая строка таблицы — не параметр Ansible вообще.

---

## P5. Почему конфиги получаются root-овыми и как лечить

Механика `ansible.builtin.copy`:

- `owner`, `group`, `mode` применяются к **самому файлу**.
- Если родительских каталогов нет, модуль создаёт их через `os.makedirs()` **от имени текущего пользователя** (то есть root при `become: true`), с режимом по umask. Параметр `directory_mode` влияет только на каталоги, создаваемые при копировании **целой директории**, а не на всю цепочку родителей одиночного файла.
- В `roles/shell_fish/tasks/main.yml` каталоги `~/.config/fish` и `~/.config/fish/functions` не создаются явно → остаются root-овыми; файлы внутри — с `owner: scorpion`, но без `group`.

Правильный паттерн (сначала каталоги, потом файлы):

```yaml
- name: Ensure fish config directories exist
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    owner: "{{ shell_fish_user }}"
    group: "{{ shell_fish_user }}"
    mode: "0700"
  loop:
    - "{{ shell_fish_config_dir }}"
    - "{{ shell_fish_config_dir }}/functions"

- name: Copy fish files
  ansible.builtin.copy:
    src: "{{ item.src }}"
    dest: "{{ item.dest }}"
    owner: "{{ shell_fish_user }}"
    group: "{{ shell_fish_user }}"
    mode: "0644"
  loop: "{{ shell_fish_files }}"
```

Ещё три момента:

1. В `roles/shell_fish/files/fish_prompt.fish` и `roles/shell_fish/files/fish_right_prompt.fish` используются CRLF-переводы строк (проверено через `file`) — при копировании это сохраняется как есть; для fish допустимо, но лучше привести к LF.
2. Если дерево уже испорчено, один раз можно починить рекурсивно: `ansible.builtin.file: path: "{{ shell_fish_config_dir }}" owner: ... group: ... recurse: true`.
3. В `roles/ssh_client/tasks/main.yml:26-32` как раз **правильный** пример: каталог `.ssh` создаётся явно с `0700`, `owner`/`group`. Используйте этот же паттерн в остальных ролях (в том числе для `~/.local/bin` в `pay_respects`).

Отдельно для `pay_respects`: вместо `fish -c "fish_add_path ..."` от root лучше положить декларативный файл:

```yaml
- name: Add pay-respects to fish PATH
  ansible.builtin.copy:
    dest: "{{ pay_respects_home }}/.config/fish/conf.d/pay-respects.fish"
    content: "fish_add_path {{ pay_respects_bin_path }}\n"
    owner: "{{ pay_respects_user }}"
    group: "{{ pay_respects_user }}"
    mode: "0644"
  become: false   # либо become: true + become_user: "{{ pay_respects_user }}"
```

Тогда не нужны `changed_when: rc == 0` и `failed_when: false`, и файл гарантированно принадлежит пользователю. Если всё же запускаете команду через `become_user`, помните: sudo использует `-H`, поэтому `HOME` будет правильным, но сам `fish` должен быть установлен и доступен в PATH root-а.

---

## P6. Что именно поменять в репозитории (чек-лист)

1. `requirements.yaml` — добавить `ansible.posix` (обязательно для `authorized_key`); при схеме B ещё `community.crypto`.
2. `pyproject.toml` — при схеме B добавить `bcrypt` (и перегенерировать `uv.lock` через `uv lock`).
3. `roles/user_setup/defaults/main.yml` — добавить переменные для публичного ключа, пароля/соли и флага `nopassword`.
4. `roles/user_setup/tasks/main.yml` — добавить задачи из P1 и P3; убрать/переосмыслить `nopassword: false`.
5. `roles/shell_fish/tasks/main.yml` — явные `file`-задачи для каталогов + `group` в `copy`.
6. `roles/pay_respects/tasks/main.yml` — заменить `fish_add_path` на `conf.d`-файл (P5); для Arch-ветки — `become_user`/`owner` у `jahrik.yay`.
7. `inventory/host_vars/scorpion_hostvds` — убрать зависимость от пароля ключа в неинтерактивном запуске: использовать ssh-agent/keychain на контроллере.
8. `README.md` — явно написать: (а) перед запуском загрузить ключ в agent, (б) где взять публичный ключ, (в) что пароль пользователя задаётся хэшем/Vault, а не открытым текстом.
9. `ANSIBLE_AUDIT.md` (этот файл) — после исправлений снять пункты C1, C3 и H1 как решённые.

Итог: ручные действия сейчас — не «кривые руки», а закономерное следствие четырёх вещей: отсутствие `authorized_key`, открытый пароль вместо хэша, passphrase вне ssh-agent и созданные root-ом родительские каталоги. Все четыре точно исправляются декларативными задачами.

---

# Статус применённых исправлений (2026-11-29)

## Что изменено

**Зависимости и инструменты**

- `pyproject.toml`: Python 3.14 сохранён, `ansible-core 2.22.0`, `ansible-lint 26.11.1`, `pre-commit 4.7.0`, добавлен `bcrypt 5.0.0`; `uv.lock` пересобран через `uv lock --upgrade`, `uv sync --frozen` проходит.
- `requirements.yaml`: добавлены `ansible.posix` и `community.crypto`; `jahrik.yay` закреплён на коммите `765e7797550931a54404f6155439c8b7cd2cb85d`.
- `ansible.cfg`: убрано `bin_ansible_callbacks` (в ansible-core 2.22 callback'и `oneline`/`tree` объявлены deprecated).
- CI добавлен `--syntax-check` всех трёх плейбуков с временным stub-файлом секретов.

**Безопасность и пользователь**

- `user_setup`: добавлены `ansible.posix.authorized_key`, поддержка готового хэша пароля, `update_password: on_create`, `nopassword: true` по умолчанию, опциональная генерация ed25519-ключа с passphrase через `community.crypto.openssh_keypair`, `meta/argument_specs.yml`.
- Добавлен `playbooks/bootstrap_user.yaml` с интерактивным вводом пароля и passphrase (приватные prompt'ы, стабильный salt в `~/.ansible/scorpion-salt`). Обычные плейбуки остались неинтерактивными.
- `sshd`: добавлен `KbdInteractiveAuthentication no` и задача, гарантирующая `state: started, enabled: true`.
- `ufw`: в задачу правил теперь передаётся `delete` — комментарий про `delete: true` перестал быть фикцией.
- `fail2ban`: добавлена опция `backend: systemd` с `journalmatch` для ssh, `allowipv6: true`, сервис гарантированно запущен; переименован handler.
- `secrets.yaml.example`: IP заменён на documentation-адрес `192.0.2.10`, `identity_file` исправлен на реально существующий `~/.ssh/hostvds_id_ed25519`; путь публичного ключа теперь выводится из `vds.identity_file + '.pub'`.

**Идемпотентность и права**

- `base_packages`: apt использует `upgrade: dist` + `cache_valid_time`, pacman — один вызов `update_cache + upgrade`.
- `chaotic_aur`: исправлен инвертированный `changed_when`, добавлен `marker` для `blockinfile`.
- `shell_fish`: каталоги `~/.config/fish` и `functions` создаются явно с `owner/group` и `mode: 0700`.
- `pay_respects`: install script закреплён на теге `v0.9.0`, PATH для fish пишется в `conf.d` декларативно, убраны `changed_when`/`failed_when`-хаки.
- `ssh_client`: добавлена генерация `~/.ssh/config` с алиасом VDS и явный список копируемых файлов.
- `wsl_arch.yaml`: добавлен `pay_respects` и запись `LANG=en_US.UTF-8` в `/etc/locale.conf`; `chaotic_aur` убран из VDS-плейбука.

**opencode**

- Добавлен `opencode` в `base_packages_list` для Arch (официальный репозиторий `extra`).
- Создана роль `roles/opencode`: на Ubuntu скачивается закреплённый релиз `v2.4.2` с проверкой `SHA256SUMS`, распаковывается в `~/.opencode/bin` с корректным владельцем и добавляется в PATH (fish conf.d / bashrc). Роль добавлена в VDS-плейбук.

## Проверки после изменений

- `uv run ansible-lint`: 0 ошибок, 0 предупреждений (52 файла, профиль `production`).
- `uv run yamllint .`: 0 замечаний.
- `--syntax-check` для `vds_deb.yaml`, `wsl_arch.yaml`, `bootstrap_user.yaml`: OK.

## Сравнение текущей машины с желаемым состоянием

Текущая машина: **Ubuntu 26.04.1 LTS**, пользователь `xiiimict` (uid 1000, группы `sudo`, `docker`), `sudo` требует пароль. Сравнение выполнялось в read-only режиме (`package_facts`, `service_facts`, `getent`, `stat`, `slurp`) и через `ansible-playbook --check --diff` с локальным подключением.

| Параметр | Сейчас | Целевое состояние |
| --- | --- | --- |
| ОС | Ubuntu 26.04.1 | совпадает (плейбук применим) |
| Apt-пакеты из `base_packages_list` | все установлены | отличий нет |
| Пользователь `scorpion` | отсутствует | будет создан, ключ и sudoers |
| Имя хоста | `code418.online` | `scorpion-hostvds` |
| Часовой пояс | `UTC` | `Europe/Moscow` |
| `sshd` | `PasswordAuthentication yes`, `Include` включён | `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, Include закомментирован |
| `fail2ban` | `jail.local` с `logpath = /var/log/auth.log`, без `allowipv6` | `backend = systemd`, `journalmatch`, `allowipv6 = true` |
| Сервисы ssh/fail2ban/docker | запущены | запущены и включены |
| `opencode` | `v2.4.2` в `/home/xiiimict/.opencode/bin` | будет в `/home/scorpion/.opencode/bin` (вторая копия) |
| Docker | текущий пользователь в группе `docker` | `docker_users: []` — `scorpion` в группе не будет |
| sudo | пользователь вводит пароль | `scorpion` получит passwordless sudo |

**Важные ограничения check mode (не баги плейбука):**

- `ansible.posix.authorized_key` в check mode требует, чтобы пользователь уже существовал: до создания `scorpion` плейбук в `--check` останавливается на этой задаче. Полноценный check возможен только после `bootstrap_user.yaml`.
- `geerlingguy.docker` в check mode требует `python3-debian` на контроллере/таргете.

**Перед реальным тестом на этой машине:** запускать только с `-u root`, заранее загрузить приватный ключ в ssh-agent (`ssh-add ~/.ssh/hostvds_id_ed25519`) и помнить, что плейбук сменит hostname/таймзону и отключит парольный SSH-вход — нужен консольный доступ как аварийный канал.

---

# Последующие изменения (по второму запросу)

## Уменьшение хардкода

Вся информация, специфичная для пользователя и хоста, вынесена в `secrets.yaml`:

```yaml
user:
  name: scorpion
  ssh_dir: ~/.ssh
  copy_keys: [hostvds_id_ed25519, hostvds_id_ed25519.pub]
  copy_authorized_keys: [authorized_keys]
host:
  name: scorpion-hostvds
vds:
  host: 192.0.2.10
  identity_file: ~/.ssh/hostvds_id_ed25519
```

`vars.yaml` теперь только выводит из неё производные переменные (`user_name`, `user_home`, `hostname`, `ssh_client_*`, `opencode_*`, `pay_respects_*`, `shell_fish_*`). Старый `scorpion_user` удалён. `ansible_user` и `hostname` больше не захардкожены.

## Пароль при создании пользователя

Реализовано через `ansible.builtin.pause` (`echo: false`) в отдельном include-файле `playbooks/tasks/ask_user_password.yaml`, который подключается в `pre_tasks` обоих плейбуков. Prompt появляется **только если пользователя ещё нет**. При пустом вводе остаётся passwordless sudo; при непустом — пароль хэшируется через `password_hash('sha512', salt)` с стабильным salt на контроллере, и политика запоминается маркером `~/.ansible/user-password-enabled`, чтобы последующие запуски не переключили sudo обратно. Отдельный `playbooks/bootstrap_user.yaml` удалён как дублирующий.

## sudo и docker

- Debian/Ubuntu: `community.general.sudoers` создаёт per-user drop-in в `/etc/sudoers.d`.
- Arch Linux: пользователь добавляется в `wheel`, обеспечивается строка `@includedir /etc/sudoers.d` в `/etc/sudoers` (с `visudo -cf`) и управляется drop-in `10-wheel` для группы `wheel`.
- Группа `docker` добавляется только на VDS через `user_setup_groups: [docker]`; роль `geerlingguy.docker` перенесена **до** `user_setup`, чтобы группа уже существовала. На WSL Docker не ставится, поэтому список групп пуст.

## Копирование SSH-ключей и authorized_keys

`ssh_client` больше не копирует всё подряд. В secrets задаются два списка относительных имён:

- `user.copy_keys` → копируются в `~/.ssh/<basename>` с режимом `0600` (`0644` для `*.pub`);
- `user.copy_authorized_keys` → копируются в `~/.ssh/<basename>` с режимом `0600`.

**Важное уточнение:** controller-овский `authorized_keys` содержит ключи, которым разрешён вход *на контроллер*, а не публичный ключ контроллера. Поэтому после копирования в `post_tasks` запускается `ansible.posix.authorized_key`, который повторно авторизует ключ из `vds.identity_file.pub` — так Ansible сохраняет доступ к целевой машине.

Роль `ssh_client` добавлена в VDS-плейбук (раньше была только в WSL).

## opencode

Версия больше не зафиксирована. Роль запрашивает Atom-ленту `releases.atom` на контроллере и берёт первый `<title>vX.Y.Z</title>` — это даёт **последний** релиз, включая v2.x. Причина: GitHub `releases/latest` возвращает v1.19.6 и не видит v2.4.2 как prerelease. Бинарник скачивается с проверкой `SHA256SUMS`; установка идёт на обе ОС (пакет Arch из `extra` убран, чтобы не было двух разных версий).

## Проверки

- `ansible-lint`: 0 ошибок, 0 предупреждений; `yamllint`: чисто.
- `--syntax-check` обоих плейбуков: OK.
- Проверены вычисляемые переменные из нового `secrets.yaml` и сценарий «пользователь уже существует» (prompt пропускается, `sudo_nopassword=True`).

Осталось в силе предупреждение из предыдущего раздела про тест на текущей Ubuntu-машине: `-u root`, ssh-agent с `~/.ssh/hostvds_id_ed25519` и консольный доступ на случай отключения парольного SSH.

## Исправление P1 (внешний ревью): запрос пароля не срабатывал

Подтверждено экспериментом: `failed_when: false` выставляет `failed=False` в зарегистрированном результате, поэтому старое условие `user_exists_check.failed | default(false)` было всегда ложным — prompt пропускался даже для отсутствующего пользователя.

Заменено на `getent ... fail_key: false`. Важная деталь, которую не учитывал предлагаемый патч: при `fail_key: false` отсутствующий пользователь возвращается как `getent_passwd: {user_name: None}`, то есть ключ присутствует. Проверка `user_name not in dict` тоже пропустила бы prompt. Итоговое условие проверяет оба случая — отсутствие ключа **и** `None`.

Прогнаны три сценария в изолированном pty (чтобы `pause` получил ввод):

| Сценарий | Результат |
| --- | --- |
| Пользователь `xiiimict` существует | prompt пропущен, хэш и маркер не созданы |
| Пользователя нет, введён пароль | prompt показан, хэш `$6$...`, маркер создан |
| Пользователя нет, Enter (пусто) | prompt показан, хэш и маркер не созданы |

Тестовые каталоги и хэши за пределами репозитория удалены.

## Исправления по второму ревью (P1/P2)

**P1 — общий маркер пароля для разных машин.** Подтверждено: маркер и salt жили на контроллере под одним именем, поэтому пароль, заданный на VDS, делал `sudo_nopassword=false` и для WSL. Теперь ключ состояния строится как `{{ user_password_state_scope }}-{{ user_name }}`, а `user_password_state_scope` задан явно в `group_vars/vds_deb.yaml` (`vds_deb`) и `group_vars/wsl_arch.yaml` (`wsl_arch`).

Проверена целевая последовательность в pty:

1. VDS, пользователя нет, введён пароль → `key=vds_deb-scorpion`, `was_set=True`, `sudo_nopassword=False`, маркер создан.
2. WSL, пользователя нет, пустой пароль → `key=wsl_arch-scorpion`, `was_set=False`, `sudo_nopassword=True`, маркер **не** создан; маркер VDS остался на месте.

**P2 — нефиксированные версии коллекций.** Диапазоны заменены на точные версии: `ansible.posix 2.2.2`, `community.crypto 3.6.0`, `community.general 12.6.7`. `uv run ansible-galaxy install -r requirements.yaml --force` установил именно их. Полная воспроизводимость Python-часть даёт `uv.lock`, Galaxy-часть — теперь точные пины.

## Третье ревью: P2 (тесты) и P3 (документация opencode)

**P2 — Molecule/повторные прогоны: отложено по решению пользователя.** CI по-прежнему проверяет только `ansible-lint`, `yamllint` и `--syntax-check`. Известные ограничения check mode зафиксированы в `AGENTS.md`: `authorized_key` не работает до создания пользователя, `geerlingguy.docker` требует `python3-debian`. Полноценная проверка идемпотентности (`changed=0` на втором запуске) требует изолированных VM, особенно для Arch/WSL, systemd и ufw; в обычном Ubuntu-контейнере её делать бессмысленно.

**P3 — документация opencode.** В `README.md` осталось устаревшее утверждение про `git ls-remote`, хотя роль уже давно читает `releases.atom` через `ansible.builtin.uri`. README приведён к фактической реализации; `AGENTS.md` уже был корректным.

Добавлена проверка результата извлечения версии: версия берётся через `regex_findall`, если формат ленты изменится, `set_fact` даст `v`, и отдельный `assert` сразу упадёт с понятным сообщением вместо непонятной ошибки в `get_url`. Проверено на двух входах: валидная лента даёт `v2.4.2` и проходит assert; лента без `<title>vX.Y.Z</title>` даёт `v` и assert корректно падает.

## Ansible Vault

`inventory/group_vars/all/secrets.yaml` зашифрован через `ansible-vault encrypt` (AES256). Пароль хранится вне репозитория в `~/.ansible/vault_pass` с режимом `0600`, путь прописан в `ansible.cfg` как `vault_password_file`, поэтому обычные `ansible-playbook`/`ansible-vault view` работают без дополнительных флагов. Проверено:

- `uv run ansible-vault view inventory/group_vars/all/secrets.yaml` — показывает исходный YAML;
- `--syntax-check` обоих плейбуков с зашифрованным файлом — OK;
- если временно убрать файл пароля, запуск падает с явным сообщением `vault password file ... was not found`.

В CI создаётся одноразовый stub-пароль: там `secrets.yaml` копируется из `.example` в открытом виде, но `ansible.cfg` всё равно требует наличия файла пароля. README и `AGENTS.md` обновлены: редактирование секретов — через `ansible-vault edit`, альтернатива — `--ask-vault-pass` (с предварительным отключением `vault_password_file` в `ansible.cfg`).

## Четвёртое ревью: CI, состояние паролей, документация

**CI (P1).** Внешний прогон `run #8` упал: `ansible-lint` сам выполняет внутренний syntax-check и требует файл Vault-пароля, а stub создавался после линтера. Шаг «Create stub secrets and vault password» перенесён перед `ansible-lint`. Реальный пароль в CI не передаётся.

**Область состояния (P1/P2).** Переопределения `user_password_state_scope` в `group_vars/vds_deb.yaml` и `group_vars/wsl_arch.yaml` удалены: они давали общий маркер для всех хостов одной группы. Осталось только `{{ inventory_hostname }}` в `group_vars/all/vars.yaml` — но вместе со следующим пунктом локальные маркеры вообще упразднены.

**Политика sudo отделена от наличия пароля (P2).** Вместо вывода из локального маркера (`user_password_was_set`) sudo-политика теперь задаётся явно на хосте: `user.passwordless_sudo` в зашифрованном `secrets.yaml` → `user_setup_sudo_nopassword`. Удалены `user_password_*_file`, `user_password_state_*`, `user_password_was_set` и задачи записи маркера. Соль для хэша теперь одноразовая (`lookup('password', '/dev/null')`), потому что `update_password: on_create` делает постоянную соль ненужной. Потеря `~/.ansible/` или пересоздание аккаунта больше не меняет удалённую конфигурацию sudo.

Проверено в pty: пользователь существует → prompt пропущен, политика из Vault; пользователя нет + пароль → хэш `$6$`, политика из Vault; пользователя нет + пустой ввод → хэша нет, политика из Vault; явный `passwordless_sudo: false` → `sudo_nopassword=False` независимо от ввода.

**Документация (P2).** Устаревшая строка «No Ansible Vault yet» удалена из `AGENTS.md`; добавлено требование существования `~/.ansible/vault_pass` до запуска `ansible-lint` и пояснение, что интерактивный ввод применим к playbook, но не к линтеру. README описывает `user.passwordless_sudo` и корректный переход в интерактивный режим.

**CI paths-ignore (P2).** Убраны исключения `pyproject.toml`, `uv.lock`, `*.example` — изменения версий и шаблона inventory должны вызывать CI. Оставлены только `README.md` и `LICENSE`.

## Пятое ревью: область действия sudo-политики

Замечание верное: `secrets.yaml` лежит в `group_vars/all`, поэтому одиночное `user.passwordless_sudo` применялось ко всем хостам, хотя в README называлось per-host настройкой. Заменено на словарь `user.sudo_policies` с ключами `inventory_hostname`:

```yaml
user:
  sudo_policies:
    localhost: true
    scorpion_hostvds: true
```

`user_setup_sudo_nopassword` берёт значение по текущему хосту, а в `pre_tasks` добавлен `assert`: ключ должен существовать и быть булевым. Значения по умолчанию больше нет — отсутствие настройки означает остановку плейбука, а не неявный NOPASSWD. Локальный зашифрованный `secrets.yaml` приведён к новой структуре.

Проверено: для `localhost` и `scorpion_hostvds` политика читается из словаря; для несуществующего хоста assert падает с явным сообщением; строковое значение тоже отвергается.

## Замена pre-commit на prek

Ориентир — репозиторий `github.com/XIIIMICT/excel_loader`: там используется нативный `prek.toml` с `orphan = true`, local-хуками через `uv run ...` и builtin-хуками, а сам `prek` установлен как uv tool и не лежит в dev-зависимостях.

- `.pre-commit-config.yaml` удалён, добавлен `prek.toml` (schema, `default_stages = ["pre-commit"]`).
- Local-хуки: `uv run ansible-lint --fix`, `uv run yamllint .`, `uv lock` (только при изменении `pyproject.toml`).
- Builtin-хуки: `check-added-large-files`, `check-merge-conflict`, `check-yaml`, `end-of-file-fixer`, `trailing-whitespace`, `mixed-line-ending --fix=lf`, `fix-byte-order-marker`. Последний интересен ещё и тем, что нормализует CRLF в `fish_prompt.fish`/`fish_right_prompt.fish`.
- `pre-commit` убран из `pyproject.toml`; `prek` установлен через `uv tool install prek` (0.5.12). README и `AGENTS.md` обновлены.

Проверено: `prek validate-config`, `prek run --dry-run --all-files`, а также реальный прогон `yamllint`, `check-yaml`, `check-merge-conflict` и `ansible-lint`. Последний привёл кавычки в двух YAML-файлах к двойным (`\\.` внутри строки) — семантика регулярок не изменилась.

## Перезапуск sshd после правок

Проверено в `--check --diff`: три задачи `lineinfile` в `roles/sshd` корректно посылают `notify: Restart SSH`, handler из `roles/sshd/handlers/main.yml` выполняется **один раз** (Ansible дедуплицирует notify), имя совпадает, `sshd_service_name: ssh` разрешается. Задача `Ensure sshd is running and enabled` — не перезапуск, она только гарантирует запущенный/включённый сервис; реальный restart делает handler.

Экспериментально подтверждён порядок Ansible: `tasks/roles → handlers → post_tasks`. То есть handler срабатывал после всех ролей, но до `post_tasks` с переавторизацией ключа.

**Найденная проблема:** без явного `meta: flush_handlers` перезапуск происходил только в самом конце плейбука. Если бы любая из ролей после `sshd` (ufw, fail2ban, pay_respects, opencode) упала, новый конфиг остался бы на диске, но сервис продолжал бы работать со старым — рассинхронизация. Добавлен блок в `playbooks/vds_deb.yaml` сразу после `roles:`:

```yaml
  tasks:
    - name: Apply sshd configuration changes before continuing
      ansible.builtin.meta: flush_handlers
```

Теперь sshd перезапускается сразу после применения конфига, до остальных ролей. Ключ контроллера к этому моменту уже авторизован ролью `user_setup`, а `post_tasks` повторно авторизует его после перезапуска; `ControlMaster/ControlPersist` из `ansible.cfg` сглаживает возможный разрыв соединения. При повторных запусках без изменения конфига handler не срабатывает — это нормальная идемпотентность.

## Прогон VDS-плейбука на двух новых узлах

`mikan_nodes` переименована в `nodes`, `scorpion_hostvds` → `main`, глобальный пользователь — `xiiimict`. Группа `nodes` — дочерняя `vds_deb`; в `group_vars/nodes.yaml` оставлен только `hostname: inventory_hostname`, иначе узлы наследовали бы `hostname: main`.

**Инцидент с SSH.** Первый реальный прогон прошёл успешно (`changed=35/34`), но `ssh_client` копировал `~/.ssh/authorized_keys` контроллера целиком; там был только `hostvds` ключ, а подключались ключом `github_id_ed25519`. Доступ был потерян и восстановлен после `ssh-add ~/.ssh/hostvds_id_ed25519`.

**Неидемпотентность ключей.** Две задачи `ansible.posix.authorized_key` (в `user_setup` и в `post_tasks`) и merge-задача `ssh_client` писали один и тот же ключ с разными комментариями (`scorpion@wsl` vs пустой из `authorized_keys` контроллера) и переписывали строки друг друга — `changed=2` на каждом узле при каждом прогоне. Исправлено: `ssh_client` только seed'ит `authorized_keys` с `force: false`, а авторизацией единолично занимается `post_tasks` со списком `user.authorize_public_keys` (оба публичных ключа). В `user_setup` добавлен пустой `.hushlogin` (`copy: force: false`, `0600`).

Проверено: `ansible-lint`, `yamllint`, `--syntax-check` — чисто; переменные узлов резолвятся (`hostname=ya-ru-node-opencode-1`, `sudo=True`, оба ключа в списке). Итоговый прогон после исправления должен дать `changed=0` на обоих узлах.
