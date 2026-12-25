# Maintainer: Bubble-droid <169905840+Bubble-droid@users.noreply.github.com>
#
# Arch Linux VCS package recipe for gui-for-singbox-git. Build it manually
# with makepkg; it is intentionally not wired into the application repository's
# Makefile, scripts/task.sh, or GitHub Actions.
#
# Arch package versions cannot contain hyphens. Dropping the hyphen from the
# git describe tag (v2.0.0-alpha.3 -> 2.0.0alpha.3) keeps vercmp ordering
# before 2.0.0; replacing it with an underscore would sort after 2.0.0.

pkgname=gui-for-singbox-git
pkgver=2.0.0alpha.3.r8.g0f4693d
pkgrel=1
pkgdesc="A GUI client for sing-box (git)"
arch=('x86_64' 'aarch64')
url="https://github.com/Bubble-droid/GUI.for.SingBox"
license=('GPL-3.0-or-later')
depends=('gtk3' 'webkit2gtk-4.1' 'polkit' 'systemd' 'sing-box')
makedepends=('git' 'go' 'gcc' 'pkgconf' 'nodejs' 'pnpm' 'gtk3' 'webkit2gtk-4.1')
optdepends=(
  'kconfig: Configure KDE system proxy'
  'glib2: Configure GNOME system proxy'
  'networkmanager: Automatically configure system DNS'
)
provides=('gui-for-singbox' 'gui.for.singbox')
conflicts=('gui-for-singbox' 'gui-for-singbox-bin')
# Strip Go binaries explicitly with -s -w so makepkg does not rewrite them or
# the bundled upstream alpha core.
options=('!debug' '!lto' '!strip')
install=gui-for-singbox-git.install

_basepkg=gui-for-singbox
_singbox_alpha=1.15.0-beta.4

source=("${pkgname}::git+https://github.com/Bubble-droid/GUI.for.SingBox.git#branch=dev")
source_x86_64=(
  "https://github.com/SagerNet/sing-box/releases/download/v${_singbox_alpha}/sing-box-${_singbox_alpha}-linux-amd64-glibc.tar.gz"
)
source_aarch64=(
  "https://github.com/SagerNet/sing-box/releases/download/v${_singbox_alpha}/sing-box-${_singbox_alpha}-linux-arm64-glibc.tar.gz"
)
sha256sums=('SKIP')
sha256sums_x86_64=(
  '1b693e01782eb17333e4535fa5e977445d53f34ac31baedc4c10e89c1a273159'
)
sha256sums_aarch64=(
  '6a8be0190c4fb5c3087f16405ea1103c8431cf823ca23ea5474107816516a5f2'
)

pkgver() {
  cd "${srcdir}/${pkgname}"
  git describe --long --tags --abbrev=7 --match 'v*.*.*' \
    | sed -e 's/^v//' -e 's/-\([0-9][0-9]*\)-g/\.r\1\.g/' -e 's/-//g'
}

build() {
  cd "${srcdir}/${pkgname}"

  local go_module="github.com/Bubble-droid/GUI.for.SingBox"
  local app_version git_commit git_tree_state build_date
  app_version="$(git describe --tags --always --match 'v*.*.*')"
  git_commit="$(git rev-parse HEAD)"
  if [[ -z "$(git status --porcelain)" ]]; then
    git_tree_state="clean"
  else
    git_tree_state="dirty"
  fi
  build_date="$(date -u -d "@${SOURCE_DATE_EPOCH:-$(date +%s)}" +%Y-%m-%dT%H:%M:%SZ)"
  local ldflags=(
    "-X '${go_module}/internal/build.GitVersion=${app_version}'"
    "-X '${go_module}/internal/build.GitCommit=${git_commit}'"
    "-X '${go_module}/internal/build.GitTreeState=${git_tree_state}'"
    "-X '${go_module}/internal/build.BuildDate=${build_date}'"
    "-X '${go_module}/internal/build.BuiltBy=${PACKAGER:-makepkg}'"
    "-X '${go_module}/internal/build.SystemPackage=true'"
  )

  pnpm --dir frontend install --frozen-lockfile
  VITE_APP_VERSION="${app_version}" pnpm --dir frontend build-only

  CGO_ENABLED=1 go build -buildvcs=false -trimpath \
    -tags 'desktop,production,webkit2_41,devtools' \
    -ldflags "-s -w ${ldflags[*]}" \
    -o "${srcdir}/${_basepkg}" .

  CGO_ENABLED=0 go build -buildvcs=false -trimpath \
    -ldflags "-s -w -X '${go_module}/internal/daemon.Version=${app_version}'" \
    -o "${srcdir}/${_basepkg}-daemon" ./cmd/daemon
}

