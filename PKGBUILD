# Maintainer: Your Name <your@email.com>
pkgname=flaci
pkgver=r10.b50e5fb
pkgrel=1
pkgdesc="Formal languages, abstract automata, compiler and interpreter (Electron app)"
arch=('any')
url="https://github.com/legymhueck/FLACI"
license=('MIT')
depends=('electron')
makedepends=('npm' 'git')
provides=('flaci')
conflicts=('flaci')
source=("git+https://github.com/legymhueck/FLACI.git")
sha256sums=('SKIP')

pkgver() {
  cd FLACI
  printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

prepare() {
  cd FLACI
  npm install
}

package() {
  cd FLACI

  # Install app files
  install -dm755 "$pkgdir/usr/lib/$pkgname"
  cp -r . "$pkgdir/usr/lib/$pkgname"

  # ng-sortable is installed via npm but index.html expects it under libs/
  # The repo contains an empty libs/ng-sortable dir; replace it with a symlink
  rm -rf "$pkgdir/usr/lib/$pkgname/libs/ng-sortable"
  ln -sf "/usr/lib/$pkgname/node_modules/ng-sortable" \
    "$pkgdir/usr/lib/$pkgname/libs/ng-sortable"

  # Remove files that don't belong in the installed package
  rm -rf "$pkgdir/usr/lib/$pkgname/.git"
  rm -f  "$pkgdir/usr/lib/$pkgname/.gitignore"
  rm -f  "$pkgdir/usr/lib/$pkgname/build.command"
  rm -f  "$pkgdir/usr/lib/$pkgname/flaciLogo.icns"
  rm -f  "$pkgdir/usr/lib/$pkgname/flaciLogo.ico"

  # Launcher script
  install -dm755 "$pkgdir/usr/bin"
  cat > "$pkgdir/usr/bin/flaci" << 'EOF'
#!/bin/sh
exec electron /usr/lib/flaci "$@"
EOF
  chmod +x "$pkgdir/usr/bin/flaci"

  # Icon
  install -Dm644 flaciLogo.png \
    "$pkgdir/usr/share/pixmaps/flaci.png"

  # Desktop entry
  install -Dm644 "$srcdir/../flaci.desktop" \
    "$pkgdir/usr/share/applications/flaci.desktop"

  # License
  install -Dm644 LICENSE \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
