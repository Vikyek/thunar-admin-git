# Maintainer: Local System Administrator
pkgname=thunar-admin-git
pkgver=4.20.10.12.gca5fc0393
pkgrel=1
pkgdesc="Thunar File Manager patched for UCA custom actions on admin:// URIs"
arch=('x86_64')
url="https://gitlab.xfce.org/xfce/thunar"
license=('GPL-2.0-or-later' 'LGPL-2.1-or-later')
depends=(
  'exo' 'libxfce4ui' 'libpng' 'desktop-file-utils' 'libgudev'
  'libnotify' 'pcre2' 'hicolor-icon-theme' 'libglib-2.0.so'
)
makedepends=('git' 'xfce4-dev-tools' 'glib2-devel' 'gobject-introspection' 'python')
provides=('thunar' 'thunar-admin')
conflicts=('thunar' 'thunar-admin')
source=('git+https://gitlab.xfce.org/xfce/thunar.git#branch=xfce-4.20'
        'patch_uca.py')
sha256sums=('SKIP'
            'a7abc2f9f34611889550415829332ca5c54e6c63f0c7df556cf635c4493c1975')

pkgver() {
  cd "$srcdir/thunar"
  git describe --long --tags 2>/dev/null | sed 's/^thunar-//;s/-/./g' || printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

prepare() {
  cd "$srcdir"
  python3 "$srcdir/patch_uca.py"
}

build() {
  cd "$srcdir/thunar"
  ./autogen.sh \
    --prefix=/usr \
    --sysconfdir=/etc \
    --enable-gio-unix \
    --enable-gudev \
    --enable-notifications \
    --disable-gtk-doc \
    --disable-debug
  make
}

package() {
  cd "$srcdir/thunar"
  make DESTDIR="$pkgdir" install
}
