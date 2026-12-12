# Carbon Universal Recovery V2 - Windows x64 v2.0.4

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
- NTFS Smart Scan searches the first 8 GiB of the selected partition as well as the current MFT, restoring historical-record discovery skipped by v2.0.1. Owner observed 110,187 files on the original disk; file-size totals do not prove every file can be recovered.
- Batch table updates remove repeated column resizing. The unchanged 110,187-file catalog benchmark went from about 5 seconds to 0.22-0.23 seconds per page. Saved scan results reopen without reading the source disk again.
- GUI and MCP share size-accounting-v1: total logical bytes = user + system + installer temporary bytes. Classification uses documented root-folder rules; all files remain selectable. These are metadata estimates and may include historical records, sparse or shared extents. Desktop binary units are KiB/MiB/GiB/TiB.
- Existing free quota, licensing, compiled native policy and same-disk/source read-only protections remain unchanged.

Unsigned Windows binary: only proceed with SmartScreen if you trust the publisher and the SHA256 matches.
Website: https://incott.dev/carbon/

## Download v2.0.4

[Download Windows x64 ZIP](https://github.com/joe-incotection/carbon-recovery/releases/download/v2.0.4/Carbon-Universal-Windows-x64-v2.0.4.zip)

SHA256: `9a2a561f77e9262cc3cf4de452d4b5f53c371881723aa6e5308270c0a9d2a653`

This repository distributes built Windows executables and documentation. Maintained product source is not included.
