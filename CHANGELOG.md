# CJ7_TWEAK Changelog

## v1.0.9 (109) - Realistic WebUI
- WebUI redesigned as a solid dark dashboard: one accent, 12–28 px type scale,
  clear page headings, 8 px spacing, and no glass/glow/orb decoration.
- Floating stat cards merged into per-page status strips; duplicate page
  headers removed so each page has one title and one refresh action.
- CPU gauge now reflects real usage; status labels use sentence case.
- Preserved all live controls, ids, readouts, and the local-only asset policy.
- README reorganized with a table of contents, an install-first flow, and
  reference tables for features, CLI commands, config keys, and paths.
- Installer upgrade now harvests engine/user edits from the live module
  `config/` before restoring the saved Zygisk config.
- Documented the engine log tag as `adb logcat -s GamingTweak`.
- Updated version metadata to v1.0.9.

