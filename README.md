# Carbon Universal Recovery Suite v2.0

**Production by Factory-A | Protected by Micro-PAL™ Native C-ABI Security**

Raw bit-level data recovery across **NTFS, macOS APFS, exFAT, FAT32, and Deep Raw Signature Carving** — built with **100% Read-Only** source isolation, multi-TB GPT/MBR streaming, 4 MiB LCN-ordered Smart Resume recovery, Adaptive Bad-Sector step-down (`2 MB -> 512 B`), and an embedded **Local AI MCP Server** guarded by a refuse-by-default native C-ABI policy gate (`pal_gate.dll`).

Website: `https://carbon.incott.dev` · `https://incott.dev/carbon/`

---

## Quick Start (Desktop GUI — `carbon-recovery.exe`)

1. Unzip all files into a clean folder such as `C:\CarbonUniversal\`.
2. Double-click **`carbon-recovery.exe`** and approve Windows Administrator access (required for 100% read-only raw `\\.\PhysicalDriveN` access).
   - *First launch tip:* If Windows SmartScreen appears on an unsigned independent build, verify the SHA-256 below, click **More info** -> **Run anyway**.
3. Select your disk or `.img`/`.dd` image and click **Smart Scan** (or **Deep Scan + Carving**).
4. Preview files safely — **first 1.0 GB cumulative recovery is Free**.
5. Pick a destination folder on a **different physical drive** and click **Recover Selected**.
6. Unlock unlimited recovery & AI MCP via Stripe Checkout (`USD` / `THB PromptPay QR`) inside the License window (`CRB2-...`).

---

## Connecting AI Agents via Micro-PAL™ Guarded MCP (`carbon-mcp.exe`)

1. Inside `carbon-recovery.exe`, select your source disk and destination folder, then click **`Copy MCP Config`** to generate a scoped policy snippet for **Antigravity, Claude Desktop/Code, Codex, or Cursor**.
2. Or customize `native_policy\pal_schema.json` and recompile `native_policy\pal_gate.dll`:
   ```bat
   carbon-mcp.exe --pal-compile native_policy\pal_schema.json --pal-out native_policy\pal_gate.c --pal-build-dll
   ```

---

## คู่มือเริ่มต้นใช้งานด่วน (ภาษาไทย)

1. แตกไฟล์ทั้งหมดไว้ในโฟลเดอร์ เช่น `C:\CarbonUniversal\`
2. ดับเบิลคลิก **`carbon-recovery.exe`** และกดอนุญาต Administrator (เพื่อเปิดอ่าน Raw Disk แบบ **Read-Only 100%**)
   - *หมายเหตุ Windows SmartScreen:* หากขึ้นเตือนให้เช็กค่า SHA-256 แล้วกด **More info (ข้อมูลเพิ่มเติม) -> Run anyway (เรียกใช้ต่อไป)**
3. เลือกไดรฟ์ต้นทางแล้วกด **Smart Scan** — สามารถกด Preview รูป/เอกสาร และกู้ไฟล์ฟรีได้ถึง **1.0 GB แรก**
4. เลือกโฟลเดอร์ปลายทางบน **ฮาร์ดดิสก์คนละลูกกับต้นทาง** แล้วกด **กู้ไฟล์ที่เลือก**
5. ปลดล็อกใช้งานไม่จำกัดและเปิดใช้ AI MCP ผ่านหน้า Stripe Checkout (`บัตร / Apple Pay / พร้อมเพย์ QR`) หรือดูรายละเอียดที่ `https://carbon.incott.dev`

---

*Built by Incotection (`https://incott.dev`) · Security Arena (`https://arena.incott.dev`)*

---

### Latest Windows x64 Release (`v2.0.0`)
- File: `Carbon-Universal-Windows-x64-v2.0.0.zip`
- SHA-256: `341f61a3a3f87b6aab526a8de4313e58bec8b6d592a0a952a30bb980cdd1e3d9`
