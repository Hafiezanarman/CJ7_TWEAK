# CJ7_TWEAK Changelog

## v1.0.4 (104) - Live Animated Banner
- Replaced the static WebUI banner with an animated APNG (`webroot/assets/banner.png`).
- Added a soft diagonal light sweep with drifting sparkles, then a short hold on the
  clean artwork; the first frame also acts as a still fallback for viewers that do
  not support APNG.
- Optimized to 1095x504 / 256 colors (~2.0 MB), 12 FPS, 4.6s loop (2.7s sweep + 2s hold).
- Animation is display:none when another WebUI page is active, so it stops off-screen.
- Updated version metadata to v1.0.4.

