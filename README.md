# Patched NetBird with AmneziaWG

This repository automates building and releasing an **AWG-flavored NetBird distribution**.

This project started as a quick prototype that was hard to maintain, update, and build manually. Most of it was built in
one weekend, so treat it as a practical side project rather than a polished one. The key goal is simple: it works.

## What This Repository Produces

- Linux binaries (`amd64`, `arm64`)
- Linux packages (`.deb`, `.rpm`, Arch Linux `.pkg.tar.zst`)
- Windows installer (`.exe`)
- macOS packages (`.pkg` for `amd64` and `arm64`)
- Docker images:
  - [spikeyspik/netbird_awg](https://hub.docker.com/r/spikeyspik/netbird_awg/)
  - [spikeyspik/netbird_awg_management](https://hub.docker.com/r/spikeyspik/netbird_awg_management/)
  - [spikeyspik/netbird_awg_server](https://hub.docker.com/r/spikeyspik/netbird_awg_server/)

## How to Use

1. Install and configure a self-hosted NetBird deployment (follow the official NetBird docs).
2. Replace either the `management` or `netbird-server` Docker container image with one of the images above.
3. Update all peers to patched client versions.
4. Configure AmneziaWG values. Leave every value unset or empty to keep vanilla WireGuard behavior.

```dotenv
# amnezia
NETBIRD_AMNEZIA_JC=
NETBIRD_AMNEZIA_JMIN=
NETBIRD_AMNEZIA_JMAX=
NETBIRD_AMNEZIA_S1=
NETBIRD_AMNEZIA_S2=
NETBIRD_AMNEZIA_S3=
NETBIRD_AMNEZIA_S4=
NETBIRD_AMNEZIA_H1=
NETBIRD_AMNEZIA_H2=
NETBIRD_AMNEZIA_H3=
NETBIRD_AMNEZIA_H4=
NETBIRD_AMNEZIA_I1=
NETBIRD_AMNEZIA_I2=
NETBIRD_AMNEZIA_I3=
NETBIRD_AMNEZIA_I4=
NETBIRD_AMNEZIA_I5=
NETBIRD_AMNEZIA_REKEY_AFTER_TIME=
NETBIRD_AMNEZIA_REKEY_TIMEOUT=
NETBIRD_AMNEZIA_REJECT_AFTER_TIME=
NETBIRD_AMNEZIA_KEEPALIVE_TIMEOUT=
NETBIRD_AMNEZIA_MAX_HANDSHAKE_ATTEMPTS=
NETBIRD_AMNEZIA_CONTENT_PADDING_ADDITION=
NETBIRD_AMNEZIA_HEADER_PROTECTION_KEY=
NETBIRD_AMNEZIA_RANDOM_TRAILERS=
NETBIRD_AMNEZIA_DISABLE_COOKIES=
```

- With legacy templates, set the values in `setup.env`.
- With the standard getting-started script, export the values before running it or put them in the adjacent Compose
  `.env`.
- With enterprise or migration-generated stacks, provide the values during generation. If the stack has a generated
  `.env`, you can edit it afterward and recreate `netbird-server`.
- `JC`, `JMIN`, `JMAX`, and `S1` through `S4` are decimal integers.
- `H1` through `H4`, the rekey/reject/keepalive values, `MAX_HANDSHAKE_ATTEMPTS`, and
  `CONTENT_PADDING_ADDITION` accept one unsigned decimal integer or `min-max`.
- `I1` through `I5` are strings; `HEADER_PROTECTION_KEY` is a base64-encoded 32-byte key; booleans are `true` or
  `false`.
- These settings apply instance-wide. Leaving them unset or empty preserves vanilla WireGuard.

## Good to Know

- The patched version is backward-compatible unless you enable AmneziaWG-specific settings.
- AmneziaWG settings are instance-wide.
- In theory, patched and unpatched clients can be used simultaneously in one instance, but each client can use either
  AmneziaWG or
  vanilla WireGuard, not both.
- This is a side project. Updates may lag behind official NetBird releases. Bugs may present.
- Auto-update works.
- PRs are always welcome.
- From version `v0.73.1-awg-r2` fallback has been introduced to move amneziaWG settings field from `6` to `2047`.
  Clients should be compatible with each other. 
