# Vector on Linux / Omarchy

## The AppImage crash (v0.6.0-19)

The release AppImage bundles its own copies of `libwayland-client.so.0`,
`libwayland-egl.so.1`, `libxcb-randr.so.0`, `libxcb-shm.so.0` and
`libxkbcommon.so.0`. On systems with a newer stack (Arch, Omarchy), those
bundled copies shadow the system ones through `LD_LIBRARY_PATH`. The RADV
Vulkan ICD links against the system `libwayland-client`, so the shadowed
(older) copy fails to load the ICD, wgpu finds no graphics backend, and the
app panics at startup:

```
main window: Failed to create surface: Failed to create surface for any enabled backend: {}
```

The AppImage also needs `fuse2` to mount at all.

### Workaround (keep the AppImage)

Preload the system copies before launching:

```sh
export LD_PRELOAD="/usr/lib/libwayland-client.so.0:/usr/lib/libwayland-egl.so.1:/usr/lib/libxcb-randr.so.0:/usr/lib/libxcb-shm.so.0:/usr/lib/libxkbcommon.so.0"
./Vector.AppImage
```

### Proper fix (native build)

Build against system libraries — no AppImage, no FUSE, no shadowing:

```sh
# Arch/Omarchy
makepkg -si packaging/arch/PKGBUILD
```

Build requirements beyond the PKGBUILD's makedepends: the whisper.cpp
submodule of the whisper-rs git dependency must be initialized by hand
(cargo does not init submodules of git dependencies) — the PKGBUILD does
this after `cargo fetch`.

## Desktop integration

- Window class is `io.vectorapp` (Tauri-style bundle id, kept by the GPUI
  client). Desktop entries must set `StartupWMClass=io.vectorapp` or the
  taskbar won't group the window and launch-or-focus helpers will stack
  new windows instead of focusing.
- The app registers the `vector://` URL scheme.