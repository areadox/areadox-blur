# Areadox Blur

[🇩🇪 Deutsch](README.md) · 🇬🇧 English

A blur filter for **OBS Studio 33+** in the style of
[Composite Blur](https://github.com/FiniteSingularity/obs-composite-blur) –
written entirely in **Rust**, without C code and without needing the OBS SDK to build.

![Preview – rendered with libobs 33.0.3](docs/preview.png)

## Features

| Area | Options |
|---|---|
| **Algorithms** | Gaussian, box (1–5 passes), dual Kawase, pixelate (square / hexagon) |
| **Types** | area, directional (motion), zoom (with sharp centre), tilt-shift (rotatable) |
| **Masks** | crop, rectangle (rotated, rounded corners), circle, other source, image file – each with a soft edge and invert; source/image via alpha, luminance or R/G/B (perceptual: 50 % grey = half strength) |
| **Background** | place any source or scene behind the source: *blur together* (like Composite Blur) or *frosted glass* (only the background is blurred, the source stays sharp) |

Uniform **radius**: with all algorithms a radius of *r* pixels corresponds to
a standard deviation of *r*/2 – Gaussian, box and dual Kawase are equally strong at the same
radius (measured at an edge in libobs, deviation < 5 %).
Large radii (up to 500 px) are automatically computed on downscaled intermediate images
so that performance stays constant.

### OBS 33 standard

* **New plugin layout** of OBS 33 (no “Legacy” label in the plugin manager)
* `data/manifest.json` with name, version, description and links for the plugin manager
* libobs API 33.0 (`obs_source_info` incl. all OBS 33 fields, layout checked at compile time)
* Colour-space aware (`OBS_SOURCE_SRGB`, `video_get_color_space`, SDR and HDR/16-bit float);
  internally it computes with premultiplied alpha in linear light – no dark edges
* Sources are referenced by **UUID** (renaming breaks nothing)
* Interface in **German and English**

## Installation

The ready-made packages are under [Releases](https://github.com/areadox/areadox-blur/releases) (built by GitHub CI). Changes are listed in the [CHANGELOG](CHANGELOG.en.md).

**Windows:** run `areadox-blur-<version>-windows-x64-installer.exe` (admin rights required) –
the installer puts the plugin in the OBS 33 path and can be removed again via *Apps & Features*.
Alternatively, unpack the ZIP manually:

| System | Target folder |
|---|---|
| Windows | `C:\ProgramData\obs-studio\plugins\areadox-blur\` (contains `areadox-blur.dll` and `data\`) |
| Linux | `~/.local/share/obs-studio/plugins/areadox-blur/` (contains `areadox-blur.so` and `data/`) |
| macOS | `~/Library/Application Support/obs-studio/plugins/areadox-blur.plugin` |

Then restart OBS → right-click a source → *Filters* → ➕ → **Areadox Blur**.

## Building it yourself

Requirement: Rust (stable, ≥ 1.80). An OBS SDK is **not** needed – on
Windows `rustc` generates the imports for `obs.dll` itself (`raw-dylib`), on
Linux/macOS OBS resolves the symbols at load time.

```powershell
# Windows (PowerShell)
.\scripts\package.ps1            # -> dist\areadox-blur-<version>-windows-x64.zip
.\scripts\package.ps1 -Install   # also install (admin PowerShell)
iscc /DAppVersion=0.1.0 installer\areadox-blur.iss   # installer (Inno Setup 6)
```

```bash
# Linux / macOS
scripts/package.sh               # -> dist/...
scripts/package.sh --install     # also install for the current user
```

## Usage tips

* **Frosted glass effect:** put the filter on a semi-transparent overlay, choose
  the game source as background, mode *frosted glass*. Source and background should both have the
  canvas size so that they line up.
* **Blur an area:** background *together* + mask *rectangle* gives a
  blurred panel with rounded corners.
* If the filter's own scene is chosen as background, the filtered source appears in it
  unfiltered (protection against endless recursion).

## Project structure

```
src/lib.rs        module entry point (obs_module_load, locale, metadata)
src/ffi.rs        hand-written libobs 33 bindings
src/filter.rs     filter life cycle, settings, source references
src/props.rs      properties dialog
src/render.rs     GPU pipeline (capture → background → blur → tilt/mask → output)
core/             OBS-independent logic with unit tests (planning, geometry, calibration)
data/effects/     shaders in the OBS effect format (OBS translates them for Direct3D 11 and OpenGL)
data/locale/      de-DE / en-US
installer/        Inno Setup script for the Windows installer
tests/harness/    integration test against a real libobs built headless
```

### Tests

```bash
cargo test --workspace                        # unit tests
OBS_SRC=/path/to/obs-studio tests/harness/run.sh   # renders all modes in libobs
```

The integration test loads the plugin in libobs (OpenGL via Xvfb), renders every
algorithm, type, mask and both background modes, and checks the
recursion protection and the release of source references.

## Support

If the plugin helps you, I'd appreciate a coffee: [ko-fi.com/areadox](https://ko-fi.com/areadox) – voluntary, no strings attached.

## Licence

GPL-2.0-or-later (like OBS Studio, whose libobs the plugin is linked against).
Composite Blur by FiniteSingularity served as the functional model; code and
shaders were written from scratch.
