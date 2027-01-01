# Maintainer: Miroslav Pavleski <miroslav@pavleski.net>
# Source-built from a fork of wazuh/wazuh (branch
# pacman-reader-v5.0.0, based on tag v5.0.0) carrying the pacman reader
# and OS-version fallback adopted from upstream PRs #42820 and #42819,
# committed in the fork -- not applied as patch files, which makepkg's
# re-extraction of the git source would silently undo. The fork is
# published at https://github.com/MPavleski/wazuh (see _wazuh_repo;
# WAZUH_SRC_REPO overrides it, e.g. to a local checkout). Supersedes the RPM-unpack build on main
# (wazuh-agent 5.0.0-1); pkgname, backup files, ossec.conf and
# wazuh-agent.install are unchanged so the upgrade is in-place and
# preserves enrollment identity. Arch uses systemd, not the SysV init
# script upstream ships.
#
# ATTENTION: a 5.0 agent requires a Wazuh 5.0 manager (new HTTPS protocol,
# port 1517); upgrades from 4.14+ are supported.
# ATTENTION: pkgrel 2 is the first source-built release. It is x86_64
# only; aarch64 stays on the RPM-unpack 5.0.0-1 until an aarch64 build
# host exists.

pkgname=wazuh-agent
pkgver=5.0.0
pkgrel=2
pkgdesc="Wazuh Agent actively protects Arch Linux systems with advanced threat prevention, detection, and response capabilities."
arch=('x86_64')
url="https://wazuh.com/"
license=('gpl2')
depends=(
  'curl'
  'sudo'
  'python'
  'inetutils'
)
optdepends=(
  'lsb-release'
)
# Source build only: the archlinux:base-devel CI container does not
# ship cmake, and make deps drives Python scripts.
makedepends=(
  'cmake'
  'python'
)
conflicts=('wazuh-manager')

backup=(
  "var/ossec/etc/client.keys"
  "var/ossec/etc/local_internal_options.conf"
  "var/ossec/etc/ossec.conf"
)

# Provenance: the fork branch must be based on upstream tag v5.0.0
# (d474bba8f86) and carry the #42819/#42820 adoption commit (asserted in
# prepare()). There is no upstream RPM checksum to verify any more --
# the fork branch commit is the provenance (see AGENTS.md).
_wazuh_repo="${WAZUH_SRC_REPO:-https://github.com/MPavleski/wazuh.git}"
source=(
  "ossec.conf"
  "wazuh::git+$_wazuh_repo#branch=pacman-reader-v5.0.0"
)
sha512sums=(
  '34b325f9f9478030f1de7b5bdd0ce94a76ade0203479d36c4f640eb32b95a60dd11c14c35fa6d7eae00bcce4291890f53d2dbc8556451408b25965daa3f4f3a8' # ossec.conf (unchanged from 5.0.0-1)
  'SKIP' # wazuh fork, branch commit asserted in prepare()
)

install=$pkgname.install

prepare() {
  cd "$srcdir/wazuh"
  # Fail the build if the fork branch is not based on the expected tag
  # or the reader adoption is missing (e.g. built from the wrong branch).
  git merge-base --is-ancestor d474bba8f861e9f290fb032625ef4ad96898525a HEAD || \
    { echo "Fork branch is not based on v5.0.0: $(git rev-parse HEAD)" >&2; return 1; }
  grep -q 'class Pacman final' src/data_provider/src/packages/packagesPacman.hpp || \
    { echo "Pacman reader missing from fork branch" >&2; return 1; }
  grep -q 'Rolling releases' src/data_provider/src/osinfo/sysOsParsers.cpp || \
    { echo "OS-version fallback missing from fork branch" >&2; return 1; }
}

build() {
  cd "$srcdir/wazuh/src"
  # TARGET=agent is required for deps too: without it the agent-only
  # externals (libdb, popt, lua, rpm, dbus, libbpf-bootstrap) are not
  # fetched and CMake configuration fails on libdb_external.
  make TARGET=agent deps
  make TARGET=agent -j"$(nproc)"
}

