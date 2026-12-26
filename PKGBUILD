# Maintainer: Miroslav Pavleski <miroslav@pavleski.net>
# Standalone RAOP (AirPlay) modules for the installed PipeWire release.
# Package source: upstream PipeWire tag (same source as Arch's pipewire packages).

pkgname=pipewire-raop
pkgver=1.6.12
pkgrel=1
pkgdesc="RAOP (AirPlay) sink and discover modules for PipeWire"
arch=('x86_64')
url="https://pipewire.org"
license=('MIT')
depends=(
  "pipewire=1:${pkgver}-1"
  "pipewire-audio=1:${pkgver}-1"
  "libpipewire=1:${pkgver}-1"
  'libpipewire-0.3.so=0-64'
  'avahi'
  'libavahi-client.so=3-64'
  'libavahi-common.so=3-64'
  'openssl'
  'libcrypto.so=4-64'
  'opus'
  'libopus.so=0-64'
)
makedepends=(
  'git'
  'meson'
  'ninja'
  'pkgconf'
)
conflicts=('pipewire-zeroconf')
source=("git+https://gitlab.freedesktop.org/pipewire/pipewire.git#tag=${pkgver}")
b2sums=('2763249fa5180ea2deb65959586733abfd19b3f36c0d7e17f5f686dd9331c45f10cf9252c72dc1ed4d51d14f5476be61d2a598a6200a82f1c996f39ea417c081')

build() {
  local meson_options=(
    --prefix=/usr
    --libdir=lib
    --buildtype=plain
    --wrap-mode=nodownload
    -Ddocs=disabled
    -Dman=disabled
    -Dtests=disabled
    -Dexamples=disabled
    -Dgstreamer=disabled
    -Dgstreamer-device-provider=disabled
    -Dsession-managers=[]
    -Dpipewire-alsa=disabled
    -Dpipewire-jack=disabled
    -Dpipewire-v4l2=disabled
    -Dlibsystemd=disabled
    -Dbluez5=disabled
  )

  meson setup build pipewire "${meson_options[@]}"
  meson compile -C build
}

package() {
  # Install through Meson so the RUNPATH is rewritten for /usr/lib/pipewire-0.3,
  # then keep only the RAOP modules; everything else comes from Arch's
  # pipewire, pipewire-audio and libpipewire packages.
  DESTDIR="${pkgdir}" meson install -C build --no-rebuild

  find "${pkgdir}" -type f ! -name 'libpipewire-module-raop-*.so' -delete
  find "${pkgdir}" -type l -delete
  find "${pkgdir}" -depth -type d -empty -delete

  chmod 755 "${pkgdir}"/usr/lib/pipewire-0.3/libpipewire-module-raop-*.so
}
