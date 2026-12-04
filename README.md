# ansible_toolkit

[![license](https://img.shields.io/github/license/Scorpi-ON/ansible_toolkit)](https://opensource.org/licenses/MIT)
[![Python versions](https://img.shields.io/badge/python-3.14-blue)](https://python.org/)
[![release](https://img.shields.io/github/v/release/Scorpi-ON/ansible_toolkit?include_prereleases)](https://github.com/Scorpi-ON/ansible_toolkit/releases)
[![downloads](https://img.shields.io/github/downloads/Scorpi-ON/ansible_toolkit/total)](https://github.com/Scorpi-ON/ansible_toolkit/releases)
[![code size](https://img.shields.io/github/languages/code-size/Scorpi-ON/ansible_toolkit.svg)](https://github.com/Scorpi-ON/ansible_toolkit)

[![Ansible Lint & yamllint checks](https://github.com/Scorpi-ON/ansible_toolkit/actions/workflows/linters.yaml/badge.svg)](https://github.com/Scorpi-ON/ansible_toolkit/actions/workflows/linters.yaml)
[![CodeQL (GH Actions)](https://github.com/Scorpi-ON/ansible_toolkit/actions/workflows/codeql.yaml/badge.svg)](https://github.com/Scorpi-ON/ansible_toolkit/actions/workflows/codeql.yaml)

An Ansible [playbook set](./playbooks) for my personal needs: configuring WSL (Arch Linux) and VDS servers (Ubuntu/Debian).

## What's inside

- [x] package installation, system upgrades and Docker setup
- [x] AUR and Chaotic-AUR on Arch Linux
- [x] non-root user with SSH keys, sudo (per-OS) and optional password
- [x] Fish shell configs for the user
- [x] [Pay Respects](https://github.com/iffse/pay-respects) for Fish and Bash
- [x] opencode CLI (latest release on both Ubuntu and Arch)
- [x] client- and server-side SSH setup
- [x] ufw and Fail2Ban configs

## Installation and Usage

0. Clone the repository and enter its directory.

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/):

```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2. Install Ansible and the Python dependencies (Python 3.14):

```shell
uv sync --frozen
```

3. Install the Ansible dependencies (roles and collections):

```shell
uv run ansible-galaxy install -r requirements.yaml
```

4. Create `inventory/group_vars/all/secrets.yaml` from the
   [example](./inventory/group_vars/all/secrets.yaml.example). It contains the only
   user- and host-specific values:

   - `user.name` — the user to create (also used for `ansible_user`, home and hostname-independent paths);
   - `user.sudo_policies` — boolean per `inventory_hostname` (`true` = NOPASSWD); every host needs an explicit entry, there is no default;
   - `user.ssh_dir` — directory on the controller with the keys;
   - `user.authorize_public_keys` — public keys authorized on every target, relative to `user.ssh_dir`;
   - `user.copy_keys` — key files to copy, relative to `user.ssh_dir`;
   - `user.copy_authorized_keys` — `authorized_keys` files to copy, also relative to `user.ssh_dir`;
   - `host.name` — the hostname to set on the target;
   - `vds.host` / `vds.identity_file` — connection address and private key.

   Encrypt it with Ansible Vault. The vault password is kept outside the repo at
   `~/.ansible/vault_pass` (the path is configured in `ansible.cfg`); create it once
   with a generated secret:

```shell
mkdir -p ~/.ansible
head -c 32 /dev/urandom | base64 > ~/.ansible/vault_pass
chmod 600 ~/.ansible/vault_pass
uv run ansible-vault encrypt inventory/group_vars/all/secrets.yaml
```

   Use `uv run ansible-vault edit inventory/group_vars/all/secrets.yaml` for later
   changes. For interactive input instead of a file, comment out `vault_password_file`
   in `ansible.cfg` and add `--ask-vault-pass` to playbook commands — the configured
   file takes precedence, so the flag alone is not enough. `ansible-lint` cannot
   prompt at all; it needs a readable password file before it runs.

5. Load the private key into ssh-agent on the controller before running Ansible:

```shell
ssh-add ~/.ssh/hostvds_id_ed25519
```

6. For the very first run on a fresh VDS, connect as root. If the user does not exist
   yet, the playbook asks for a password interactively; press Enter to leave it
   empty (key-only access + passwordless sudo):

```shell
uv run ansible-playbook -u root playbooks/vds_deb.yaml --ask-become-pass
```

   On Debian/Ubuntu sudo is granted via a per-user drop-in in `/etc/sudoers.d`; on
   Arch Linux the user is added to `wheel` and a `10-wheel` drop-in is managed.
   On VDS the user is also added to `docker` — the Docker role runs first, so the
   group already exists.

   Subsequent runs (no password prompt because the user already exists):

```shell
uv run ansible-playbook playbooks/vds_deb.yaml --ask-become-pass
uv run ansible-playbook playbooks/wsl_arch.yaml --ask-become-pass
```

Selected SSH keys from `user.ssh_dir` are copied to the target user's `~/.ssh/` with
basename preserved (`0600` for keys, `0644` for `*.pub`). Files from `user.copy_authorized_keys`
seed the target `authorized_keys` only when it does not exist yet. All public keys in
`user.authorize_public_keys` are authorized in `post_tasks`, so Ansible can keep connecting
regardless of which controller key is loaded in ssh-agent. An empty `.hushlogin` is created
in the user's home.

`opencode` is installed from the newest GitHub release on both systems: the version is
read from the `releases.atom` feed on the controller, the tarball is verified against
`SHA256SUMS`, and the binary is unpacked into `~/.opencode/bin`.

## Development

1. Install the full dependency set:

```shell
uv sync
```

2. Install [prek](https://prek.j178.dev/) (a Rust pre-commit runner) as a uv tool and
   register the git hook. Hooks in `prek.toml` call `uv run ansible-lint`, `uv run
   yamllint` and `uv lock`, plus builtin whitespace/YAML checks:

```shell
uv tool install prek
prek install
```

   Run all hooks manually with `prek run --all-files`; update hook revisions with
   `prek update`.

3. To check formatting and syntax:

```shell
uv run ansible-lint
uv run yamllint .
uv run ansible-playbook --syntax-check playbooks/vds_deb.yaml
uv run ansible-playbook --syntax-check playbooks/wsl_arch.yaml
```

Audit notes and the list of applied fixes are in [ANSIBLE_AUDIT.md](./ANSIBLE_AUDIT.md).
