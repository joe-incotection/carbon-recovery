# Carbon Universal Recovery V2 — Windows x64 & macOS Apple Silicon (M1–M4) v2.0.5

Extract the whole ZIP to C:\CarbonUniversal (or change the example command to your actual folder).
Open carbon-recovery.exe for the native desktop GUI. Windows requests Administrator access for raw disk reads.
Always recover to a separate physical drive. Never save recovered files onto the failing source.
For an AI client supporting local MCP stdio, copy mcp_config.example.json into its MCP settings.
No Python installation is required for either EXE.

## Recovery and prices
The first cumulative 1.0 GiB (1,073,741,824 bytes) of actual recovery is free through GUI or MCP, not just preview.
Emergency Recovery: USD19.88 / THB688, 30 days, 1 PC, unlimited GUI recovery.
Technician and AI-MCP: USD69.88 / THB2388, 1 year, 3 PCs, unlimited GUI and MCP recovery.
Studio Lifetime: USD129.88 / THB4490, no expiry, 3 PCs, GUI and MCP recovery.
These plans are one-time payments for the stated term, not automatic recurring subscriptions.
Activate purchased keys through License & Checkout in the GUI. Latest checkout prices: https://incott.dev/carbon/
Existing customers keep their already issued license terms. This update does not change recovery quotas or licensing enforcement.

## Native policy scope
The default local MCP mode retains the existing structural safety checks and uses advisory policy mode.
The bundled native_policy/pal_gate.dll and pal_schema.example.json are a developer example with fixed paths, not a universal drive allowlist.
For enforced scope, use a policy reviewed for your actual source and destination, then pass --pal-dll with that compiled DLL.
Confirm get_security_posture reports enforcing=true before claiming scope enforcement.
Do not disable a configured policy to get around a refusal.

## This patch
- File browser presentation: blue filled folders with distinct open/closed states, neutral document icons, and high-contrast checkboxes in both themes, including checked/partial/disabled states. Theme changes preserve selections and folder expansion.
- The MCP executable, scanner, recovery engine, quotas and policy are unchanged from v2.0.4.
- NTFS Smart Scan searches the first 8 GiB of the selected partition as well as the current MFT, restoring historical-record discovery skipped by v2.0.1. Owner observed 110,187 files on the original disk; file-size totals do not prove every file can be recovered.
- Batch table updates remove repeated column resizing. The unchanged 110,187-file catalog benchmark went from about 5 seconds to 0.22-0.23 seconds per page. Saved scan results reopen without reading the source disk again.
- GUI and MCP share size-accounting-v1: total logical bytes = user + system + installer temporary bytes. Classification uses documented root-folder rules; all files remain selectable. These are metadata estimates and may include historical records, sparse or shared extents. Desktop binary units are KiB/MiB/GiB/TiB.
- Existing free quota, licensing, compiled native policy and same-disk/source read-only protections remain unchanged.

Unsigned Windows binary: only proceed with SmartScreen if you trust the publisher and the SHA256 matches.
Website: https://incott.dev/carbon/

## macOS Apple Silicon (M1–M4) — v2.0.5
- Download `Carbon-Universal-macOS-arm64-v2.0.5.zip` (SHA-256: `a975957f0ebc5f10008b5ead43f5c4e1499f5e6ee65d5b263b154abeeb48d9d9`) and `Carbon-Universal-macOS-arm64-v2.0.5.sha256` from the v2.0.5 release.
- Move extracted folder to `/Applications/CarbonUniversal` (containing `Carbon Recovery.app`, `carbon-mcp`, and `native_policy/libpal_gate.dylib`).
- First launch (ad-hoc signed): run `xattr -cr "Carbon Recovery.app" ./carbon-mcp` in Terminal inside the extracted folder.
- For raw disk access (`/dev/rdisk*`), enable **Full Disk Access** in `System Settings → Privacy & Security → Full Disk Access` (or run with `sudo`).
- Local MCP config points to `/Applications/CarbonUniversal/carbon-mcp` with `["--mcp-stdio"]`.
- Verified on real Apple Silicon macOS runner across FAT32, ExFAT, APFS `NXSB`, Micro-PAL ARM64 native dylib, bad-sector stepdown, Ed25519 v2 licensing, and extracted app smoke tests.
