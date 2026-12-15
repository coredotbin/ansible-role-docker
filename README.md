# ansible-role-docker

Installs Docker Engine on Debian from Docker's apt repository, following
Docker's [install guide](https://docs.docker.com/engine/install/debian/).

## What the role does

1. Removes `/etc/apt/sources.list.d/docker.list`, written by earlier versions
   of this role, so the Docker repository is never defined twice. It also
   removes the old `/etc/apt/keyrings/docker.gpg` key, unless another file in
   `/etc/apt/sources.list` or `/etc/apt/sources.list.d/` still refers to it.
2. Installs `ca-certificates`.
3. Downloads Docker's signing key to `/etc/apt/keyrings/docker.asc`. The key
   is downloaded again only when the copy on the server is newer.
4. Writes `/etc/apt/sources.list.d/docker.sources` (deb822 format). The suite
   is the host's release codename (`ansible_facts['distribution_release']`),
   so the source follows a Debian release upgrade on the next run.
5. Installs the Docker packages in one apt transaction.
6. Warns when installed Docker packages were built for a different release
   than the host runs, for example `~debian.11~bullseye` builds on trixie
   after a release upgrade. Set `docker_fail_on_release_mismatch: true` to
   fail instead.

The role does not configure the Docker daemon and does not restart it. The
Debian packages start the daemon when they are first installed and restart it
when they are upgraded, which also restarts containers that run without
`live-restore`.

## Upgrades

With the default `docker_package_state: present`, the role installs missing
packages and never upgrades installed ones, even when the repository has newer
versions or the installed packages were built for an older release. To
upgrade, either:

- run the role once with `docker_package_state: latest`, or
- pin `docker_version` to the version you want.

Once the Docker source is configured, any other `apt upgrade` on the host,
such as `unattended-upgrades` or an upgrade playbook, upgrades Docker too.
Use `apt-mark hold` if Docker must only be upgraded on purpose.

## Check mode

`--check --diff` shows the removal of the legacy files and the content of
`docker.sources`. When the source or the key changes in that run, apt cannot
read the new source in check mode, so the role skips the package task and
says so; run the role for real to update the source, then use check mode
again to see the package changes. Check mode needs `python3-apt` on the host,
which the `apt` module installs on its first real run.

## Requirements

- Debian 12 (bookworm) or 13 (trixie).
- Ansible 2.10 or later.
- Root privileges (`become: true`).

## Role variables

Defaults are in `defaults/main.yaml`.

| Variable | Default | Description |
| --- | --- | --- |
| `docker_packages` | `[docker-ce, docker-ce-cli, containerd.io, docker-compose-plugin, docker-buildx-plugin]` | Packages to install from Docker's repository. `docker-buildx-plugin` provides `docker buildx`, which `docker compose build` uses. |
| `docker_package_state` | `present` | `present` installs missing packages only. `latest` upgrades them on every run. Ignored when `docker_version` is set. |
| `docker_version` | `""` | Pins `docker-ce` and `docker-ce-cli` to this apt version, for example `5:29.10.1-1~debian.13~trixie`. The version includes the release codename, so update it after a release upgrade. `containerd.io` and the plugins are versioned separately and are not pinned. A version older than the installed one fails; the role does not downgrade. List versions with `apt-cache madison docker-ce`. |
| `docker_apt_repository_url` | `https://download.docker.com/linux/{{ ansible_facts['distribution'] \| lower }}` | Repository URI. |
| `docker_apt_key_url` | `{{ docker_apt_repository_url }}/gpg` | URL of the repository signing key. |
| `docker_apt_key_path` | `/etc/apt/keyrings/docker.asc` | Where the key is stored. |
| `docker_apt_suite` | `{{ ansible_facts['distribution_release'] }}` | Repository suite. |
| `docker_apt_components` | `[stable]` | Repository components. |
| `docker_fail_on_release_mismatch` | `false` | Fail, instead of warning, when installed Docker packages were built for another release. |

## Example playbook

```yaml
---
- name: Install Docker
  hosts: docker_hosts
  become: true
  roles:
    - role: coredotbin.docker
```

Upgrade Docker on purpose, once:

```sh
ansible-playbook site.yaml -e docker_package_state=latest
```

## License

GPLv2
