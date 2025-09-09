pkgname=dconf
pkgver=0.40.0
pkgrel=1
pkgdesc="Configuration database system"
arch=('x86_64')
url="https://wiki.gnome.org/Projects/dconf"
license=(
    'LGPL-2.0-or-later'
    'LGPL-2.1-or-later'
    'GPL-2.0-or-later'
    'GPL-3.0-or-later'
)
depends=('glib2')
makedepends=(
    'bash-completion'
    'dbus'
    'docbook-xsl'
    'glib2-devel'
    'libxslt'
    'meson'
    'python'
    'vala'
)
install=${pkgname}.install
source=(https://gitlab.gnome.org/GNOME/dconf/-/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz
    dconf-update
    dconf-update.hook)
sha256sums=(c144c314a5ab1b0e2c2e5cb381658d19b9577511b62db5df3fac463028b61bca
    114963e1cd552595040ab438429cfc3908a898e78be5f7f0ac16301b2c38789d
        8d02176ff001a13d15a7ac087edd2502725494668933fa2c6e6f9cb21ae24e6b)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}

    install -Dt ${pkgdir}/usr/share/libalpm/hooks -m644 ${srcdir}/*.hook
    install -Dt ${pkgdir}/usr/share/libalpm/scripts ${srcdir}/dconf-update

    # Prevent this directory from getting removed when other
    # packages which install files there get uninstalled
    install -Dm644 /dev/null ${pkgdir}/etc/dconf/db/.placeholder
}