package() {
  cd "${srcdir}/${pkgname}"

  local core_arch
  case "$CARCH" in
    x86_64) core_arch=amd64 ;;
    aarch64) core_arch=arm64 ;;
    *)
      printf 'Unsupported architecture: %s\n' "$CARCH" >&2
      return 1
      ;;
  esac

  local alpha_dir="${srcdir}/sing-box-${_singbox_alpha}-linux-${core_arch}-glibc"

  install -Dm0755 "${srcdir}/${_basepkg}" "${pkgdir}/usr/lib/${_basepkg}/${_basepkg}"
  install -Dm0755 "${srcdir}/${_basepkg}-daemon" "${pkgdir}/usr/lib/${_basepkg}/${_basepkg}-daemon"
  install -Dm0755 packaging/linux/gui-for-singbox.sh "${pkgdir}/usr/bin/${_basepkg}"

  # The stable core comes from the Arch sing-box package. Keep the launcher's
  # expected path as a symlink, but point the daemon at the real binary because
  # it rejects symlinked cores.
  install -d "${pkgdir}/usr/lib/${_basepkg}/cores"
  ln -s /usr/bin/sing-box "${pkgdir}/usr/lib/${_basepkg}/cores/sing-box"
  install -Dm0755 "${alpha_dir}/sing-box" "${pkgdir}/usr/lib/${_basepkg}/cores/sing-box-alpha"

  install -Dm0644 packaging/linux/systemd/gui-for-singbox-daemon.socket \
    "${pkgdir}/usr/lib/systemd/system/gui-for-singbox-daemon.socket"
  local daemon_service="${pkgdir}/usr/lib/systemd/system/gui-for-singbox-daemon.service"
  install -Dm0644 packaging/linux/systemd/gui-for-singbox-daemon.service "$daemon_service"
  sed -i "s|--stable-core /usr/lib/${_basepkg}/cores/sing-box|--stable-core /usr/bin/sing-box|" "$daemon_service"
  install -Dm0644 packaging/linux/sysusers/gui-for-singbox.conf \
    "${pkgdir}/usr/lib/sysusers.d/gui-for-singbox.conf"
  install -Dm0644 packaging/linux/tmpfiles/gui-for-singbox.conf \
    "${pkgdir}/usr/lib/tmpfiles.d/gui-for-singbox.conf"
  install -Dm0644 packaging/linux/completions/gui-for-singbox.bash \
    "${pkgdir}/usr/share/bash-completion/completions/gui-for-singbox"
  install -Dm0644 packaging/linux/completions/_gui-for-singbox \
    "${pkgdir}/usr/share/zsh/site-functions/_gui-for-singbox"
  install -Dm0644 packaging/linux/completions/gui-for-singbox.fish \
    "${pkgdir}/usr/share/fish/vendor_completions.d/gui-for-singbox.fish"
  install -Dm0644 packaging/linux/gui-for-singbox.desktop \
    "${pkgdir}/usr/share/applications/gui-for-singbox.desktop"
  install -Dm0644 packaging/linux/gui-for-singbox.rules \
    "${pkgdir}/usr/share/polkit-1/rules.d/99-gui-for-singbox.rules"
  install -Dm0644 build/appicon.png \
    "${pkgdir}/usr/share/icons/hicolor/256x256/apps/gui-for-singbox.png"

  install -Dm0644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm0644 "${alpha_dir}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/sing-box/LICENSE"
}
