# CJ7_TWEAK

**CJ7_TWEAK** is a universal Android performance optimization Magisk/KernelSU/APatch module by **CJ7xGAMING**.  
It includes a lightweight boot daemon, a safe/reversible tuning engine, and a premium **Dark Purple Glass** WebUI (KernelSU WebUI compatible).

> Designed for real device use: the module detects capabilities before applying changes, backs up original values, and never fakes hardware metrics.

---

## Features

### Compatibility
- **Root managers:** Magisk, KernelSU / KernelSU Next, APatch
- **Android:** 12–17 (SDK 31+)
- **Architecture:** ARM64 (`arm64-v8a`)
- **ROMs:** AOSP, HyperOS, crDroid, LineageOS and similar
- **Kernel-aware:** dynamic feature detection (no assumed nodes)

### Zygisk Native Gaming Engine (optional)
- Ships the prebuilt Zygisk engine from GAMING-TWEAK v1.0.13
  (`zygisk/arm64-v8a.so`). It applies real in-process tweaks only to
  detected game processes: launch priority, LMK hint, worker
  deprioritization, affinity, I/O priority, timer slack, socket and
  allocator tuning.
- Requires Zygisk (Magisk) or ZygiskNext (KernelSU). With Zygisk off the
  engine simply never loads; the shell daemon and WebUI are unaffected.
- Engine settings live in `config/config.json` inside the module dir and are
  preserved across upgrades in `/data/adb/cj7_tweak/zygisk/`.
  `combo_mode` is off by default to avoid duplicating the daemon's global
  VM/IO/network tweaks.
- The engine keeps its upstream log tag: filter with
  `adb logcat -s GAMING TWEAK`.

### Dark Purple Glass WebUI
- AMOLED dark purple glassmorphism dashboard
- Responsive layout (portrait/landscape/mobile)
- Real-time monitoring cards and status badges
- Live animated banner (APNG light-sweep + sparkles, first-frame fallback for viewers without APNG support)
- Navigation sections:
  1. Dashboard
  2. Device Information
  3. CPU Information
  4. GPU Information
  5. Game Information
  6. Performance Engine
  7. Daemon Monitor
  8. Settings
  9. Logs
  10. About CJ7_TWEAK

### Real Monitoring (No Mock Data)
- **Device:** manufacturer, model, codename, Android, build, security patch, SoC, RAM, storage, resolution, refresh rate, battery temp/percent
- **CPU:** architecture, model, cores, clusters/policies, current/min/max freq, governors, usage, online cores, scheduler features
- **GPU:** vendor/renderer/model, driver, freq (when exposed), utilization (when exposed), Vulkan/GLES info, thermal info (when exposed)
- **Games:** installed game scan, foreground app detection, running status, session duration, CPU/RAM snapshot, custom game list
- **FPS:** shown as **Unavailable** unless a reliable source exists (no fake FPS counter)

### Gaming System
- Detects foreground games and applies a gaming layer on top of the selected profile
- Gaming overrides: lower `swappiness`, tighter dirty ratios, lower
  `vfs_cache_pressure`, faster `schedutil` ramp, larger read-ahead
- Extra low-latency network tweaks while gaming: `net.core.netdev_max_backlog`,
  `net.core.somaxconn`, `net.ipv4.tcp_fastopen`
- Gaming-only changes are backed up as `game_*` and reverted when the game closes
- Returns to the `balanced` profile after the session
- Custom game list at `/data/adb/cj7_tweak/games.list` (add/remove from WebUI or CLI)
- Toggle with `gaming_system=1|0`

### Daemon Engine
- Starts automatically on boot (configurable)
- Lightweight polling loop (configurable interval 2–15s)
- PID tracking and heartbeat
- Status JSON for WebUI
- Controlled restart/stop/start
- Log files with size trimming
- Safe game-detection based apply trigger (idempotent)

### Safe Performance Engine (Reversible)
The engine only applies tweaks when supported and writable:
- Detects CPU cpufreq policies and governors
- Tunes `schedutil` rate limits **only if schedutil is active** (safe, reversible)
- Applies conservative VM tuning when writable:
  `dirty_ratio`, `dirty_background_ratio`, `dirty_expire_centisecs`,
  `swappiness`, `vfs_cache_pressure`
- Tunes `vm.page-cluster` only when a swap device or ZRAM is present
- Sets block `read_ahead_kb` on real storage devices (skips loop/ram/zram/dm)
- Selects transparent hugepage policy `madvise` when the kernel exposes it
- Detects block I/O schedulers and selects safe scheduler only when available (mq-deadline/deadline/kyber)
- Detects EAS/UClamp/cpuset/stune/ZRAM/KGSL capabilities for reporting
- Backs up original values before modifying any node
- Restore function reverts backed-up values

### Profiles
`game_profile` changes the target values instead of just being a label:
- `balanced` — default, current safe values
- `performance` — tighter dirty ratios, lower vfs cache pressure, earlier
  writeback, larger read-ahead, lower schedutil rates
- `battery` — looser dirty ratios, higher swappiness, smaller read-ahead,
  smoother schedutil rates

The daemon applies the selected profile when a game starts and re-applies
`balanced` when the game session ends. When **Gaming System** is enabled, the
gaming layer overrides a few values (swappiness 40, tighter dirty ratios,
faster schedutil ramp, bigger read-ahead) and adds the gaming-only network
tweaks for the duration of the session.

**Safety guarantees (by design):**
- No CPU/GPU maximum frequency modification
- No thermal protection disabling
- No battery/hardware safety limit bypass
- No forced writes to unsupported nodes

