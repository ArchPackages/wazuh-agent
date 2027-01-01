# wazuh-agent (Arch Linux)

Wazuh agent 5.0.0 for Arch Linux. The `main` branch packages it by
unpacking the official Wazuh RPM and adapting it for systemd (based on
the AUR `wazuh-agent-5` package, see `AGENTS.md` for the supply-chain
checks).

The `pacman-reader` branch builds from source instead: a local fork of
`wazuh/wazuh` (branch `pacman-reader-v5.0.0`, based on tag `v5.0.0`)
carrying the pacman package reader and OS-version fallback adopted
from upstream PRs #42820 and #42819, committed in the fork. The
PKGBUILD's `WAZUH_SRC_REPO` defaults to the local fork at
`/projects/wazuh_vda_arch/wazuh`; point it at the published remote
before publishing. Test the built package in Docker with
`docker build -f Dockerfile.test .` (host builds, Docker tests).

## Build

```sh
makepkg -si
```

## Enroll

Mint an enrollment token on the Wazuh manager, then put it in
`/var/ossec/etc/enrollment_token` (root:root, `0600`) before the first start,
or pass `WAZUH_ENROLLMENT_TOKEN` at install time. The agent consumes the
token during bootstrap and connects over HTTPS on port 1517. A 5.0 agent
requires a Wazuh 5.0 manager.