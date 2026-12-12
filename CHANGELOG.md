# CJ7_TWEAK Changelog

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
