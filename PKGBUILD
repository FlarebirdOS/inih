pkgname=inih
pkgver=62
pkgrel=1
pkgdesc="A simple .INI file parser written in C"
arch=('x86_64')
url="https://github.com/benhoyt/inih"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'git'
    'meson'
)
source=(git+ssh://git@github.com/benhoyt/inih.git#tag=r${pkgver})
sha256sums=(2d4001a2c9cffb9c41be68df16a351a97e261157503366c83668b7c49d856582)

build() {
    cd ${pkgname}

    local meson_args=(
        -D default_library=shared
        -D distro_install=true
        -D with_INIReader=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}
}
