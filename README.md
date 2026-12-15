# CJ7_TWEAK

**CJ7_TWEAK** is a universal Android performance module for **Magisk**, **KernelSU / KernelSU Next**, and **APatch**. It combines a lightweight boot daemon, a conservative and reversible tuning engine, real device monitoring, and a local dark WebUI.

> Real device use only: features are detected before they are applied, original values are backed up first, and hardware metrics are never fabricated.

**Version:** 1.1.4 (115) · **Android:** 12–17 (SDK 31+) · **Architecture:** ARM64

---

## Table of contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Features](#features)
- [WebUI](#webui)
- [Command line](#command-line)
- [Configuration](#configuration)
- [Files and paths](#files-and-paths)
- [Safety model](#safety-model)
- [Restore and uninstall](#restore-and-uninstall)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Project structure](#project-structure)
- [Changelog](#changelog)
- [Credits](#credits)

---

## Overview

CJ7_TWEAK is built around three rules:

1. **Detect first.** A tweak is applied only when the kernel or driver exposes the required node and it is writable.
2. **Stay reversible.** Original values are backed up before the first write, and **Restore original** puts them back.
3. **Report honestly.** Unsupported sensors and counters show `Unknown` or `Unavailable` instead of mock values.

The module works without Zygisk. The optional Zygisk engine only adds in-process tuning for detected games.

---

## Requirements

| Item | Requirement |
|------|-------------|
| Root manager | Magisk, KernelSU / KernelSU Next, or APatch |
| Android | 12–17 (SDK 31+) |
| Architecture | ARM64 (`arm64-v8a`) |
| ROM | AOSP, HyperOS, crDroid, LineageOS, and similar |
| Zygisk engine | Optional: Zygisk (Magisk) or ZygiskNext (KernelSU / APatch) |

The kernel does not need a specific version. CJ7_TWEAK detects supported features at runtime and skips anything it cannot verify.

---

## Installation

### Magisk

1. Download the `CJ7_TWEAK-v1.1.4.zip` package.
2. Open **Magisk** → **Modules** → **Install from storage**.
3. Select the ZIP and flash it.
4. Reboot the device.

### KernelSU / KernelSU Next

1. Open **KernelSU** → **Modules**.
2. Install the `CJ7_TWEAK-v1.1.4.zip` package.
3. Reboot the device.
4. Open the module's **WebUI** from KernelSU.

### APatch

1. Open **APatch** → **Modules**.
2. Install the `CJ7_TWEAK-v1.1.4.zip` package.
3. Reboot the device.
4. Open the WebUI from the module page, or use the [command line](#command-line).

> The installer never aborts when Zygisk is disabled or when the `magisk` binary is unavailable. The shell daemon and WebUI work independently of the Zygisk engine.

---

## Quick start

1. Open the module's WebUI and wait for the first status load.
2. Check **Dashboard** → **Live system monitor** to confirm CPU, RAM, and battery readings.
3. Use **Apply safe tweaks** to apply supported optimizations, or **Restore original** to revert them.
4. Open **Settings** to choose a profile, enable gaming detection, toggle Smooth UI, or change the monitor interval.
5. Open **Logs** if a control reports an error.

By default, the daemon starts at boot and performs an initial safe apply when **Enable optimization** is on. You can disable autostart or the master switch in **Settings**.

---

## Features

### Real-time monitoring

| Area | Data shown |
|------|------------|
| **Device** | Manufacturer, brand, model, codename, SoC, Android version, SDK, build, security patch, kernel, RAM, storage, resolution, refresh rate, battery percent and temperature |
| **CPU** | Architecture, model, cores, clusters and policies, current/min/max frequency, available governors, usage, online cores, scheduler features |
| **GPU** | Vendor, renderer/model, driver, OpenGL ES and Vulkan info, thermal info, frequency and utilization when exposed |
| **Games** | Installed game scan, foreground app, running status, session duration, CPU/RAM snapshot, custom game list |
| **FPS** | Shown as **Unavailable** unless a reliable source exists; the module does not fake an FPS counter |

Unsupported fields are reported as `Unknown` or `Unavailable`. They are never filled with placeholder numbers.

### Safe performance engine

The engine applies a change only when the feature is supported and writable:

- Detects CPU cpufreq policies and governors.
- Tunes `schedutil` rate limits only while `schedutil` is the active governor.
- Applies conservative VM tuning when writable: `dirty_ratio`, `dirty_background_ratio`, `dirty_expire_centisecs`, `swappiness`, and `vfs_cache_pressure`.
- Tunes `vm.page-cluster` only when a swap device or ZRAM is present.
- Sets block `read_ahead_kb` on real storage devices and skips loop, RAM, ZRAM, and device-mapper nodes.
- Selects transparent hugepage policy `madvise` when the kernel exposes it.
- Detects block I/O schedulers and selects `mq-deadline`, `deadline`, or `kyber` only when available.
- Shortens `window_animation_scale`, `transition_animation_scale`, and `animator_duration_scale` to `0.5` through the Android settings provider. Values already at `0.5` or lower are left untouched.
- Detects EAS, UClamp, cpuset, stune, ZRAM, and KGSL capabilities for reporting.
- Backs up original values before modifying any node or setting.

### Gaming system

- Detects the foreground game and applies a gaming layer on top of the selected profile.
- Gaming overrides include lower `swappiness`, tighter dirty ratios, lower `vfs_cache_pressure`, a faster `schedutil` ramp, and larger read-ahead.
- Adds low-latency network tuning while gaming: `net.core.netdev_max_backlog`, `net.core.somaxconn`, and `net.ipv4.tcp_fastopen`.
- Gaming-only changes are backed up as `game_*` and reverted when the game closes.
- Returns to the `balanced` profile after the session.
- Uses a custom game list at `/data/adb/cj7_tweak/games.list`, editable from the WebUI or CLI.
- Toggle with `gaming_system=1|0`.
- A dedicated wrapper at `system/game/game_tweak.sh` exposes `apply`, `restore`, and `status` for this layer without duplicating tweak logic; `apply` respects the `enabled` and `gaming_system` switches.

### Profiles

`game_profile` changes the target values, not just a label:

| Profile | Behavior |
|---------|----------|
| `balanced` | Default safe values |
| `performance` | Tighter dirty ratios, lower VFS cache pressure, earlier writeback, larger read-ahead, lower `schedutil` rates |
| `battery` | Looser dirty ratios, higher swappiness, smaller read-ahead, smoother `schedutil` rates |

The daemon applies the selected profile when a game starts and returns to `balanced` when the session ends. When **Gaming System** is enabled, the gaming layer temporarily overrides a few values and adds the gaming-only network tweaks.

### CPU and GPU governors

- **CPU governor** lists the union of every cpufreq policy's `scaling_available_governors` and applies the chosen governor only to clusters that report it.
- **GPU governor** detects KGSL or Mali devfreq controllers and shows the current and available governors.
- Controls disable themselves when the kernel or driver exposes nothing.
- Both are validated against the kernel's available list, backed up before the first write, and restored by **Restore original** or `cj7_tweak restore`.
- The active choice is stored as `cpu_governor` / `gpu_governor`, so the daemon can re-apply it during its idempotent apply pass.

### Smooth UI

- Manages the three Android animation scales: `window_animation_scale`, `transition_animation_scale`, and `animator_duration_scale`.
- Lowers a stock or higher scale to `0.5`; a scale already at `0.5` or lower is left unchanged, including `0` (animations off).
- Originals are backed up and **Restore original** removes a setting again if it did not exist before.
- Toggle with `smooth_ui=1|0` in **Settings**. Disabling it stops future management; use **Restore original** to revert values already applied.
- The Engine page lists each scale with its current value, target, and status.

### Zygisk Native Gaming Engine (optional)

The module ships a prebuilt Zygisk engine from GAMING-TWEAK v1.0.13 at `zygisk/arm64-v8a.so`. It applies real in-process tweaks only to detected game processes: launch priority, LMK hint, worker deprioritization, affinity, I/O priority, timer slack, socket tuning, and allocator tuning.

- Requires Zygisk (Magisk) or ZygiskNext (KernelSU / APatch).
- With Zygisk off, the engine never loads; the shell daemon and WebUI are unaffected.
- Engine settings live in `config/` (`config.json`, `profiles.json`, game lists) and are preserved across upgrades in `/data/adb/cj7_tweak/zygisk/`.
- `combo_mode` is off by default to avoid duplicating the daemon's global VM, I/O, and network tweaks.
- The engine keeps its upstream log tag: filter with `adb logcat -s GamingTweak`.

### Daemon

- Starts automatically on boot when enabled.
- Lightweight polling loop with a configurable 2–15 second interval.
- PID tracking and heartbeat.
- Status JSON for the WebUI.
- Controlled start, stop, and restart.
- Log files with size trimming.
- Idempotent game-detection apply trigger.

---

## WebUI

The WebUI is designed for **KernelSU WebUI** and works in compatible environments that expose `ksu.exec`.

| Bridge state | Behavior |
|--------------|----------|
| `ksu.exec` available | Full live control: apply, restore, settings, daemon, logs |
| Bridge unavailable | Read-only fallback; shows daemon-exported status when present |

Pages: **Dashboard · Device · CPU · GPU · Games · Engine · Daemon · Settings · Logs · About**

The WebUI calls the official KernelSU bridge signature `ksu.exec(command, optionsJson, callbackName)` with a global callback name. If controls still show read-only:

1. Confirm the module is installed and enabled, then reboot once.
2. Open the WebUI from the module page, not a browser.
3. On MMRL, enable the advanced KernelSU API for this module.
4. Check the message on the **Settings** page for the detected exec bridge.

The WebUI ships all assets locally. The only external link is the official channel: **https://www.youtube.com/@CJ7xGAM1NG**

---

## Command line

After reboot, run the CLI from the module path. The examples below define a short variable first:

```sh
CJ7=/data/adb/modules/cj7_tweak/system/bin/cj7_tweak
GAME=/data/adb/modules/cj7_tweak/system/game/game_tweak.sh
```

| Action | Command |
|--------|---------|
| Status summary | `$CJ7 status` |
| Dashboard data | `$CJ7 dashboard` |
| Device information | `$CJ7 device` |
| CPU information | `$CJ7 cpu` |
| GPU information | `$CJ7 gpu` |
| Game information | `$CJ7 games` |
| Add a custom game | `$CJ7 game_add com.example.game "My Game"` |
| Remove a custom game | `$CJ7 game_remove com.example.game` |
| Engine status | `$CJ7 engine` |
| Tweak status | `$CJ7 tweaks` |
| Available governors | `$CJ7 governors` |
| Set CPU governor | `$CJ7 set_cpu_governor performance` |
| Reset CPU governor | `$CJ7 set_cpu_governor reset` |
| Set GPU governor | `$CJ7 set_gpu_governor simple_ondemand` |
| Reset GPU governor | `$CJ7 set_gpu_governor reset` |
| Apply safe tweaks | `$CJ7 apply` |
| Apply gaming tweaks | `$CJ7 apply gaming` |
| Gaming System apply | `sh $GAME apply gaming` |
| Gaming System restore | `sh $GAME restore gaming` |
| Gaming System status | `sh $GAME status gaming` |
| Restore original values | `$CJ7 restore` |
| Restart daemon | `$CJ7 daemon_restart` |
| Read recent logs | `$CJ7 logs main 200` |

---

## Configuration

The config file is created automatically at:

```text
/data/adb/cj7_tweak/config.prop
```

| Key | Values | Purpose |
|-----|--------|---------|
| `enabled` | `1` / `0` | Master optimization switch |
| `daemon_autostart` | `1` / `0` | Start the daemon on boot |
| `gaming_detection` | `1` / `0` | Detect foreground games |
| `gaming_system` | `1` / `0` | Gaming overrides and low-latency network layer |
| `smooth_ui` | `1` / `0` | Manage Android animation scales for snappier UI transitions |
| `monitor_interval` | `2`–`15` | Daemon and WebUI refresh interval in seconds |
| `safe_mode` | `1` / `0` | Keep only conservative, reversible tweaks |
| `game_profile` | `balanced` / `performance` / `battery` | Target values for the engine |
| `cpu_governor` | governor name | Managed CPU governor; empty means unmanaged |
| `gpu_governor` | governor name | Managed GPU governor; empty means unmanaged |

Use **Restore original** in the WebUI or `cj7_tweak restore` to revert managed values.

---

## Files and paths

| Path | Contents |
|------|----------|
| `/data/adb/modules/cj7_tweak/` | Installed module directory |
| `/data/adb/cj7_tweak/config.prop` | Module configuration |
| `/data/adb/cj7_tweak/logs/` | `cj7.log`, `daemon.log`, `install.log` |
| `/data/adb/cj7_tweak/runtime/` | Runtime state used by the daemon and WebUI |
| `/data/adb/cj7_tweak/backup/` | Original values used by restore |
| `/data/adb/cj7_tweak/games.list` | Custom game list |
| `/data/adb/cj7_tweak/zygisk/` | Preserved Zygisk engine configuration |

---

## Safety model

CJ7_TWEAK is intentionally conservative:

- No CPU or GPU maximum frequency changes.
- No thermal protection disabling.
- No battery or hardware safety limit bypass.
- No forced writes to unsupported nodes.
- No background loop beyond the configured daemon interval.
- Every managed value is backed up before its first write.

If the device, kernel, or driver does not expose a feature, the module reports it as unavailable instead of forcing it.

---

## Restore and uninstall

Uninstalling the module runs `uninstall.sh`, which:

1. Stops the daemon.
2. Restores backed-up original values when available.
3. Removes CJ7_TWEAK runtime, backup, and state data.

To restore values manually before uninstalling:

```sh
sh /data/adb/modules/cj7_tweak/system/bin/cj7_tweak restore
```

---

## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| Controls are read-only | Open the WebUI from the module page, confirm the module is enabled, reboot once, and check the bridge message on **Settings** |
| Zygisk engine does not load | Confirm Zygisk or ZygiskNext is enabled; with Zygisk off the engine is expected to stay inactive |
| No game is detected | Confirm **Gaming detection** is enabled, open the game in the foreground, then refresh |
| GPU frequency or utilization is missing | The kernel or driver does not expose it; the module does not invent values |
| Values show `Unknown` | The ROM or kernel does not provide that property or node |
| Daemon stopped unexpectedly | Open **Logs** → **Daemon log** and check the last error on **Daemon** |

For engine-specific logs, use the upstream tag `GamingTweak` in logcat.

---

## Development

Host-side shell syntax checks:

```sh
sh -n customize.sh service.sh post-fs-data.sh uninstall.sh action.sh
sh -n common/functions.sh common/detection.sh common/logger.sh common/restore.sh common/tweaks.sh
sh -n daemon/cj7_daemon.sh system/bin/cj7_tweak
```

Static compatibility, packaging, and metadata tests live in `tests/` and are not shipped in the release ZIP.

---

## Project structure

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
│   ├── bin/
│   │   └── cj7_tweak
│   └── game/
│       └── game_tweak.sh
├── webroot/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── assets/
│       ├── banner.png
│       └── youtube.svg
├── zygisk/
│   └── arm64-v8a.so
└── README.md
```

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history and upgrade notes.

---

## Credits

- **Project:** CJ7_TWEAK
- **Developer:** CJ7xGAMING
- **YouTube:** https://www.youtube.com/@CJ7xGAM1NG
- **WebUI theme:** Glass panels over an accent gradient
- **Zygisk engine:** GAMING-TWEAK v1.0.13
