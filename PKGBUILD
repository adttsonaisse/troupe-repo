# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream. Tidak memakai debtap dan tidak build dari source.

pkgname=troupe-bin
pkgver=0.7.0
pkgrel=1
pkgdesc='Run every coding agent from one desktop app (repack dari .deb resmi Troupe)'
arch=('x86_64')
url='https://github.com/gnoviawan/troupe'
license=('MIT')
provides=('troupe')
conflicts=('troupe' 'termul-manager')
depends=(
  'gtk3'
  'webkit2gtk-4.1'
  'libsoup3'
  'libayatana-appindicator'
  'dbus'
  'xz'
  'glib-networking'
  'xdg-utils'
  'hicolor-icon-theme'
)
optdepends=(
  'git: integrasi Git dan worktree untuk agent'
  'libsecret: penyimpanan kredensial desktop'
)
options=('!strip' '!debug')
noextract=("Troupe_${pkgver}_amd64.deb")
source=(
  "Troupe_${pkgver}_amd64.deb::https://github.com/gnoviawan/troupe/releases/download/v${pkgver}/Troupe_${pkgver}_amd64.deb"
  "${pkgname}-${pkgver}-LICENSE::https://raw.githubusercontent.com/gnoviawan/troupe/v${pkgver}/LICENSE"
)
sha256sums=(
  '37c77b95cf10fee8f5276ed3fab545dcb7d31952350e48dfd69927cb759bf330'
  '5419d54df211bc159127a8181bd685de8796582822c629ba382ca93601ff4435'
)

_deb="Troupe_${pkgver}_amd64.deb"

prepare() {
  cd "$srcdir"

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.*
  bsdtar -xf "$_deb"
}

package() {
  cd "$srcdir"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Isi data.tar.* langsung dipindahkan ke pkgdir
  bsdtar -xf data.tar.* -C "$pkgdir"

  # Semua direktori bisa dibaca/dilalui
  find "$pkgdir" -type d -exec chmod 755 {} +

  # File yang di .deb memang ber-execute bit: pertahankan execute bit-nya
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +

  # Shared library ikut perlu +x supaya dlopen bekerja
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' \) -exec chmod a+x {} +

  # .desktop dan aset data tidak boleh executable
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' \) -exec chmod 644 {} +

  # Hilangkan write bit untuk group/other pada non-symlink
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Entry point di /usr/bin dan bundled rg wajib executable
  if [[ -d "$pkgdir/usr/bin" ]]; then
    find "$pkgdir/usr/bin" -type f -exec chmod 755 {} +
  fi
  if [[ -f "$pkgdir/usr/lib/troupe/rg" ]]; then
    chmod 755 "$pkgdir/usr/lib/troupe/rg"
  fi

  # Pasang lisensi MIT upstream
  install -Dm644 "${pkgname}-${pkgver}-LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
