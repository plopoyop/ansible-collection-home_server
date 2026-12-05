# plopoyop.home_server.mosquitto

Install and configure the Mosquitto MQTT broker from the distribution packages

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [mosquitto_allow_anonymous](#mosquitto_allow_anonymous)
  - [mosquitto_config_files](#mosquitto_config_files)
  - [mosquitto_listeners](#mosquitto_listeners)
  - [mosquitto_log_dest](#mosquitto_log_dest)
  - [mosquitto_persistence](#mosquitto_persistence)
  - [mosquitto_persistence_location](#mosquitto_persistence_location)
  - [mosquitto_purge_config_files](#mosquitto_purge_config_files)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.19`

## Default Variables

### mosquitto_allow_anonymous

Accept clients without credentials.

**_Type:_** bool<br />

#### Default value

```YAML
mosquitto_allow_anonymous: true
```

### mosquitto_config_files

Extra configuration files in /etc/mosquitto/conf.d (bridges, ACL, TLS listeners...).

**_Type:_** list<br />

#### Default value

```YAML
mosquitto_config_files: []
```

#### Example usage

```YAML
mosquitto_config_files:
  - name: "bridge"
    content: |
      connection cloud
      address mqtt.example.com:8883
      topic sensors/# out 1
```

### mosquitto_listeners

Listeners. Without address, a listener binds every interface.

**_Type:_** list<br />

#### Default value

```YAML
mosquitto_listeners:
  - port: 1883
    address: 127.0.0.1
    protocol: mqtt
```

#### Example usage

```YAML
mosquitto_listeners:
  - port: 1883
    address: "127.0.0.1"
  - port: 9001
    protocol: "websockets"
```

### mosquitto_log_dest

log_dest value (file PATH, syslog, stdout...).

**_Type:_** str<br />

#### Default value

```YAML
mosquitto_log_dest: file /var/log/mosquitto/mosquitto.log
```

### mosquitto_persistence

Save retained messages and subscriptions to disk.

**_Type:_** bool<br />

#### Default value

```YAML
mosquitto_persistence: true
```

### mosquitto_persistence_location

Persistence directory (trailing slash required).

**_Type:_** path<br />

#### Default value

```YAML
mosquitto_persistence_location: /var/lib/mosquitto/
```

### mosquitto_purge_config_files

Remove the .conf files of /etc/mosquitto/conf.d not listed in mosquitto_config_files.

**_Type:_** bool<br />

#### Default value

```YAML
mosquitto_purge_config_files: true
```

## Dependencies

None.

## License

MPL-2.0

## Author

Clément Hubert
