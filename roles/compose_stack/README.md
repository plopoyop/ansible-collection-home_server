# plopoyop.home_server.compose_stack

Requires Docker with the compose plugin.
A compose file or environment change reloads the stack (only the changed services are recreated); a unit change restarts it.
The role uses no handlers: it can be included several times in a play, once per stack.
state absent stops the stack, removes its containers, images and timers, optionally archives its directory, then removes the directory and the unit.

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [compose_stack_archive](#compose_stack_archive)
  - [compose_stack_definition](#compose_stack_definition)
  - [compose_stack_description](#compose_stack_description)
  - [compose_stack_dir](#compose_stack_dir)
  - [compose_stack_directories](#compose_stack_directories)
  - [compose_stack_env](#compose_stack_env)
  - [compose_stack_file_name](#compose_stack_file_name)
  - [compose_stack_group](#compose_stack_group)
  - [compose_stack_name](#compose_stack_name)
  - [compose_stack_owner](#compose_stack_owner)
  - [compose_stack_pull](#compose_stack_pull)
  - [compose_stack_state](#compose_stack_state)
  - [compose_stack_template](#compose_stack_template)
  - [compose_stack_timers](#compose_stack_timers)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.19`

## Default Variables

### compose_stack_archive

When absent: tar.gz written from the stack directory before it is removed. Empty: no archive.

**_Type:_** path<br />

#### Default value

```YAML
compose_stack_archive: ''
```

### compose_stack_definition

Compose file content (services, networks, volumes...). Exactly one of compose_stack_definition and compose_stack_template is required when present.

**_Type:_** dict<br />

#### Default value

```YAML
compose_stack_definition: {}
```

#### Example usage

```YAML
compose_stack_definition:
  services:
    web:
      image: "docker.io/library/nginx:1.29"
      ports:
        - "8080:80"
      environment:
        SECRET: "${SECRET}"
      volumes:
        - "/opt/web/data:/usr/share/nginx/html:ro"
```

### compose_stack_description

systemd unit description.

**_Type:_** str<br />

#### Default value

```YAML
compose_stack_description: '{{ compose_stack_name }} Docker Compose stack'
```

### compose_stack_dir

Directory holding the compose file.

**_Type:_** path<br />

#### Default value

```YAML
compose_stack_dir: /opt/{{ compose_stack_name }}
```

### compose_stack_directories

Data directories to create (bind mounts): a path, or a dict with path and optional owner, group and mode (default 0755).
Never emptied nor chowned recursively.

**_Type:_** list<br />

#### Default value

```YAML
compose_stack_directories: []
```

### compose_stack_env

Variables written to .env (mode 0600, never shown in diffs) for ${VAR} interpolation in the compose file. Single-line values only.

**_Type:_** dict<br />

#### Default value

```YAML
compose_stack_env: {}
```

#### Example usage

```YAML
compose_stack_env:
  SECRET: "{{ vault_web_secret }}"
```

### compose_stack_file_name

Compose file name.

**_Type:_** str<br />

#### Default value

```YAML
compose_stack_file_name: compose.yaml
```

### compose_stack_group

Group of the stack directory, the compose file and, by default, the data directories.

**_Type:_** str<br />

#### Default value

```YAML
compose_stack_group: root
```

### compose_stack_name

Stack name: systemd unit, timer prefix and default directory name.

**_Required:_** True<br />
**_Type:_** str<br />

#### Default value

```YAML
compose_stack_name: _unset_
```

### compose_stack_owner

Owner of the stack directory, the compose file and, by default, the data directories.

**_Type:_** str<br />

#### Default value

```YAML
compose_stack_owner: root
```

### compose_stack_pull

Pull the images before each start and reload of the stack. A failed pull does not block the start, which falls back to the local images (registry down at boot).

**_Type:_** bool<br />

#### Default value

```YAML
compose_stack_pull: false
```

### compose_stack_state

Deploy or remove the stack.

**_Type:_** str<br />

#### Default value

```YAML
compose_stack_state: present
```

### compose_stack_template

Jinja2 template of the compose file, looked up like any template (playbook templates/ directory or absolute path).

**_Type:_** str<br />

#### Default value

```YAML
compose_stack_template: ''
```

### compose_stack_timers

Periodic commands run in the stack directory, as <name>-<timer>.service and .timer units (backups, restarts...).
The timers of the stack no longer listed are removed.

**_Type:_** list<br />

#### Default value

```YAML
compose_stack_timers: []
```

#### Example usage

```YAML
compose_stack_timers:
  - name: "restart"
    on_calendar: "*-*-* 04:00:00"
    command: "/usr/bin/systemctl restart web.service"
  - name: "backup"
    description: "Dump the web data"
    on_calendar: "daily"
    command: "/usr/bin/tar -czf /var/backups/web.tar.gz /opt/web/data"
    persistent: false
```

## Dependencies

None.

## License

MPL-2.0

## Author

Clément Hubert
