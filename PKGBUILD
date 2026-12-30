# Maintainer: Miroslav Pavleski <miroslav@pavleski.net>
# Upstream packaging based on AUR wazuh-agent-5 (Valentin Baraise, madara125),
# adapted: pkgname wazuh-agent, pkgrel reset. The RPM is unpacked, not built
# from source; Arch uses systemd, not the SysV init script shipped in the RPM.

pkgname=wazuh-agent
pkgver=5.0.0
pkgrel=1
pkgdesc="Wazuh Agent actively protects Arch Linux systems with advanced threat prevention, detection, and response capabilities."
arch=('x86_64' 'aarch64')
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

# The RPM delivers etc/rc.d/init.d/wazuh-agent (SysV): not shipped here, Arch
# uses systemd. The official RPM postinstall removes it itself when systemd
# is present.
# ATTENTION: a 5.0 agent requires a Wazuh 5.0 manager (new HTTPS protocol,
# port 1517); upgrades from 4.14+ are supported.
conflicts=('wazuh-manager')

_upkgname=wazuh-agent

backup=(
  "var/ossec/etc/client.keys"
  "var/ossec/etc/local_internal_options.conf"
  "var/ossec/etc/ossec.conf"
)

source=(
  "ossec.conf"
)
source_x86_64=("https://packages.wazuh.com/production/5.x/yum/${_upkgname}-${pkgver}.x86_64.rpm")
source_aarch64=("https://packages.wazuh.com/production/5.x/yum/${_upkgname}-${pkgver}.aarch64.rpm")

# Verified independently on 2026-12-30: downloaded RPM SHA-512 matches the
# AUR wazuh-agent-5 value for x86_64.
sha512sums=('34b325f9f9478030f1de7b5bdd0ce94a76ade0203479d36c4f640eb32b95a60dd11c14c35fa6d7eae00bcce4291890f53d2dbc8556451408b25965daa3f4f3a8')
sha512sums_x86_64=('75b7cdee0136d044cf66081119de4b2088798342c4c366fe252834409424c4086258e7b46a7270741017706392f899a6e7e25891487c334f2a1f09ee7d6a18f4')
sha512sums_aarch64=('73b5b636ad8cea6ee981f93654291823fd042401879bd2f115d20646920978437b3dca2c82902e2aa357fa61ec8fc5244949b1b8965dce41d8f6be74be7aec63')

install=$pkgname.install

prepare() {
  # Fix restrictive RPM permissions so makepkg can clean $srcdir.
  chmod -R u+rwX "$srcdir/var/ossec"
}

package() {
  cd "$pkgdir"

  mv "$srcdir/usr" .
  mv "$srcdir/var" .

  mkdir -p "$pkgdir/var/ossec/etc"

  # Default ossec.conf for Arch Linux (5.0 format:
  # <agent><manager><endpoint> instead of <client><server><address>)
  install -Dm644 "$srcdir/ossec.conf" "$pkgdir/var/ossec/etc/ossec.conf"

  if [ -f "$pkgdir/var/ossec/etc/local_internal_options.conf" ]; then
    chmod 644 "$pkgdir/var/ossec/etc/local_internal_options.conf"
  fi

  if [ ! -f "$pkgdir/var/ossec/etc/client.keys" ]; then
    install -Dm644 /dev/null "$pkgdir/var/ossec/etc/client.keys"
  else
    chmod 644 "$pkgdir/var/ossec/etc/client.keys"
  fi

  chmod 644 "$pkgdir/usr/lib/systemd/system/wazuh-agent.service"
}