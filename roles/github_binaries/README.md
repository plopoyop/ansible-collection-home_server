# plopoyop.home_server.github_binaries

For each repository, reads the release on GitHub and keeps the Linux assets of the host architecture (archive or bare binary, no checksum, signature or package file).
When several assets fit, musl builds win over the others, then bare binaries over archives. If more than one is still left, set asset, asset_pattern or asset_exclude.
The installed release is recorded in github_binaries_state_dir: nothing is downloaded while it does not change.

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [github_binaries_github_token](#github_binaries_github_token)
  - [github_binaries_install_dir](#github_binaries_install_dir)
  - [github_binaries_list](#github_binaries_list)
  - [github_binaries_require_checksum](#github_binaries_require_checksum)
  - [github_binaries_state_dir](#github_binaries_state_dir)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.19`

## Default Variables

### github_binaries_github_token

GitHub token for the releases API (avoids the unauthenticated rate limit).

**_Type:_** str<br />

#### Default value

```YAML
github_binaries_github_token: ''
```

### github_binaries_install_dir

Directory the binaries are installed in.

**_Type:_** str<br />

#### Default value

```YAML
github_binaries_install_dir: /usr/local/bin
```

### github_binaries_list

Binaries to install. Keys: repo (owner/name, required), version (release tag, default latest), binary (name in the archive and of the installed file, default the repository name), asset (exact asset name), asset_pattern and asset_exclude (regular expressions on the asset name), checksum (algorithm:hash, default the digest published by GitHub).

**_Type:_** list<br />

#### Default value

```YAML
github_binaries_list: []
```

#### Example usage

```YAML
github_binaries_list:
  # Two builds per architecture: the pattern picks one
  - repo: "zellij-org/zellij"
    version: "v0.46.1"
    asset_pattern: "no-web"
  # Binary named after the command, not the repository
  - repo: "BurntSushi/ripgrep"
    binary: "rg"
  - repo: "mikefarah/yq"
```

### github_binaries_require_checksum

Fail when GitHub publishes no digest for the asset and no checksum is set.

**_Type:_** bool<br />

#### Default value

```YAML
github_binaries_require_checksum: true
```

### github_binaries_state_dir

Directory recording the installed release of each binary.

**_Type:_** str<br />

#### Default value

```YAML
github_binaries_state_dir: /var/lib/github_binaries
```

## Dependencies

None.

## License

MPL-2.0

## Author

Clément Hubert
