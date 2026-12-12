# CJ7_TWEAK Changelog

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


