pkgname=(
    malcontent
    libmalcontent
)
pkgbase=malcontent
pkgver=0.13.1
pkgrel=2
pkgdesc="Parental control support for applications"
url="https://gitlab.freedesktop.org/pwithnall/malcontent"
arch=('x86_64')
license=('LGPL-2.1-or-later')
depends=(
    'accountsservice'
    'appstream'
    'dbus'
    'flatpak'
    'gcc-libs'
    'glib2'
    'glibc'
    'gtk4'
    'hicolor-icon-theme'
    'libadwaita'
    'linux-pam'
    'polkit'
    'python'
    'python-pygobject3'
)
makedepends=(
    'git'
    'glib2-devel'
    'gobject-introspection'
    'gtk-doc'
    'libglib-testing'
    'meson'
    'python-packaging'
    'yelp-tools'
)
source=(git+https://gitlab.freedesktop.org/pwithnall/malcontent.git#tag=${pkgver})
sha256sums=(a39c78c2e7627e5343ac9db923e644ea9432d74ab80661e568be195f2169d26b)

build() {
    cd ${pkgbase}

    local meson_args=(
        -D ui=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_malcontent() {
    depends+=("libmalcontent=${pkgver}-${pkgrel}")

    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    _pick libs ${pkgdir}/usr/include/malcontent-0
    _pick libs ${pkgdir}/usr/lib64/girepository-1.0/Malcontent-0.typelib
    _pick libs ${pkgdir}/usr/lib64/libmalcontent-0.so*
    _pick libs ${pkgdir}/usr/lib64/pkgconfig/malcontent-0.pc
    _pick libs ${pkgdir}/usr/share/gir-1.0/Malcontent-0.gir
}

package_libmalcontent() {
    pkgdesc="Parental control library"
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
    )

    mv libs/* ${pkgdir}
}
