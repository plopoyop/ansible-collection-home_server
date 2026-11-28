# plopoyop.home_server.jellyfin

Install Jellyfin from the official apt repository

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [jellyfin_apt_architectures](#jellyfin_apt_architectures)
  - [jellyfin_apt_key_checksum](#jellyfin_apt_key_checksum)
  - [jellyfin_apt_key_url](#jellyfin_apt_key_url)
  - [jellyfin_apt_keyring](#jellyfin_apt_keyring)
  - [jellyfin_apt_uri](#jellyfin_apt_uri)
  - [jellyfin_extra_groups](#jellyfin_extra_groups)
  - [jellyfin_package_state](#jellyfin_package_state)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.19`

## Default Variables

### jellyfin_apt_architectures

Repository architectures (default: the host architecture).

**_Type:_** list<br />

#### Default value

```YAML
jellyfin_apt_architectures: ["{{ __jellyfin_architectures[ansible_facts['architecture']] | default(ansible_facts['architecture']) }}"]
```

### jellyfin_apt_key_checksum

Checksum of the signing key (algorithm:hash).

**_Type:_** str<br />

#### Default value

```YAML
jellyfin_apt_key_checksum: sha256:a0cde241ae297fa6f0265c0bf15ce9eb9ee97c008904a59ab367a67d59532839
```

### jellyfin_apt_key_url

Jellyfin repository signing key.

**_Type:_** str<br />

#### Default value

```YAML
jellyfin_apt_key_url: https://repo.jellyfin.org/jellyfin_team.gpg.key
```

### jellyfin_apt_keyring

Where the signing key is stored.

**_Type:_** path<br />

#### Default value

```YAML
jellyfin_apt_keyring: /etc/apt/keyrings/jellyfin.asc
```

### jellyfin_apt_uri

Jellyfin apt repository.

**_Type:_** str<br />

#### Default value

```YAML
jellyfin_apt_uri: https://repo.jellyfin.org/{{ ansible_facts['distribution'] | lower }}
```

### jellyfin_extra_groups

Groups added to the jellyfin user, e.g. video and render for hardware transcoding, or a group owning the media.

**_Type:_** list<br />

#### Default value

```YAML
jellyfin_extra_groups: []
```

### jellyfin_package_state

Jellyfin package state.

**_Type:_** str<br />

#### Default value

```YAML
jellyfin_package_state: present
```

## Dependencies

None.

## License

MPL-2.0

## Author

Clément Hubert
