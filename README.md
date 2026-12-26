# pipewire-raop — standalone PipeWire RAOP modules

Builds only the **RAOP/AirPlay** modules for the PipeWire version installed on
this machine:

- `libpipewire-module-raop-discover.so` — mDNS/Avahi discovery of AirPlay
  receivers (`_raop._tcp`)
- `libpipewire-module-raop-sink.so` — RAOP sink (AirPlay sender)

Current target: **PipeWire 1.6.12** (`extra/pipewire 1:1.6.12-1`).

This package is published through the
[ArchPackages pacman repository](https://archpackages.github.io/archrepo/)
([source](https://github.com/ArchPackages/archrepo)). Once that repository is
configured:

```bash
sudo pacman -S pipewire-raop
```

Related project: [ArchPackages/pa-dlna](https://github.com/ArchPackages/pa-dlna)
packages `pa-dlna` and `python-libpulse` for DLNA streaming to the same
receiver.

## Relationship to Arch packages

Arch already ships these modules in the official `extra/pipewire-zeroconf`
package (`1:1.6.12-1`), together with the zeroconf-discover, RTP-session and
Snapcast-discover modules. Installing `pipewire-zeroconf` is the simplest
solution if you want all of them.

This project exists to build and package **only the RAOP modules** from the
matching upstream PipeWire source tag, without installing the full
`pipewire-zeroconf` package. It conflicts with `pipewire-zeroconf` because both
provide the RAOP module files.

## Package contents

Installed under `/usr/lib/pipewire-0.3/`:

- `libpipewire-module-raop-discover.so`
- `libpipewire-module-raop-sink.so`

The modules are built from the upstream tag `1.6.12`
(<https://gitlab.freedesktop.org/pipewire/pipewire>), whose git archive
checksum matches the Arch `pipewire` package source.

## Build

From this directory:

```bash
makepkg -f
```

The package requires the matching PipeWire packages (`pipewire`, `libpipewire`,
`pipewire-audio` at `1:1.6.12-1`), plus `avahi`, `openssl` and `opus`.
Build dependencies are `git`, `meson`, `ninja` and `pkgconf` (base-devel).

Build an output artifact into `out/` without installing:

```bash
PKGDEST="$PWD/out" makepkg -f
```

Install:

```bash
sudo pacman -U pipewire-raop-1.6.12-1-x86_64.pkg.tar.zst
```

When PipeWire is updated, bump `pkgver` (and the checksum/source tag) here and
rebuild; the package pins the exact PipeWire version so it is not silently
loaded into an incompatible daemon.

## Enabling AirPlay discovery

After installing the modules, load the RAOP discover module. Either persist it
via a PipeWire config drop-in:

```bash
mkdir -p ~/.config/pipewire/pipewire.conf.d
cp /usr/share/pipewire/pipewire.conf.avail/50-raop.conf \
   ~/.config/pipewire/pipewire.conf.d/50-raop.conf
systemctl --user restart pipewire wireplumber
```

or load it for the running session:

```bash
pactl load-module module-raop-discover
```

Check sinks:

```bash
pactl list short sinks
```

The Yamaha R-N303D advertises AirPlay/RAOP (`_raop._tcp`, port 5000) and should
appear as a RAOP sink once discovered. If the receiver has an AirPlay password
enabled (its `_raop._tcp` TXT record shows `pw=true`), use a
`libpipewire-module-raop-discover` `stream.rules` entry matching the receiver IP
with `raop.password` in the `create-stream` action; otherwise authentication
fails with `authentication required but no raop.password property was given`.
To tune the sender latency, add `raop.latency.ms` to the module arguments; note
classic AirPlay uses a fixed receiver/sync buffer, so this does not make it a
low-latency real-time transport.

Build with `makepkg -f`; install with `pacman -U`.