### Governor Settings
CPU and GPU governors are user-selectable but still safe and reversible:
- **CPU governor** — lists the union of every cpufreq policy's
  `scaling_available_governors` and applies the chosen governor only to clusters
  that report it. Per-policy current/available values are shown on the CPU page.
- **GPU governor** — detects KGSL / Mali devfreq controllers, showing current and
  available governors. Controls disable themselves when the driver exposes none.
- Both are validated against the kernel's available list, backed up before the
  first write, and restored by **Restore Original** or `cj7_tweak restore`.
- The active choice is stored as `cpu_governor` / `gpu_governor` so the daemon
  re-applies it during its normal (idempotent) apply pass.

---

## Module Structure

```text
CJ7_TWEAK/
├── module.prop
├── customize.sh
├── service.sh
├── post-fs-data.sh
├── uninstall.sh
├── action.sh
├── common/
│   ├── functions.sh
│   ├── detection.sh
│   ├── logger.sh
│   ├── restore.sh
│   └── tweaks.sh
├── config/
│   ├── config.json
│   ├── profiles.json
│   ├── auto_games.txt
│   ├── manual_games.txt
│   ├── whitelist.txt
│   └── blacklist.txt
├── daemon/
│   └── cj7_daemon.sh
├── system/
│   └── bin/
│       └── cj7_tweak
├── webroot/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── assets/
│       └── youtube.svg
├── zygisk/
│   └── arm64-v8a.so
└── README.md
```

---

## Installation

### Magisk
1. Download the `CJ7_TWEAK-v1.0.8.zip` package.
2. Open **Magisk** > **Modules** > **Install from storage**.
3. Select the ZIP and flash it.
4. Reboot.

### KernelSU / KernelSU Next
1. Open **KernelSU** > **Modules**.
2. Install the `CJ7_TWEAK-v1.0.8.zip` package.
3. Reboot.
4. Open the module's **WebUI** from KernelSU to access the dashboard.

### APatch
1. Open **APatch** > **Modules** (or module install interface).
2. Install the `CJ7_TWEAK-v1.0.8.zip` package.
3. Reboot.
4. Use KernelSU-compatible WebUI view (if supported by your APatch build) or CLI.

---

## WebUI Notes

The WebUI is designed for **KernelSU WebUI** (exec bridge) and also works in compatible environments that expose `ksu.exec`.
- When exec bridge is available: full live control (apply/restore/settings/daemon/logs).
- When exec bridge is not available: the UI switches to read-only/fallback mode and shows daemon-exported status if present.

> **v1.0.3 fix:** the WebUI now calls the official KernelSU bridge signature
> `ksu.exec(command, optionsJson, callbackName)` with a global callback name.
> This fixes the previous behaviour where the UI stayed read-only even on a
> working KernelSU/APatch/MMRL WebUI.

If controls still show read-only:
1. Make sure the module is installed and enabled, then reboot once.
2. Open the WebUI from the module page (not a browser).
3. On MMRL, enable the advanced KernelSU API for this module.
4. Check the Settings page message for the detected exec bridge.

The WebUI includes a YouTube icon/link to the official channel:  
**https://www.youtube.com/@CJ7xGAM1NG**

---

## CLI Usage (on device)

```sh
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak status
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak dashboard
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak device
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak cpu
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak gpu
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak games
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak game_add com.example.game "My Game"
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak game_remove com.example.game
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak engine
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak tweaks
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak governors
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak set_cpu_governor performance
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak set_cpu_governor reset
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak set_gpu_governor simple_ondemand
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak set_gpu_governor reset
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak apply
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak apply gaming
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak restore
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak daemon_restart
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak logs main 200
```

---

## Configuration

Config file (auto-created):
`/data/adb/cj7_tweak/config.prop`

Keys:
- `enabled=1|0` (master optimization switch)
- `daemon_autostart=1|0`
- `gaming_detection=1|0`
- `gaming_system=1|0` (gaming overrides + low-latency layer)
- `monitor_interval=2..15`
- `safe_mode=1|0`
- `game_profile=balanced|performance|battery`
- `cpu_governor=<governor>` (empty = not managed; reset clears it)
- `gpu_governor=<governor>` (empty = not managed; reset clears it)

---

## Logs & Runtime Data

- Logs: `/data/adb/cj7_tweak/logs/`
  - `cj7.log`
  - `daemon.log`
  - `install.log`
- Runtime: `/data/adb/cj7_tweak/runtime/`
- Backups (for restore): `/data/adb/cj7_tweak/backup/`

---

## Uninstall / Restore

Uninstalling the module runs `uninstall.sh`, which:
- Stops the daemon
- Restores backed-up original values (when available)
- Cleans CJ7_TWEAK runtime/backup/state data

You can also manually restore before uninstall:
```sh
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak restore
```

---

## Development & Validation

Recommended checks on a Linux host:
```sh
sh -n customize.sh service.sh post-fs-data.sh uninstall.sh action.sh
sh -n common/functions.sh common/detection.sh common/logger.sh common/restore.sh common/tweaks.sh
sh -n daemon/cj7_daemon.sh system/bin/cj7_tweak
```

The module is intentionally conservative: unsupported features are reported as unknown/unavailable and are not force-applied.

---

## Credits

- **Project:** CJ7_TWEAK
- **Developer:** CJ7xGAMING
- **YouTube:** https://www.youtube.com/@CJ7xGAM1NG
- **UI Theme:** Dark Purple Glass
