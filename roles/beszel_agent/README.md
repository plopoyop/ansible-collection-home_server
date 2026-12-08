# plopoyop.home_server.beszel_agent

Install the Beszel monitoring agent from the GitHub releases

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [beszel_agent_checksum](#beszel_agent_checksum)
  - [beszel_agent_env](#beszel_agent_env)
  - [beszel_agent_extra_groups](#beszel_agent_extra_groups)
  - [beszel_agent_github_token](#beszel_agent_github_token)
  - [beszel_agent_hub_url](#beszel_agent_hub_url)
  - [beszel_agent_key](#beszel_agent_key)
  - [beszel_agent_listen](#beszel_agent_listen)
  - [beszel_agent_smart](#beszel_agent_smart)
  - [beszel_agent_smart_capabilities](#beszel_agent_smart_capabilities)
  - [beszel_agent_token](#beszel_agent_token)
  - [beszel_agent_version](#beszel_agent_version)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.19`

## Default Variables

### beszel_agent_checksum

Checksum of the release archive (algorithm:hash). When empty, the controller reads the digest published on GitHub.

**_Type:_** str<br />

#### Default value

```YAML
beszel_agent_checksum: ''
```

### beszel_agent_env

Other agent environment variables, e.g. EXTRA_FILESYSTEMS, NICS, SYSTEM_NAME.

**_Type:_** dict<br />

#### Default value

```YAML
beszel_agent_env: {}
```

### beszel_agent_extra_groups

Groups added to the beszel user, e.g. docker for the container metrics, systemd-journal for the service logs.

**_Type:_** list<br />

#### Default value

```YAML
beszel_agent_extra_groups: []
```

### beszel_agent_github_token

GitHub token for the releases API (avoids the unauthenticated rate limit).

**_Type:_** str<br />

#### Default value

```YAML
beszel_agent_github_token: ''
```

### beszel_agent_hub_url

Hub URL, for the agent to connect to the hub itself (WebSocket). Set together with beszel_agent_token.

**_Type:_** str<br />

#### Default value

```YAML
beszel_agent_hub_url: ''
```

### beszel_agent_key

Public key of the hub, shown in the hub when adding a system.

**_Required:_** True<br />
**_Type:_** str<br />

#### Default value

```YAML
beszel_agent_key: ''
```

### beszel_agent_listen

Port or address the agent listens on for the hub (SSH). Empty with a hub URL and a token: outbound WebSocket connection only.

**_Type:_** str<br />

#### Default value

```YAML
beszel_agent_listen: '45876'
```

### beszel_agent_smart

Read the S.M.A.R.T. data of the disks: installs smartmontools, adds the beszel user to the disk group and grants beszel_agent_smart_capabilities to the agent. The disk group gives raw access to the block devices, close to root. Turning it off again keeps the group membership and the package.

**_Type:_** bool<br />

#### Default value

```YAML
beszel_agent_smart: false
```

### beszel_agent_smart_capabilities

Capabilities granted to the agent when beszel_agent_smart is true. CAP_SYS_RAWIO reads SATA disks. NVMe disks also need CAP_SYS_ADMIN (very broad) and a udev rule giving the NVMe controller devices (/dev/nvme[0-9]) to the disk group, not managed by the role.

**_Type:_** list<br />

#### Default value

```YAML
beszel_agent_smart_capabilities: [CAP_SYS_RAWIO]
```

### beszel_agent_token

Registration token from the hub, set together with beszel_agent_hub_url.

**_Type:_** str<br />

#### Default value

```YAML
beszel_agent_token: ''
```

### beszel_agent_version

Agent version, the same as the hub.

**_Type:_** str<br />

#### Default value

```YAML
beszel_agent_version: 0.21.2
```

## Dependencies

None.

## License

MPL-2.0

## Author

Clément Hubert
