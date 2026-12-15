# Maintainer: copy0401 <copy0401@gmail.com>
# Contributor: derived from fcitx/fcitx5-chewing (LGPL-2.1-or-later)
#
# fcitx5-chewing-fuzzy: a fcitx5-chewing variant that opens up extra
# libchewing options not exposed upstream:
#   - Conversion Engine (default FuzzyChewingEngine / fuzzy prefix search)
#   - Disable automatic phrase learning
#   - Auto-commit preedit threshold
#   - Sort candidates by usage frequency
#   - Auto-snapshot selected words
# and hides three read-only options (Esc clear all buffers, character form,
# fullwidth toggle key) that are owned by the fcitx5 chttrans addon.
#
# Named fcitx5-chewing-fuzzy because the stock fcitx5-chewing lives in the
# extra repo and fcitx5-chewing-git is already taken on the AUR.
#
# options=('!strip') is required: makepkg's default strip removes the option
# name string literals that fcitx5 needs to persist the addon configuration.

pkgname=fcitx5-chewing-fuzzy
pkgver=5.1.13.r3.gdd7fc90
pkgrel=1
pkgdesc="Chewing Wrapper for Fcitx5 with extra libchewing options (fuzzy conversion engine, auto-learn, etc.)"
arch=('x86_64')
url="https://github.com/copy0401/fcitx5-chewing-fuzzy"
license=('LGPL-2.1-or-later')
depends=('fcitx5' 'libchewing')
makedepends=('extra-cmake-modules' 'ninja')
options=('!strip')
source=("git+https://github.com/copy0401/fcitx5-chewing-fuzzy.git")
sha512sums=('SKIP')

build() {
  cd "$srcdir/fcitx5-chewing-fuzzy"
  cmake -GNinja -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=/usr/lib .
  ninja
}

check() {
  cd "$srcdir/fcitx5-chewing-fuzzy"
  ninja test
}

package() {
  cd "$srcdir/fcitx5-chewing-fuzzy"
  DESTDIR="$pkgdir" ninja install
}
