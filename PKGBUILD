# Maintainer: OGDR
pkgname=coopvpn-vpn-git
pkgver=0.26.12.r6.gc764017
pkgrel=1
pkgdesc="CoopVPN desktop client"
arch=('x86_64')
url="https://0xacab.org/leap/bitmask-vpn"
license=('GPL-3.0-only')
provides=('coopvpn-vpn')
conflicts=()

depends=(
  'qt6-base'
  'qt6-declarative'
  'qt6-svg'
  'openvpn'
  'python'
  'polkit'
  'iptables'
)

makedepends=(
  'git'
  'make'
  'go'
  'qt6-tools'
)

source=("bitmask-vpn::git+https://github.com/OGDR/coopvpn-vpn.git")
sha256sums=('SKIP')

pkgver() {
  cd "$srcdir/bitmask-vpn"
  printf "0.26.12.r%s.g%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
}

prepare() {
  cd "$srcdir/bitmask-vpn"
  export GOCACHE="$srcdir/GOCACHE"
  PROVIDER=coopvpn make vendor
}

build() {
  cd "$srcdir/bitmask-vpn"

  export GOCACHE="$srcdir/GOCACHE"
  export PROVIDER=coopvpn
  export QMAKE="qmake6 -qtconf $srcdir/coopvpn-qt.conf QT_TOOL.lrelease.binary=/usr/lib/qt6/bin/lrelease"
  export QML_CACHEGEN=/usr/lib/qt6/qmlcachegen
  export LRELEASE=/usr/lib/qt6/bin/lrelease
  export QMAKE_LRELEASE=/usr/lib/qt6/bin/lrelease
  export QMAKESPEC=/usr/lib/qt6/mkspecs/linux-g++
  export PATH="/usr/lib/qt6:$PATH"

  printf '[Paths]\nPrefix=/usr\nHeaders=include/qt6\nArchData=lib/qt6\nData=share/qt6\nLibraries=lib\nLibraryExecutables=lib/qt6\nBinaries=bin\nPlugins=lib/qt6/plugins\nQmlImports=lib/qt6/qml\nTranslations=share/qt6/translations\nHostPrefix=/usr\nHostData=lib/qt6\nHostBinaries=lib/qt6\nHostLibraries=lib\nHostLibraryExecutables=lib/qt6\n' > "$srcdir/coopvpn-qt.conf"

  rm -rf build/qt

  make build -j"$(nproc)"
}

package() {
  cd "$srcdir/bitmask-vpn"

  install -Dm755 build/qt/release/coopvpn-vpn \
    "$pkgdir/usr/bin/coopvpn-vpn"

  install -Dm755 pkg/pickle/helpers/bitmask-root \
    "$pkgdir/usr/bin/bitmask-root"

  install -Dm644 helpers/se.leap.bitmask.policy \
    "$pkgdir/usr/share/polkit-1/actions/se.leap.bitmask.policy"

  install -Dm644 build/coopvpn/debian/coopvpn-vpn.desktop \
    "$pkgdir/usr/share/applications/coopvpn-vpn.desktop"

  install -Dm644 build/coopvpn/debian/icons/scalable/coopvpn-vpn.png \
    "$pkgdir/usr/share/icons/hicolor/256x256/apps/coopvpn-vpn.png"
}
