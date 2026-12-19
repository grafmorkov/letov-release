pkgname=letov-release
pkgver=0.1
pkgrel=1
pkgdesc="LETOV OS release identification files"
arch=('any')
license=('GPL-3.0-only')
depends=('lsb-release')
provides=('system-release' 'manjaro-release')
conflicts=('manjaro-release')
replaces=('manjaro-release')
install=letov-release.install
backup=('etc/lsb-release' 'etc/letov-release')

package() {
    install -Dm644 "$startdir/root/usr/lib/os-release" \
        "$pkgdir/usr/lib/letov-release/os-release"

    install -Dm644 "$startdir/root/etc/lsb-release" \
        "$pkgdir/etc/lsb-release"

    install -Dm644 "$startdir/root/etc/letov-release" \
        "$pkgdir/etc/letov-release"

    install -Dm644 "$startdir/root/usr/lib/letov-release/version" \
        "$pkgdir/usr/lib/letov-release/version"
}
