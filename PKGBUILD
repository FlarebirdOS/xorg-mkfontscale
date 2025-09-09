pkgname=xorg-mkfontscale
pkgver=1.2.3
pkgrel=1
pkgdesc="Create an index of scalable font files for X"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/app/mkfontscale"
license=(
    'MIT-open-group'
    'X11'
    'MIT'
    'HPND-sell-variant'
)
groups=('xorg-apps' 'xorg')
depends=(
    'freetype2'
    'glibc'
    'libfontenc'
    'zlib'
)
makedepends=(
    'xorgproto'
    'xorg-util-macros'
)
install=${pkgname}.install
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz
    xorg-mkfontscale.hook
    xorg-mkfontscale.script)
sha256sums=(2921cdc344f1acee04bcd6ea1e29565c1308263006e134a9ee38cf9c9d6fe75e
    7c02db14b9d495fd2869dda2391a7b7dda167677253c7ba9449b785e3d7b2016
    093125d34d019730ebb7c77782eca4971d5f70186281372e2856ed625a770832)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -Dm644 ${srcdir}/xorg-mkfontscale.hook ${pkgdir}/usr/share/libalpm/hooks/xorg-mkfontscale.hook
    install -D ${srcdir}/xorg-mkfontscale.script ${pkgdir}/usr/share/libalpm/scripts/xorg-mkfontscale
}
