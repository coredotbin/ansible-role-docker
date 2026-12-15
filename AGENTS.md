# AGENTS.md

Guidance for AI coding agents working in this repository. Check these notes
against the repository before relying on them, and update them in the same
change when they stop being true.

## What this is

An Ansible role, published on Galaxy as `coredotbin.docker`, that installs
Docker Engine on Debian 12 (bookworm) and 13 (trixie) from Docker's apt
repository. It does not configure or restart the Docker daemon. There is no
build; the checks are linters and container tests.

## Layout

- `tasks/main.yaml` imports, in this order:
  1. `legacy.yaml`: removes the `docker.list` written by earlier versions of
     the role, then the old `/etc/apt/keyrings/docker.gpg`, but only when no
     other apt source refers to it.
  2. `prereqs.yaml`: installs `ca-certificates`.
  3. `repo.yaml`: downloads the key to `/etc/apt/keyrings/docker.asc` with
     `get_url` and writes `/etc/apt/sources.list.d/docker.sources` from
     `templates/docker.sources.j2`. The suite comes from
     `ansible_facts['distribution_release']`.
  4. In `main.yaml` itself: a check-mode note, then one `ansible.builtin.apt`
     task for all packages.
  5. `release.yaml`: warns, or fails if `docker_fail_on_release_mismatch` is
     set, when installed Docker packages were built for another release.
- `defaults/main.yaml`: every role variable, all prefixed `docker_`. The
  variable table in `README.md` must list each of them with the same default.
- `meta/main.yaml`: Galaxy metadata (`namespace: coredotbin`,
  `role_name: docker`, platforms, `min_ansible_version`). It is excluded from
  `yamllint` and `ansible-lint`, so check it by eye.
- `.gitea/workflows/galaxy.yaml`: on pushes to `master` and on release
  tags, lints the role and imports it into Galaxy (see "Releases"). It is
  the repository's only CI.
- `molecule/` may exist in a checkout. It is the owner's untracked work: do
  not stage, edit, move or delete it.

## Commands

Run from the repository root:

```sh
yamllint .
ansible-lint
ansible-lint --exclude molecule/   # when the owner's molecule/ is present
```

`ansible-lint` also lints an untracked `molecule/` directory, and its findings
there are not yours to fix; use `--exclude molecule/` and say so. The linter
may create `.ansible/` in the repository; remove it, do not commit it.

## Testing

Never run the role against real hosts. Test in throwaway containers:

- Keep the playbook, inventory and `ansible.cfg` in a scratch directory
  outside the repository. Point `roles_path` at the parent of the clone.
- Start `debian:trixie` and `debian:bookworm` containers running
  `sleep infinity`, install `python3` in them, and connect with the
  `community.docker.docker` connection plugin. The Debian images ship a
  `policy-rc.d` that stops package scripts from starting daemons, which is
  what you want here.
- Cover at least:
  - a fresh trixie and a fresh bookworm container: converge, then a second
    run with `changed=0`, then `--check --diff` with `changed=0`;
    `docker.sources` has the right suite and `Signed-By`, and
    `apt-get update` prints no `W:` or `E:` lines;
  - a stale host: a trixie container with `python3-apt`, a bullseye
    `docker.list`, the old dearmored `docker.gpg`, and the bullseye Docker
    packages installed. `--check --diff` must show the source change; a real
    run must remove the legacy files, write the trixie source and upgrade
    nothing;
  - a pin: install an older version with `docker_version`, then run without
    the pin and confirm nothing is upgraded.
- Remove every container you created when you are done.

## Behaviour to preserve

- `docker_package_state` defaults to `present`: a run never upgrades
  installed Docker packages unless the user sets `latest` or pins
  `docker_version`. Upgrading Docker restarts the daemon and its containers.
- No restart handler. The packages' maintainer scripts start the daemon on
  install and restart it on upgrade; a handler would only add restarts.
- Check mode must show what changes: the source is a template, so it has a
  diff. When the source or key changes, the package task is skipped in check
  mode with a note, because apt cannot read the new source yet.
- `docker.list` is removed before any apt task, so the repository is never
  defined twice. `docker.gpg` is removed only when nothing else refers to it.
- Do not use `ansible.builtin.deb822_repository` for the source: it returns
  no diff, and it fails in check mode without `python3-debian`.

## Git

- `origin` is a self-hosted Gitea at `https://git.cbarts.net`. Run
  `git fetch`, then branch from `origin/master`, not local `master`. Use a
  `fix/` or `feature/` prefix.
- Commits are GPG-signed. Never bypass signing or use `--no-verify`. If the
  pinentry times out, stop with your changes staged and ask the owner to
  unlock the key.
- Stage files by name. Never use `git add -A` or `git add .`.
- The repository is public and push-mirrored to
  `https://github.com/coredotbin/ansible-role-docker`. Keep hostnames,
  domains, inventory details and other private information about the hosts
  that use this role out of commits, issues, pull requests and docs.
- Open issues and pull requests through the Gitea API at
  `https://git.cbarts.net/api/v1/repos/coredotbin/ansible-role-docker/`.
  There is no `gh` CLI. Get credentials from `git credential fill` and pass
  them to `curl -K -` on stdin, so they are never printed or placed on a
  command line.

## Releases

- Release tags use full semantic versions with a `v` prefix: `v1.0.0`,
  `v1.1.0`, `v1.0.1`, not `v1.0`. The first release is `v1.0.0`. Do not
  create or push tags unless the owner asks.
- Galaxy imports the role from the GitHub mirror, not from Gitea, and builds
  role versions from its git tags. Tags and commits reach GitHub through
  Gitea's push mirror, which runs asynchronously after each push.
- `.gitea/workflows/galaxy.yaml` runs on every push to `master` (including
  merged pull requests) and on every pushed `v*.*.*` tag. Its `lint` job runs
  `yamllint` and `ansible-lint`. Its `import` job then:
  1. fails if the `GALAXY_API_KEY` repository secret is empty;
  2. polls `git ls-remote` on the GitHub mirror for up to 10 minutes until
     the pushed ref is at the pushed commit, and fails with a message if it
     never is. If the ref on Gitea has meanwhile moved to a newer commit, it
     skips the import and leaves it to that push's run;
  3. runs `ansible-galaxy role import coredotbin ansible-role-docker`.
  Imports are queued in one concurrency group, `galaxy-import`.
- The workflow needs Actions enabled on the repository and a Galaxy API
  token (from https://galaxy.ansible.com/ui/token) in the `GALAXY_API_KEY`
  secret. Never print the token or run the import yourself.
- Job containers cannot reach the runner's Actions cache server, so steps
  that use it (`actions/cache`, `setup-python` with a cache, `setup-uv`)
  stall. Keep the workflow's plain `python3 -m venv` installs.
- To change the wait logic, test it locally against GitHub with read-only
  `git ls-remote`; do not call Galaxy endpoints that need a token.

## Style

- YAML files start with `---`. Use fully qualified module names
  (`ansible.builtin.*`), descriptive task names, and the `docker_` prefix for
  variables, including registered ones.
- Keep lines within 80 columns (the `yamllint` default).
- Update `README.md` and this file in the same change as the behaviour they
  describe.
