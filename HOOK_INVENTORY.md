# Hook Inventory — Character Resistance Display

## Plugin metadata

| Field | Value |
|---|---|
| Plugin name | Character Resistance Display |
| Plugin ID | character-resistance-display |
| Release version | 1.1.14 |
| Inventory updated | 2026-12-08 |
| Source revision | Release runtime/config SHA-256 40506df240f656a96d4ac6e7698522913c67bc2e96de2cfd05e5a896354bfdab |
| D2R build(s) audited | D2R 3.4.95032 / loader-Core 1.4.1 read-only code capture; live feature retest pending |
| D2RLoader SDK / Plugin ABI | SDK 0.5.0, ABI 5 |
| Audit status | Complete |

## Scope and method

Inspected src/plugin.cpp, src/loose_ui_setup.cpp, src/i_hate_tomls_client.h, and the resource build. The audit checked plugin-owned inline detours, CALL/JMP redirects, byte/NOP patches, vtable or shared-slot replacements, MinHook targets, and Win32 input/message hooks. Ordinary D2RLoader lifecycle and widget callbacks and native helper calls are not hook sites.

## Hook sites

| Site ID | Type | Target | Address / identifier | Operation | Guard / validation | Source reference | Notes |
|---|---|---|---|---|---|---|---|

No direct hook sites found in the audit.

## Known collision overlaps

| Other plugin | Shared target | Relationship | Evidence / notes |
|---|---|---|---|

None identified in the current inventory; this is not a compatibility guarantee.

## Audit notes

No hook-site changes from v0.1.9. The plugin declares NativeHooks, validates and calls native helpers at RVAs 0x08B2D0, 0x09A480, 0x09A5D0, 0x13ABC0, 0x0846170, 0x0856220, and 0x08562A0, and resolves ReadWideUnitStat by D2RCore.dll export name. It does not install or replace a hook. The shared installation mutex and optional settings service do not intercept native code.

Release 1.1.11 source review: TOML installation completion and configuration mirroring add no native hook, patch, vtable, or OS input-hook targets. Hook-site changes since the previous release: none. Startup completion was checked in the testing environment; the existing native validation limits above still apply.

Release 1.1.11 review: no native hook, patch, vtable, or OS input/message hook targets changed. Existing validation limits remain applicable.

2026-12-06 optimization refresh: Skips redundant text and rectangle updates after comparing the current validated native widget values. The interception-site table and native byte-contract sources were compared with the baseline and are unchanged. SDK 0.5.0 / ABI 5 retained by user decision. Live testing is pending.

ABI 5 migration (2026-12-06): source-owned hook sites and expected-byte witnesses are retained from this plugin's own baseline. Rebuilt for D2RLoader 1.4.0-beta. Existing audit limitations remain; in-game verification is pending.

2026-12-07 loader 1.4.1 repair: Refresh interval reduced from 250 ms to one authoritative game frame (40 ms), retaining queue/lifecycle guards and cached UI writes. No direct hook sites changed. In-game feature/lifecycle checks remain pending. Historical audit notes above describe their stated baseline, not new runtime validation.


Release preparation 2026-12-08: verified against the authoritative repaired source. Native profiles, assembly adapters, interception addresses and expected byte contracts are unchanged. Only the normal-probability Release build is distributed.
