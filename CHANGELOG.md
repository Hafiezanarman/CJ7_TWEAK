# CJ7_TWEAK Changelog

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

