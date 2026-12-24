# Changelog

[🇩🇪 Deutsch](CHANGELOG.md) · 🇬🇧 English

## 0.1.0 – 2026-11-22

First release.

- Algorithms: Gaussian, Box (1–5 passes), Dual Kawase, Pixelate (square/hexagon)
- Types: Area, Directional, Zoom (with a sharp centre), Tilt-shift
- Masks: Crop, Rectangle, Circle, Source, Image – soft edge, invert, channel selection
- Background compositing: blur together or frosted glass
- Uniform radius for all algorithms (standard deviation = radius / 2)
- OBS 33 plugin layout with `manifest.json`, user interface in German and English
- Windows installer, ZIP for Windows, packages for Linux and macOS

### Improvements after the code review
- Image and luminance masks are evaluated perceptually (50 % grey = 50 % blur)
- If a GPU intermediate step fails, the source is shown unchanged instead of disappearing briefly
- Intermediate images that are no longer needed are released after approx. 2 seconds (less VRAM)
- Zoom blur with double sampling for large radii (no more steps)
- The version numbers of Cargo and `manifest.json` are compared by a test
