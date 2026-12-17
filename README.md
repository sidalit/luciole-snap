<div align="center">

<img src="snap/gui/luciole.png" alt="Luciole logo" width="128" />

# Luciole

**Browse and organize files in a native Wayland window**

[![luciole](https://snapcraft.io/luciole/badge.svg)](https://snapcraft.io/luciole)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Luciole](https://github.com/noctalia-dev/luciole), Noctalia’s native Wayland file manager.

</div>

---

## Getting Started

<a href="https://snapcraft.io/luciole"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install luciole
```

## Configure

Launch Luciole from your application menu or run `luciole ~/Documents`.
Use Luciole’s settings to adjust the view and shortcuts. To manage files
on already mounted USB drives and other removable media, connect:

```bash
sudo snap connect luciole:removable-media
```

## Limitations

- Requires a Wayland session and EGL/OpenGL ES support.
- The snap can manage non-hidden files in your home directory and on
  connected removable storage. System directories, host Trash, GVfs
  network locations and mounting or unlocking drives are outside its
  supported scope.
- The host file chooser backend, host application and terminal launchers,
  and custom scripts that depend on host programs are outside its supported scope.
- Video and PDF thumbnail helpers are not included.

## Build

```bash
git clone https://github.com/sidalit/luciole-snap.git
cd luciole-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/luciole-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/noctalia-dev/luciole/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/luciole-snap/blob/main/LICENSE).
