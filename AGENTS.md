# Agent notes

Read this before editing. Rationale and the full audit trail are in `ANSIBLE_AUDIT.md`; this file is the short operating contract.

## Intent

A **personal** bootstrap toolkit with two separate targets, not a general role collection:

- `playbooks/vds_deb.yaml` — Debian/Ubuntu VDS, remote over SSH.
- `playbooks/wsl_arch.yaml` — Arch Linux WSL, `ansible_connection=local`.

The user's standard is: after a run there must be **no manual fix-ups**. If something still has to be done by hand after the playbook, that is treated as a defect, not as normal operations. Prefer declarative modules over `command`/`shell`; add a task rather than documenting a manual step.

## Hard constraints

- Use `uv` for every Python tool: `uv sync`, `uv run ansible-playbook`, `uv run ansible-lint`. Do not call `python`/`pip` directly. Python is pinned to 3.14 in `pyproject.toml`.
- Git hooks run through `prek` (`prek.toml`), installed as a uv tool, not as a project dependency. Hooks call `uv run ...` so they use the locked environment. Do not recreate `.pre-commit-config.yaml`.
- All user- and host-specific values live in `inventory/group_vars/all/secrets.yaml` (gitignored, created from `secrets.yaml.example`). Do not reintroduce a username, hostname, home path or SSH directory into roles or playbooks — `inventory/group_vars/all/vars.yaml` derives them from secrets.
- Never commit `secrets.yaml`. The example uses a documentation-only IP; keep it that way. The real file is Ansible Vault encrypted; `ansible.cfg` points to `~/.ansible/vault_pass` outside the repo. Never commit or inline that password. CI creates a throwaway stub password because its stub `secrets.yaml` is plain.
- Every local role with configurable variables has `meta/argument_specs.yml` (`chaotic_aur` has none: all its vars are task-local). Changing a role variable means updating its spec in the same change.
- Use FQCNs everywhere. Keep `ansible-lint` at zero failures and zero warnings.
- Galaxy roles and collections are pinned to exact versions in `requirements.yaml` (no ranges) — `uv.lock` covers Python only. Bump them deliberately.

## Secrets contract

```yaml
user:
  name: xiiimict                 # login, home and sudo identity
  sudo_policies:                 # keyed by inventory_hostname, no implicit default
    main: true
    ya-ru-node-opencode-1: true
    ya-ru-node-opencode-2: true
  ssh_dir: ~/.ssh                # controller-side directory
  authorize_public_keys:         # authorized on every target, relative to ssh_dir
    - hostvds_id_ed25519.pub
    - github_id_ed25519.pub
  copy_keys: [hostvds_id_ed25519, hostvds_id_ed25519.pub]  # relative to ssh_dir
  copy_authorized_keys: [authorized_keys]                  # relative to ssh_dir, separate list
host:
  name: main                     # hostname set on the target
vds:
  host: 192.0.2.10
  identity_file: ~/.ssh/hostvds_id_ed25519  # private key used by Ansible
```

Public keys listed in `user.authorize_public_keys` are authorized once in `post_tasks`, after `ssh_client`. `ssh_client` only seeds `authorized_keys` with `force: false` when the file is missing. Do not add another `authorized_key` task for the same keys: two tasks with different comments rewrite each other's lines and never converge. A missing key file fails at `authorized_key` — that is the intended signal. `vds.identity_file` is only the private key Ansible uses to connect.

## Behavior that is easy to break

### User, password, sudo, docker

