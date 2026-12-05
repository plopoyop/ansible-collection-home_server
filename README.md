# Ansible Collection - plopoyop.home_server

Generic roles for a home server.

## Roles

| Role | Description |
| ---- | ----------- |
| [`plopoyop.home_server.beszel_agent`](roles/beszel_agent/README.md) | Install the Beszel monitoring agent from the GitHub releases |
| [`plopoyop.home_server.compose_stack`](roles/compose_stack/README.md) | Run a Docker Compose project as a systemd service |
| [`plopoyop.home_server.github_binaries`](roles/github_binaries/README.md) | Install binaries from GitHub releases, picking the asset that fits the host |
| [`plopoyop.home_server.jellyfin`](roles/jellyfin/README.md) | Install Jellyfin from the official apt repository |
| [`plopoyop.home_server.monit`](roles/monit/README.md) | Install monit, its web interface and a list of checks |
| [`plopoyop.home_server.mosquitto`](roles/mosquitto/README.md) | Install and configure the Mosquitto MQTT broker from the distribution packages |

Each role is independent: use only the ones you need.

## Installation

```shell
ansible-galaxy collection install plopoyop.home_server
```

Or in `requirements.yml`:

```yaml
collections:
  - name: "plopoyop.home_server"
```

## Development

Tooling is provided by [devbox](https://www.jetify.com/devbox) and
[Task](https://taskfile.dev):

```shell
devbox shell
task prepare           # install the prek git hooks
task lint              # yamllint + ansible-lint
task test:role:<role>  # molecule tests of one role (Debian 12, Debian 13, Ubuntu 24.04, and 26.04 for github_binaries)
task gen-doc:role:<role>
```

In CI, only the roles changed by a pull request are tested; a change to the
shared tooling (devbox, Taskfile, test workflows) tests every role.

## License

MPL-2.0
