# shellcheck disable=SC1091,SC2034,SC2148,SC2154
# ^ makepkg provides srcdir/pkgdir/pkgver/pkgname at runtime and sources this
#   file itself (no shebang, no `source` lines), so shellcheck's usual
#   complaints (undefined vars, unused vars, missing shebang) are false here.

# Maintainer: pi <pi@localhost>
# Based on the AUR 'handy' package (source build via Tauri CLI),
# built from the TinyASR fork branch with --features tinyasr.

pkgname=handy-tinyasr-git
pkgver=0.10.3
pkgrel=1
pkgdesc="Open source and extensible speech-to-text application that works completely offline (TinyASR fork build)"
arch=(x86_64)
url="https://github.com/izzzzzi/Handy"
license=(MIT GPL-3.0-or-later)
depends=(
  alsa-lib
  cairo
  libgcc
  gdk-pixbuf2
  glib2
  glibc
  gtk3
  hicolor-icon-theme
  libevdev
  libsoup3
  openssl
  vulkan-icd-loader
  webkit2gtk-4.1
  libappindicator-gtk3
  gtk-layer-shell
)
makedepends=(
  appmenu-gtk-module
  bun
  cargo
  clang
  cmake
  dpkg
  git
  nodejs
  pkgconf
  pwgen
  shaderc
  spirv-headers
  vulkan-headers
)
optdepends=(
  'wtype: Wayland virtual input support'
  'xdotool: X11 virtual input support'
  'kwtype-git: KDE Plasma virtual input support'
)
options=('!lto')

# Pinned revisions for reproducibility.
# _handy_commit: git rev-parse feature/tinyasr HEAD of izzzzzi/Handy
# _tinyasr_commit: revpin of TinyASR referenced by the fork (models/ + VAD)
_handy_commit="168a3d376672ae150cdf49d4ce3e36ee383e72e9"
_tinyasr_commit="fe093cb214523821999dc66caca0a5ba0d87c07e"

source=(
  "handy-src::git+https://github.com/izzzzzi/Handy.git#branch=feature/tinyasr"
)
provides=("handy")
conflicts=("handy" "handy-bin" "handy-tinyasr-bin")
b2sums=('SKIP')

prepare() {
  cd "${srcdir}/handy-src" || return 1
  git checkout -q "${_handy_commit}"
  git reset -q --hard
}

build() {
  cd "${srcdir}/handy-src" || return 1

  bun install

  # One-shot updater key, only to satisfy the bundler (same as AUR 'handy').
  local password
  password=$(pwgen -sc 16 1)
  bun tauri signer generate -w "${srcdir}/handy.key" -p "$password" > /dev/null
  export TAURI_SIGNING_PRIVATE_KEY="${srcdir}/handy.key"
  export TAURI_SIGNING_PRIVATE_KEY_PASSWORD="$password"
  export RUSTUP_TOOLCHAIN=stable

  # Fetch the TinyASR VAD model: it is compiled into the binary via
  # include_bytes! in src-tauri/src/engine_supervisor/worker/tinyasr.rs.
  # Partial clone: we only need two files, not the multi-GB model packs.
  rm -rf "${srcdir}/tinyasr-fetch"
  git clone -q --depth 1 --filter=blob:none --no-checkout \
    https://github.com/dkaraush/tinyasr.git "${srcdir}/tinyasr-fetch"
  git -C "${srcdir}/tinyasr-fetch" fetch -q --depth 1 origin "${_tinyasr_commit}"
  git -C "${srcdir}/tinyasr-fetch" checkout -q FETCH_HEAD -- \
    models/silero_vad.onnx.gz LICENSE
  install -Dm644 "${srcdir}/tinyasr-fetch/models/silero_vad.onnx.gz" \
    "${srcdir}/handy-src/src-tauri/silero_vad.onnx.gz"

  # Tauri CLI injects turi/custom-protocol (production mode: frontend is
  # embedded and served via turi://localhost, no dev server on :1420).
  bun tauri build --bundles deb --features tinyasr
}

package() {
  cd "${srcdir}/handy-src" || return 1

  local bundle_dir="src-tauri/target/release/bundle/deb"
  local data_dir
  data_dir=$(find "${bundle_dir}" -mindepth 2 -maxdepth 2 -type d -name data \
    -path "*Handy_${pkgver}_*/data" -print -quit 2>/dev/null)
  if [ -n "${data_dir}" ]; then
    cp -a "${data_dir}"/. "${pkgdir}/"
  else
    local tarball
    tarball=$(find "${bundle_dir}" -mindepth 2 -maxdepth 2 -type f -name 'data.tar.*' \
      -path "*Handy_${pkgver}_*/data.tar.*" -print -quit 2>/dev/null)
    [ -n "${tarball}" ] || error "deb bundle payload not found"
    bsdtar -xf "${tarball}" -C "${pkgdir}"
  fi

  # Licenses: Handy (MIT) + TinyASR code and model packs (GPL-3.0-or-later).
  install -Dm644 LICENSE \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.handy-MIT"
  install -Dm644 "${srcdir}/tinyasr-fetch/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.tinyasr-GPL-3.0-or-later"

  # Desktop entry: brand it as the TinyASR build, keep upstream categories.
  local desktop
  for desktop in "${pkgdir}"/usr/share/applications/*.desktop; do
    [ -e "${desktop}" ] || continue
    sed -i \
      -e 's/^Name=.*/Name=Handy (TinyASR)/' \
      -e 's/^Comment=.*/Comment=Offline speech-to-text with TinyASR models/' \
      -e 's/^Categories=/Categories=Utility;/' \
      "${desktop}"
  done

  # Icons (same set as AUR 'handy').
  install -Dm644 src-tauri/icons/32x32.png \
    "${pkgdir}/usr/share/icons/hicolor/32x32/apps/handy.png"
  install -Dm644 src-tauri/icons/64x64.png \
    "${pkgdir}/usr/share/icons/hicolor/64x64/apps/handy.png"
  install -Dm644 src-tauri/icons/128x128.png \
    "${pkgdir}/usr/share/icons/hicolor/128x128/apps/handy.png"
  install -Dm644 src-tauri/icons/128x128@2x.png \
    "${pkgdir}/usr/share/icons/hicolor/128x128@2/apps/handy.png"
  install -Dm644 src-tauri/icons/128x128@2x.png \
    "${pkgdir}/usr/share/icons/hicolor/256x256/apps/handy.png"
}