- `playbooks/tasks/ask_user_password.yaml` is included from `pre_tasks` of both playbooks. It prompts **only when the user does not exist yet**. Empty input leaves the account password-locked; a non-empty password is hashed with `password_hash('sha512', salt)` using a one-time salt. Sudo policy is independent (see below).
- Use `getent ... fail_key: false`, not `failed_when: false`: the latter clears the `failed` flag that the prompt condition relied on. With `fail_key: false` a missing user is returned as `getent_passwd[user] = None`, so the condition must treat `None` as absent, not just test key membership.
- Sudo policy is `user.sudo_policies[inventory_hostname]` in the vaulted secrets — a dict keyed by inventory host, not a single `group_vars/all` value. An assert fails fast when the key is missing or not boolean; there is no implicit NOPASSWD default. The password prompt only hashes a new password when the user is absent; it never decides the sudo policy.
- Debian/Ubuntu: sudo via a per-user drop-in from `community.general.sudoers`.
- Arch: user joins `wheel`, `/etc/sudoers` gets `@includedir /etc/sudoers.d`, and a `10-wheel` drop-in is managed. Do not use the Debian branch on Arch.
- `docker` group is granted only on VDS (`user_setup_groups: [docker]`). **Role order is load-bearing**: `geerlingguy.docker` must come before `user_setup`, otherwise the group does not exist and user creation fails.

### SSH keys

- `ssh_client` copies only the files named in `user.copy_keys` and `user.copy_authorized_keys`, preserving basenames into `~/.ssh/`. It must never copy the whole directory again.
- A controller's `authorized_keys` contains keys allowed *into the controller*; it does not authorize the controller's own public key on the target. That is why `playbooks/tasks/authorize_controller_key.yaml` runs in `post_tasks` and re-adds the key from `vds.identity_file.pub`. Keep that task after the copy.
- Check mode cannot run `authorized_key` before the user exists (module limitation, not a bug). A full `--check` is only meaningful once the target user already exists.

### sshd restart

- Three `lineinfile` tasks notify `Restart SSH`; Ansible deduplicates the notification to one restart.
- `playbooks/vds_deb.yaml` has an explicit `meta: flush_handlers` after `roles:`. Without it a failure in a later role leaves a new config on disk with the old daemon running. Do not remove it.
- `Ensure sshd is running and enabled` is not a restart — the handler performs `state: restarted`. Handlers run before `post_tasks`, so the key re-authorization happens after the restart.

### Other per-target choices

- `chaotic_aur` belongs to the WSL playbook only; it is guarded by `pkg_mgr == pacman` and must not be added back to VDS.
- Fail2Ban on VDS uses `backend = systemd` with `journalmatch` for `ssh` (Ubuntu may have no `/var/log/auth.log`) and `allowipv6: true`. On Arch the default logpath path remains unless overridden.
- `ufw` rules pass `delete: item.delete | default(false)`; removing a rule from the list alone leaves it active in ufw.
- `opencode` installs the **latest** release on both OSes. The version is read from `releases.atom` (first `<title>vX.Y.Z</title>`), not from `releases/latest` (which points at the older v1 line). An assert rejects an unparseable feed immediately. The tarball is verified against `SHA256SUMS` and unpacked to `~/.opencode/bin`.
- The VDS playbook changes hostname, timezone, sshd policy and firewall. Never run it against a machine you care about without console/IPMI access, and load the private key into `ssh-agent` on the controller first.

## Verification before declaring done

```shell
uv run ansible-galaxy install -r requirements.yaml
# ~/.ansible/vault_pass must exist before linting: ansible-lint runs an
# internal syntax-check and cannot prompt for a vault password.
uv run ansible-lint
uv run yamllint .
# syntax-check needs a stub secrets.yaml; use secrets.yaml.example, then delete it
uv run ansible-playbook --syntax-check playbooks/vds_deb.yaml
uv run ansible-playbook --syntax-check playbooks/wsl_arch.yaml
```

Known check-mode limits: `authorized_key` requires an existing user; `geerlingguy.docker` needs `python3-debian`. Do not treat those as playbook regressions.

For interactive vault input, comment out `vault_password_file` in `ansible.cfg` first and add `--ask-vault-pass` to the playbook command. The configured file takes precedence, so the flag alone is not enough if the file path is still set.

## Intentional non-goals

- Ansible Vault is used; the password file lives outside the repo. No Vault ID/labels or per-environment vaults yet — there is a single vault password.
- `docker_users: []` — the new user is in `docker` via `user_setup_groups`, not via the Docker role variable.
- `opencode` is not installed from the Arch package: that channel lags behind the GitHub release.
- The `jahrik.yay` Galaxy role is pinned to a commit because the upstream repo has no tags; keep the pin.
