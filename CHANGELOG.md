# Changelog

## [1.6.0-beta.4] - 2026-11-29

### Added
- Experimental local Gizwits GAgent support for the tested Bestway Hydrojet Pro controller.
- UDP discovery on port 12414 and TCP status/control on port 12416.
- Protocol notes, hardware-validation checklist and automated packet tests.

### Changed
- Prefer the local LAN transport for account-based entries with a configured spa MAC when initial discovery and status retrieval succeed; retain Bestway cloud fallback during setup.
- Require a matching LAN command acknowledgement and status read-back before treating a local write as confirmed.
- Publish the exact status snapshot that confirms a local write to Home Assistant to avoid an immediate stale poll.
- Expose whole-degree local temperature steps in both Number and Climate entities.
- Migrate Climate temperature properties to Home Assistant's native API.

### Compatibility and known limitations
- Hardware compatibility has been observed on one Hydrojet Pro controller only (Wi-Fi firmware 04X3000B, MCU D3071011, TRD P3A30005).
- Other Hydrojet Pro revisions and other Bestway models are not confirmed.
- Physical control functions were tested successfully; the owner still needs to confirm that the visual switch flicker is gone in the Home Assistant UI.
- This is an experimental community prerelease, not an official Bestway or Home Assistant release.
