# AGENTS.md

## Supply-chain checks for this package

`wazuh-agent` is based on the AUR package `wazuh-agent-5`
(`https://aur.archlinux.org/wazuh-agent-5.git`, maintained by Valentin Baraise).
Before importing an upstream update or pushing packaging changes:

- Review the AUR git history and diffs, not just the latest snapshot. Treat
  unexplained changes to source URLs, checksums, patches or `prepare()` /
  `package()` logic as a red flag.
- Confirm every source URL points at the official
  `https://packages.wazuh.com/production/5.x/yum/` RPM assets.
- Download the RPM independently and compare its SHA-512 with the value in
  this `PKGBUILD`; do not trust the AUR checksum alone. (Verified 2026-12-30:
  x86_64 RPM hash matches the AUR value.)
- Inspect `ossec.conf` and the `.install` file for shell hooks, network
  access or unexpected executables.
- Never accept new checksums without repeating the upstream verification.
- Record what was verified in the commit message.