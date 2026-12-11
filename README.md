# Carbon Universal Recovery V2 - Windows x64 v2.0.1

Extract the whole ZIP to C:\CarbonUniversal (or change the example command to your actual folder).
Open carbon-recovery.exe for the native desktop GUI. Windows requests Administrator access for raw disk reads.
Always recover to a separate physical drive. Never save recovered files onto the failing source.
For an AI client supporting local MCP stdio, copy mcp_config.example.json into its MCP settings.
No Python installation is required for either EXE.

## Recovery and prices
The first cumulative 1.0 GB of actual recovery is free through GUI or MCP, not just preview.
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
Rebuilt native GUI and MCP from maintained V2 source, version2.0.1, synchronized prices and corrected the MCP example paths.
Recovery algorithms, free1GB allowance, source read-only and same-disk protections remain unchanged.
Unsigned Windows binary: only proceed with SmartScreen if you trust the publisher and the SHA256 matches.
Website: https://incott.dev/carbon/

## Download v2.0.1

[Download Windows x64 ZIP](https://github.com/joe-incotection/carbon-recovery/releases/download/v2.0.1/Carbon-Universal-Windows-x64-v2.0.1.zip)

SHA256: `9c1b22f3b1dabc857800a49672d45591cfefca8cfca4cd238c5e69faff36a6ea`

This repository distributes built Windows executables and documentation. Maintained product source is not included.
