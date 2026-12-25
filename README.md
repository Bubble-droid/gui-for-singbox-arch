# gui-for-singbox-arch

Arch Linux packaging for [GUI.for.SingBox](https://github.com/Bubble-droid/GUI.for.SingBox).

This repository contains the native Arch Linux VCS `PKGBUILD` (`gui-for-singbox-git`) and its pacman install scriptlet. It tracks the application repository's `dev` branch and is referenced by the application repository as the `packaging/arch` submodule.

## Build

```bash
makepkg -si
```

To build without installing missing dependencies or the resulting package:

```bash
makepkg -C -c -d
```

`pkgver()` derives the package version from the checked-out application commit. When bumping the bundled alpha sing-box core, update `_singbox_alpha` and its architecture checksums in `PKGBUILD` (for example with `updpkgsums`).