package() {
  local src="$srcdir/wazuh"
  local ossec="$pkgdir/var/ossec"

  # Binaries: the same set the RPM ships (src/init/inst-functions.sh).
  install -d -m 0755 "$ossec/bin"
  install -m 0755 "$src/src/build/bin"/{manage_agents,wazuh-agent-auth,wazuh-agentd,wazuh-execd,wazuh-logcollector,wazuh-modulesd,wazuh-syscheckd} "$ossec/bin/"
  install -m 0755 "$src/src/init/wazuh-client.sh" "$ossec/bin/wazuh-control"

  # Active-response helpers.
  install -d -m 0755 "$ossec/active-response/bin"
  install -m 0755 "$src/src/build/bin"/{block-ip,disable-account} "$ossec/active-response/bin/"

  # Libraries, including libsysinfo.so (the patched pacman reader lives
  # in data_provider) and the bundled libstdc++/libgcc_s.
  install -d -m 0755 "$ossec/lib"
  install -m 0755 "$src/src/build/lib"/*.so "$ossec/lib/"
  if [ -f "$src/src/external/libbpf-bootstrap/build/modern.bpf.o" ]; then
    install -m 0755 "$src/src/external/libbpf-bootstrap/build/modern.bpf.o" "$ossec/lib/"
  fi
  if [ -f "$src/src/external/libbpf-bootstrap/build/libbpf/libbpf.so" ]; then
    install -m 0755 "$src/src/external/libbpf-bootstrap/build/libbpf/libbpf.so" "$ossec/lib/"
  fi

  # etc defaults (wpk_root.pem and internal options come from the tree).
  install -d -m 0755 "$ossec/etc/shared"
  install -m 0644 "$src/etc/internal_options.conf" "$src/etc/local_internal_options.conf" "$src/etc/wpk_root.pem" "$ossec/etc/"
  install -m 0644 "$src/VERSION.json" "$ossec/VERSION.json"

  # Runtime directories (created empty; contents are state, not package).
  install -d -m 0755 "$ossec"/{backup,logs,tmp,ruleset/sca,queue/{agent_info,diff,fim,logcollector,rids,sca,sockets,syscollector},var/{audit,incoming,run,selinux,upgrade}}

  # Wodles (Python, shipped verbatim from the tree).
  cp -r "$src/wodles" "$ossec/wodles"

  # packages_files: reduced vs the RPM, which ships every distro's SCA
  # policies. On Arch the manager pushes policies (see .install
  # pre_upgrade), so only the generic set and the remote-upgrade init
  # scripts are staged.
  local pf="$ossec/packages_files/agent_installation_scripts"
  install -d -m 0755 "$pf/sca-$pkgver-$pkgrel/generic" "$pf/src/init" "$pf/etc/templates/config/generic"
  cp -r "$src/ruleset/sca/generic/." "$pf/sca-$pkgver-$pkgrel/generic/"
  cp "$src/etc/templates/config/generic/sca.files" "$pf/sca-$pkgver-$pkgrel/generic/"
  cp "$src/src/init"/*.sh "$pf/src/init/"
  cp -r "$src/etc/templates/config/generic"/* "$pf/etc/templates/config/generic/"
  install -m 0644 "$src/VERSION.json" "$pf/VERSION.json"

  # Default ossec.conf for Arch Linux (5.0 format:
  # <agent><manager><endpoint> instead of <client><server><address>).
  install -Dm644 "$srcdir/ossec.conf" "$ossec/etc/ossec.conf"
  install -Dm644 /dev/null "$ossec/etc/client.keys"

  # systemd unit from the upstream template (WAZUH_HOME_TMP -> /var/ossec,
  # as src/init/inst-functions.sh does at install time).
  install -d -m 0755 "$pkgdir/usr/lib/systemd/system"
  sed -e "s|WAZUH_HOME_TMP|/var/ossec|g" "$src/src/init/templates/wazuh-agent.service" \
    > "$pkgdir/usr/lib/systemd/system/wazuh-agent.service"
  chmod 0644 "$pkgdir/usr/lib/systemd/system/wazuh-agent.service"
}