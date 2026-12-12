# Maintainer: sammyyakk
pkgname=rustyfiles-git
pkgver=r2512.b29346bc
pkgrel=1
pkgdesc="Fast file manager written in Rust (GPUI), experimental Linux build"
arch=('x86_64' 'aarch64')
url="https://github.com/gelenmedya/rustyfiles"
license=('MIT')
depends=('wayland' 'libxkbcommon' 'libxkbcommon-x11' 'vulkan-icd-loader' 'fontconfig' 'freetype2' 'alsa-lib' 'libxcb' 'xdg-utils')
makedepends=('git' 'cargo' 'clang' 'cmake' 'pkgconf')
optdepends=('xdg-desktop-portal-hyprland: portal integration on Hyprland'
            'xdg-desktop-portal-gtk: file chooser / portal fallback')
provides=('rustyfiles')
conflicts=('rustyfiles')
options=('!lto')
# Upstream main does not build the Linux app until PR #1910 lands; until then build that branch.
# After it merges: git+https://github.com/gelenmedya/rustyfiles.git
source=("$pkgname::git+https://github.com/Filliall/rustyfiles.git#branch=linux-pr3-cfg"
        'com.rustyfiles.linux.desktop'
        # temporary, drop once merged upstream: gelenmedya/rustyfiles#2096 and the #1910 app_id note
        '0001-unix-clean-path.patch'
        '0002-wayland-app-id.patch')
sha256sums=('SKIP'
            'e789d0e0d3d74d3bd9e64bb959884be04685c0eb4cc63b1934312b897e6ec256'
            'e60b7a4e4ff566d6bcb409e45ca8fc531417af6bc1b14f5ee18d275298d92694'
            '6fa6552856998842bc8a2b8e92e9e7ef26b4a72c2598ff40e2a88851ed50fb5b')

pkgver() {
  cd "$pkgname"
  printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short=8 HEAD)"
}

prepare() {
  cd "$pkgname"
  for p in "$srcdir"/*.patch; do patch -Np1 -i "$p"; done
  export RUSTUP_TOOLCHAIN=stable
  cargo fetch --locked --target "$(rustc -vV | sed -n 's/host: //p')"
}

build() {
  cd "$pkgname"
  export RUSTUP_TOOLCHAIN=stable
  export CARGO_TARGET_DIR=target
  cargo build --frozen --release -p rf-app --bin rustyfiles
}

package() {
  cd "$pkgname"
  install -Dm755 target/release/rustyfiles "$pkgdir/usr/bin/rustyfiles"
  install -Dm644 crates/rf-app/assets/rustyfiles.svg \
    "$pkgdir/usr/share/icons/hicolor/scalable/apps/rustyfiles.svg"
  install -Dm644 "$srcdir/com.rustyfiles.linux.desktop" \
    "$pkgdir/usr/share/applications/com.rustyfiles.linux.desktop"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
