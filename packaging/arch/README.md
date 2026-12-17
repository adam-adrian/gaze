<!-- SPDX-FileCopyrightText: 2026 Gundu Labs -->
<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# Surface Pro 5 Arch packages

This directory builds the `gaze-sp5` package set for the Surface Pro 5 patched branch:

| Package | Replaces | Provides | Conflicts |
|---|---|---|---|
| `gaze-sp5` | `gaze-bin` | `gaze` | `gaze`, `gaze-bin` |
| `gaze-sp5-gui` | `gaze-gui-bin` | `gaze-gui` | `gaze-gui`, `gaze-gui-bin` |
| `gaze-sp5-gnome-extension` | `gaze-gnome-extension-bin` | `gaze-gnome-extension` | `gaze-gnome-extension`, `gaze-gnome-extension-bin` |

The packages link OpenCV statically from the pinned build in `scripts/build-opencv.sh`, so they do not depend on a specific system OpenCV soname. Binaries are compiled for `x86-64-v3` (Haswell and newer, including the Surface Pro 5 Kaby Lake) with thin LTO, one codegen unit, and the `lld` linker.

## Install from the GitHub Release repository

The workflow `.github/workflows/surface-arch-repo.yml` publishes the package files and a `repo-add` database to each GitHub Release. Add the repository to `/etc/pacman.conf`:

```ini
[gaze-sp5]
SigLevel = Optional TrustAll
Server = https://github.com/adam-adrian/gaze/releases/latest/download
```

Then run `sudo pacman -Syu`. The `replaces` entries offer to swap installed `gaze-bin`, `gaze-gui-bin`, and `gaze-gnome-extension-bin` packages for the `gaze-sp5` set. To install explicitly:

```sh
sudo pacman -Syu gaze-sp5 gaze-sp5-gui gaze-sp5-gnome-extension
```

Packages are unsigned; `SigLevel = Optional TrustAll` trusts HTTPS downloads from the release. Each release also includes `SHA256SUMS` for manual verification.

The repository URL always serves the newest published release, so old package versions are not retained through `pacman -Sy`; direct release URLs still hold older assets.

## Build and publish

The workflow runs on GitHub Actions with an `archlinux:latest` container. Trigger it by pushing a version tag:

```sh
git tag v0.6.2.sp5.1
git push origin v0.6.2.sp5.1
```

The tag `v<version>` (for example `v0.6.2.sp5.1`) becomes the `pkgver` (`0.6.2.sp5.1`). It can also be started manually from the `surface-0.6.2` branch with `workflow_dispatch`, providing both the package version and release tag.

The job builds with:

```sh
GAZE_OPENCV=static just build-rust
```

then runs `makepkg --nodeps --force` in this directory and uploads:

- `gaze-sp5.db`, `gaze-sp5.db.tar.gz`, `gaze-sp5.files`, `gaze-sp5.files.tar.gz`
- the three `.pkg.tar.zst` packages
- `SHA256SUMS`

### Local packaging

Build the static binaries first, then package them without changing the installed Gaze packages:

```sh
GAZE_OPENCV=static just build-rust
cd packaging/arch
SP5_PKGVER=0.6.2.sp5.1 PKGDEST="$PWD/../../dist/arch-packages" makepkg --nodeps --force
```

`PKGBUILD` reads the prebuilt artifacts from `target/release/` and `dist/opencv/`; it does not compile anything itself.
