# CJ7_TWEAK Changelog

## v1.1.4 (115) - RGB WebUI
- Added **RGB mode** toggle in Settings: animates accent UI elements (brand mark, primary buttons, meters, badges, active nav, gauge glow) with a rainbow effect.
- Overview/About titles use a subtle animated rainbow gradient when RGB mode is on.
- RGB preference is saved locally on-device (`localStorage`) and defaults to off; animations are disabled when `prefers-reduced-motion` is enabled.
- Updated version metadata to v1.1.4.

## v1.1.3 (114) - Liquid Glass WebUI
- Liquid glass material on WebUI panels and the desktop sidebar: saturated
  backdrop refraction, a static specular sheen, an inset edge highlight, and
  a soft depth shadow over the existing gradient. Instrument typography,
  layout, radii, and solid overlays stay unchanged.
- `--muted` lifted to #9d94b8 and the sheen composite gated: all text
  measures WCAG AA (16 contrast cases pass; tightest overall 4.54:1,
  tightest sheen composite 4.80:1).
- Updated version metadata to v1.1.3.

## v1.1.2 (113) - Instrument WebUI
- WebUI reskinned as a professional instrument/telemetry interface: uppercase
  tracked micro-labels, tabular numerals, monospace readouts, ruled panel
  headers, and crisper corners. Glass panels stay as a subordinate layer;
  layout, controls, and behavior are unchanged.
