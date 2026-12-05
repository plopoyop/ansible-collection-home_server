# plopoyop.home_server.monit

The configuration is checked with monit -t before monit is reloaded.

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [monit_alerts](#monit_alerts)
  - [monit_checks](#monit_checks)
  - [monit_daemon_interval](#monit_daemon_interval)
  - [monit_httpd_address](#monit_httpd_address)
  - [monit_httpd_allow](#monit_httpd_allow)
  - [monit_httpd_port](#monit_httpd_port)
  - [monit_logfile](#monit_logfile)
  - [monit_mailserver](#monit_mailserver)
  - [monit_purge_checks](#monit_purge_checks)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.19`

## Default Variables

### monit_alerts

Global alert recipients (set alert), e.g. admin@example.com or 'admin@example.com not on { instance }'.

**_Type:_** list<br />

#### Default value

```YAML
monit_alerts: []
```

### monit_checks

Checks, one file each in /etc/monit/conf.d.

**_Type:_** list<br />

#### Default value

```YAML
monit_checks: []
```

#### Example usage

```YAML
monit_checks:
  - name: "passwd"
    config: |
      check file passwd with path /etc/passwd
        if changed checksum then alert
  - name: "rootfs"
    config: |
      check filesystem rootfs with path /
        if space usage > 90% then alert
```

### monit_daemon_interval

Seconds between two check cycles.

**_Type:_** int<br />

#### Default value

```YAML
monit_daemon_interval: 30
```

### monit_httpd_address

Web interface bind address.

**_Type:_** str<br />

#### Default value

```YAML
monit_httpd_address: localhost
```

### monit_httpd_allow

Hosts or networks allowed on the web interface.

**_Type:_** list<br />

#### Default value

```YAML
monit_httpd_allow: [localhost]
```

### monit_httpd_port

Web interface port, 0 disables it. The monit CLI (monit summary...) needs it with localhost allowed.

**_Type:_** int<br />

#### Default value

```YAML
monit_httpd_port: 2812
```

### monit_logfile

Log file.

**_Type:_** path<br />

#### Default value

```YAML
monit_logfile: /var/log/monit.log
```

### monit_mailserver

SMTP server used for the alerts; empty: no mail server.

**_Type:_** dict<br />

#### Default value

```YAML
monit_mailserver: {}
```

#### Example usage

```YAML
monit_mailserver:
  host: "smtp.example.com"
  port: 587
  username: "monit@example.com"
  password: "{{ vault_monit_smtp_password }}"
  tls: true
  from: "monit@example.com"
```

### monit_purge_checks

Remove the files of /etc/monit/conf.d not listed in monit_checks.

**_Type:_** bool<br />

#### Default value

```YAML
monit_purge_checks: true
```

## Dependencies

None.

## License

MPL-2.0

## Author

Clément Hubert
