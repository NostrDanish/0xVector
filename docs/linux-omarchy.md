# Vector on Arch Linux / Omarchy

## The AppImage startup failure (v0.6.0-19)

The release AppImage bundles older copies of `libwayland-client.so.0`,
`libwayland-egl.so.1`, `libxcb-randr.so.0`, `libxcb-shm.so.0` and
`libxkbcommon.so.0`. On current Arch-based systems, those libraries can
shadow the system copies through `LD_LIBRARY_PATH`. The RADV Vulkan ICD
links against the system Wayland client library, so the shadowed copy can
prevent the ICD from loading; wgpu then finds no graphics backend and the
app panics at startup:

```
main window: Failed to create surface: Failed to create surface for any enabled backend: {}
```

The AppImage also needs `fuse2` to mount.

### Workaround (keep the AppImage)

Preload the system copies before launching:

```sh
export LD_PRELOAD="/usr/lib/libwayland-client.so.0:/usr/lib/libwayland-egl.so.1:/usr/lib/libxcb-randr.so.0:/usr/lib/libxcb-shm.so.0:/usr/lib/libxkbcommon.so.0"
./Vector.AppImage
```

### Native Arch package (recommended)

The native package links against the system libraries, so it avoids the
AppImage's bundled-library collision and FUSE mount.

Build requirements: `base-devel` and Git. `makepkg` installs the package's
declared build and runtime dependencies when run with `-s`.

```sh
sudo pacman -S --needed base-devel git
git clone --branch omarchy --depth 1 https://github.com/NostrDanish/0xVector.git
cd 0xVector/packaging/arch
makepkg -si
```

Run `makepkg` as your normal user, not as root. Run it from `packaging/arch`
so the local desktop entry and icon sources are found.

The PKGBUILD pins the source to the upstream `v0.6.0-19` commit and verifies
the desktop entry and icon with SHA-256 checksums. It builds the full client,
including its current local voice-AI support, against the host's system
libraries.

### Updating

This branch currently contains a build recipe, not a published AUR package
or signed pacman repository. The in-app updater does not yet identify
pacman-managed installs. When this repository publishes a packaging update,
pull the branch and rebuild:

```sh
cd 0xVector
git pull --ff-only
cd packaging/arch
makepkg -si
```

The PKGBUILD's `pkgver` and pinned upstream commit are updated together when
a new upstream release is adopted.

## Desktop integration

- `StartupWMClass=io.vectorapp` matches the window identity used by the GPUI
  client, helping taskbars group the window with its launcher.
- `TryExec`, `Terminal=false`, and `StartupNotify=true` provide normal desktop
  launcher metadata.
- The desktop entry registers the `vector://` URL scheme.