- Primary actions and the brand mark now use `--accent-deep` (#7c3aed): white
  text measures 5.70:1 (hover 7.10:1), closing a pre-existing AA failure on
  the old accent color.
- `--accent-2` lightened minimally (#a78bfa to #aa8efd) so footer links
  measure 4.54:1 on the gradient hotspot.
- Fixed `cj7_json_escape`: single-line values containing quotes, backslashes,
  or tabs are now actually escaped, keeping CLI and daemon JSON valid.
- Updated version metadata to v1.1.2.

## v1.1.1 (112) - Glass WebUI
- Content panels and the desktop sidebar now render as glass: a brand-tinted
  background gradient shows through a 12 px backdrop blur (6 px at 800 px and
  below).
- New fixed `body::before` gradient layer supplies what the blur refracts,
  built only from the existing accent colors.
- Sticky and fixed overlays (topbar, toast, and the mobile drawer) stay solid
  so secondary text keeps WCAG AA over content of any brightness.
- Old WebViews without `backdrop-filter` keep the previous solid surfaces
  through an `@supports` fallback.
- `--muted` lifted to #8f86a8 and the footer switched to `--text-2`: both
  failed AA over the new backgrounds and now measure 4.75:1 and 4.71:1.
- Updated version metadata to v1.1.1.

## v1.1.0 (111) - Smooth UI
- New reversible **Smooth UI** tweak: shortens the system window, transition,
  and animator scales to 0.5 for snappier navigation.
- Scales already at 0.5 or lower are left untouched, so the tweak never
  re-enables animations for users who disabled them.
- Original values are backed up in the module backup directory and restored by
  **Restore original** or `cj7_tweak restore`; missing values return to default.
- New `smooth_ui` config key (default on) and a Settings toggle. Turning it off
  stops the engine from managing the scales without touching other tweaks.
- Engine page shows each managed scale with current value, target, and status.
- New `system/game/game_tweak.sh` wrapper: `apply`, `restore`, and `status`
  for the Gaming System layer, delegating to the shared tweak registry instead
  of duplicating logic.
- Updated version metadata to v1.1.0.

## v1.0.9 (109) - Realistic WebUI
- WebUI redesigned as a solid dark dashboard: one accent, 12–28 px type scale,
  clear page headings, 8 px spacing, and no glass/glow/orb decoration.
- Floating stat cards merged into per-page status strips; duplicate page
  headers removed so each page has one title and one refresh action.
- CPU gauge now reflects real usage; status labels use sentence case.
- Preserved all live controls, ids, readouts, and the local-only asset policy.
- README reorganized with a table of contents, an install-first flow, and
  reference tables for features, CLI commands, config keys, and paths.
- Updated version metadata to v1.0.9.

## v1.0.8 (108) - Zygisk Native Gaming Engine
- Ships the prebuilt Zygisk native engine from GAMING-TWEAK v1.0.13:
  in-process launch priority, LMK hint, worker deprioritization, affinity,
  I/O priority, timer slack, socket and allocator tuning for detected games.
- Engine files: `zygisk/arm64-v8a.so` and `config/` (config.json,
  profiles.json, auto/manual game lists, whitelist, blacklist).
- Installer reports Zygisk status and never aborts when Zygisk is off; the
  shell daemon and WebUI work exactly as before without it.
- Engine config is preserved across upgrades in
  `/data/adb/cj7_tweak/zygisk/`.
- `combo_mode` stays off by default, so the engine does not duplicate the
  CJ7 daemon's global VM/IO/network tweaks.
- Updated version metadata to v1.0.8.

## v1.0.7 (107) - CPU & GPU Governor Settings
- New **CPU governor** control: pick any governor exposed by the kernel
  (`scaling_available_governors`). Applied to every cluster that supports it.
- New **GPU governor** control for KGSL / Mali devfreq controllers. Current and
  available governors are detected; controls disable themselves when the driver
  does not expose a governor.
- Governor changes go through the same safe path: validated against the kernel's
  available list, original value backed up, fully reversible.
- New CLI: `governors`, `set_cpu_governor <gov|reset>`,
  `set_gpu_governor <gov|reset>`.
- Governor targets are added to the safe tweak registry, so daemon apply and
  `restore` handle them like every other reversible tweak.
- WebUI CPU and GPU pages now include governor selectors with **Apply** and
  **Restore Original**.
- No CPU/GPU frequency limits or thermal settings are changed.
- Updated version metadata to v1.0.7.

## v1.0.6 (106) - Gaming System
- New **Gaming System** layer: while a game is in the foreground the engine
  applies gaming overrides on top of the selected profile (lower swappiness,
  tighter dirty ratios, lower vfs cache pressure, faster schedutil ramp,
  larger read-ahead) plus extra low-latency network tweaks
  (`netdev_max_backlog`, `somaxconn`, `tcp_fastopen`).
- Gaming-only tweaks are backed up under `game_*` keys and reverted when the
  game closes; the module then re-applies the balanced profile.
- New `gaming_system` config switch (default on) and toggle in Settings.
- New custom game list (`/data/adb/cj7_tweak/games.list`) with CLI
  `game_add <pkg> [name]` / `game_remove <pkg>`. Custom packages are treated
  as games by detection and shown with a `custom` badge in the WebUI.
- Games page now shows Gaming System state/profile and lets you add or remove
  custom games from the WebUI.
- Performance Engine page shows the gaming tweak targets while a session is
  active (`profile • gaming`).
- Updated version metadata to v1.0.6.

## v1.0.5 (105) - More Safe Tweaks & Real Profiles
- Added a shared tweak registry (`common/tweaks.sh`) used by both the daemon and
  the CLI, so the two can no longer drift apart.
- New safe/reversible tweaks: `vm.vfs_cache_pressure`, `vm.dirty_expire_centisecs`,
  `vm.page-cluster` (only when swap/ZRAM exists), block `read_ahead_kb`
  (sd/mmcblk/nvme/ufs, skipping loop/ram/zram/dm), and transparent hugepage
  policy set to `madvise`.
- `game_profile` is now real: balanced/performance/battery set different target
  values for schedutil rate limits, VM dirty ratios, swappiness, dirty expire,
  vfs cache pressure and read-ahead. The daemon applies the active profile when
  a game starts and returns to `balanced` when the game closes.
- New `tweaks` CLI command and an "Safe Tweaks" table on the Performance Engine
  page showing current value, target and status (Applied/Ready/Read-only/Unsupported).
- Fixed I/O scheduler restore: backups now store the active token instead of the
  bracketed list, so restoring a scheduler actually works.
- Restore no longer counts property backups as failed nodes.
- Updated version metadata to v1.0.5.

## v1.0.4 (104) - Live Animated Banner
- Replaced the static WebUI banner with an animated APNG (`webroot/assets/banner.png`).
- Added a soft diagonal light sweep with drifting sparkles, then a short hold on the
  clean artwork; the first frame also acts as a still fallback for viewers that do
  not support APNG.
- Optimized to 1095x504 / 256 colors (~2.0 MB), 12 FPS, 4.6s loop (2.7s sweep + 2s hold).
- Animation is display:none when another WebUI page is active, so it stops off-screen.
- Updated version metadata to v1.0.4.

## v1.0.3 (103) - WebUI Full Live Control Fix
- Fixed the root cause of WebUI stuck in read-only mode: the exec bridge now calls
  `ksu.exec(command, optionsJson, callbackName)` with a global callback-name string
  exactly like the official KernelSU WebUI API (a JS function callback is no longer passed).
- Added automatic support for native bridges (KernelSU/APatch/KsuWebUI), Promise-based
  wrappers (npm `kernelsu` style), and legacy function-callback bridges.
- Apply/Restore/Settings/Daemon/Logs controls now work again (not just read-only monitoring).
- Added `isNativeBridgeFunction()` detection so native `[native code]` methods are not
  mistaken for JS wrappers.
- Hardened JSON log escaping in `common/functions.sh` so multi-line logs no longer
  break WebUI JSON parsing.
- Increased exec/CLI timeouts for slow commands (`device`, `games`, `engine`).
- Kept safe/reversible design and Dark Purple Glass UI; read-only fallback remains only
  when no exec bridge exists at all.

## v1.0.2 (102) - Real-time WebUI Monitoring Fix
- Added lightweight `metrics` CLI command for fast real-time polling
- WebUI now polls live metrics (CPU/RAM/battery/uptime/daemon heartbeat) on interval
- Live badge now shows update time (LIVE HH:MM:SS)
- Improved CPU usage sampling to use /proc/stat delta (non-blocking) for smoother real-time updates
- Dashboard auto-refresh interval now follows configured monitor interval
- Kept fallback to daemon-exported status for read-only WebUI environments


## v1.0.1 (101) - WebUI Status Fix + Banner
- Fixed WebUI status not reading on some KernelSU/Magisk/APatch WebUI environments
- Improved exec bridge compatibility (ksu/$ksu/webui/mmrl/apatch, callback/promise variants)
- Added fallback status loading (snapshot/dashboard/status + webroot data snapshot)
- Added dashboard banner support (`webroot/assets/banner.png`)
- Service now writes initial webroot status snapshot for fallback reads
- Bumped module version to v1.0.1

## v1.0.0 (100) - Initial Release
- Initial release of CJ7_TWEAK by CJ7xGAMING
- Universal Android performance optimization module (Magisk / KernelSU / APatch)
- Dark Purple Glass WebUI dashboard (KSU WebUI compatible)
- Real-time device/CPU/GPU/game monitoring (no mock values)
- Lightweight daemon with PID/heartbeat/log tracking
- Safe, reversible tuning engine (detect-before-apply, backup/restore)
- Game detection support (MLBB, PUBG Mobile, CODM, Genshin Impact, others)
- No CPU/GPU max frequency changes, no thermal/battery safety bypass
