pkgname=ninjadesktop-electron
pkgver=1.0.11
pkgrel=1
pkgdesc='Electron shell for NinjaDesktop'
arch=('x86_64')
url='https://github.com/kachetong1314/ninja'
license=('custom:UNLICENSED')
depends=('alsa-lib' 'at-spi2-core' 'cairo' 'gtk3' 'hicolor-icon-theme'
         'libcups' 'libnotify' 'libsecret' 'libx11' 'libxcb' 'libxcomposite'
         'libxdamage' 'libxext' 'libxfixes' 'libxkbcommon' 'libxrandr'
         'libxss' 'libxtst' 'mesa' 'nspr' 'nss' 'pango' 'xdg-utils')
optdepends=('libappindicator: tray icon support')
options=('!strip' '!debug' '!emptydirs')
install=ninjadesktop.install
source=("NinjaDesktop-${pkgver}-linux-amd64.deb")
noextract=("NinjaDesktop-${pkgver}-linux-amd64.deb")
sha256sums=('bb600bd8d3a8fd5b444d4f779747f51458075f91d2abe4975eea6d4b97de2f94')

package() {
  set -o pipefail
  ar p "${srcdir}/NinjaDesktop-${pkgver}-linux-amd64.deb" data.tar.xz |
    bsdtar -xJf - -C "${pkgdir}"
}
