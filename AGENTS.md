# AGENTS.md

## Purpose

`pipewire-raop` builds only the RAOP/AirPlay PipeWire modules
(`libpipewire-module-raop-discover.so` and `libpipewire-module-raop-sink.so`)
from the upstream PipeWire release tag matching the installed PipeWire
version. Arch's official `extra/pipewire-zeroconf` package contains the same
modules (plus zeroconf/RTP/Snapcast modules); this project is for building
just RAOP independently.

## Rules

- Keep `pkgver` in sync with `pipewire`, `libpipewire` and `pipewire-audio`
  installed from Arch; the package pins `1:${pkgver}-1` in `depends`.
- Source is the official upstream PipeWire tag
  `https://gitlab.freedesktop.org/pipewire/pipewire.git#tag=${pkgver}`.
  Verify the `b2sums` value against the tag's `git archive` (and against
  Arch's `pipewire` PKGBUILD) when bumping; do not pull from forks or mirrors.
- Never install this package together with `pipewire-zeroconf`: both own
  `/usr/lib/pipewire-0.3/libpipewire-module-raop-*.so`.
- Package only the two RAOP modules. Do not install the other PipeWire files
  built for the compile into `$pkgdir`.
- Regenerate `.SRCINFO` with `makepkg --printsrcinfo > .SRCINFO` after any
  PKGBUILD change.
- Do not commit `src/`, `pkg/`, `out/`, the bare `pipewire/` clone or package
  archives.
- Build with `makepkg -f`; install with `pacman -U`.

## Verified versions

- `pipewire-raop` 1.6.12-1 — matches `pipewire 1:1.6.12-1`
- Upstream source tag `1.6.12` (git archive b2sum
  `2763249fa5180ea2deb65959586733abfd19b3f36c0d7e17f5f686dd9331c45f10cf9252c72dc1ed4d51d14f5476be61d2a598a6200a82f1c996f39ea417c081`,
  same as Arch's `pipewire` PKGBUILD)
- Build verified with only base-devel + `meson ninja avahi openssl opus`
  installed.
