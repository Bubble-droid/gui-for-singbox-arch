# gui-for-singbox-arch

Arch Linux packaging for [GUI.for.SingBox](https://github.com/Bubble-droid/GUI.for.SingBox).

This repository contains the native Arch Linux VCS `PKGBUILD`
(`gui-for-singbox-git`), its pacman install scriptlet, and the optional
`gui-for-singbox-alpha-core` wrapper package. It tracks the application
repository's `dev` branch and is maintained as an independent Git repository.

## Build

Clone this repository, then run:

```bash
git clone https://github.com/Bubble-droid/gui-for-singbox-arch.git
cd gui-for-singbox-arch
makepkg -si
```

To build without installing missing dependencies or the resulting package:

```bash
makepkg -C -c -d
```

The stable core comes from the Arch repository `sing-box` package. The alpha
core is not bundled by default; `gui-for-singbox-git` lists
`gui-for-singbox-alpha-core` as an optional dependency. Build and install it
manually only when the alpha channel is needed:

```bash
cd gui-for-singbox-alpha-core
makepkg -si
```

That package installs `/usr/lib/gui-for-singbox/cores/sing-box-alpha`, which
the GUI and daemon use automatically once present.

`pkgver()` derives the main package version from the checked-out application
commit. When bumping the alpha core, update `pkgver` and `_singbox_alpha` along
with the architecture checksums in `gui-for-singbox-alpha-core/PKGBUILD` (for
example with `updpkgsums`).
