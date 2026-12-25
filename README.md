# DDR4 RAM Unlock (2667 → 3200 MT/s) on ASUS Vivobook X515EA via UEFI NVRAM (`RU.efi`)

Step-by-step technical guide to enable **3200 MT/s** on an **ASUS Vivobook X515EA (Intel 11th Gen)** with a mixed memory configuration (4 GB soldered + 8 GB SO-DIMM) by directly modifying the `SaSetup` and `CpuSetup` UEFI NVRAM variables using **UEFI Shell** and **RU.efi**.

> ⚠️ **Warning & Recovery:** Modifying BIOS NVRAM variables carries a risk of a *no-POST* (black screen). If the laptop does not display video after **90 seconds** on reboot: hold the power button for 10 seconds to shut it down, leave **only the AC charger plugged in** (unplug all USB devices), and hold the power button for **40 continuous seconds** to trigger an ASUS EC/CMOS reset back to factory defaults.

---

## 🎯 Why Was This Happening & Why Do This Mod?

### Why was a 3200 MT/s RAM stick running at 2667 MT/s?
The bottleneck was not a lack of XMP support, but a **poorly programmed factory JEDEC table** on the 8 GB Kllisre module:
* The module **does not include an XMP profile** (`SPD Ext.` is empty).
* Although *Max Bandwidth* advertises **DDR4-3200 (`1600 MHz`)**, its JEDEC timing table stops at **`JEDEC #11` (`1466 MHz` / `CL20` at `1.20 V`)** and omits the standard **`1600 MHz` / `CL22`** bin.
* Without a shared `JEDEC 3200 CL22` profile between the soldered 4 GB memory and the Kllisre stick, Intel's memory controller drops both channels to the next common standard: **2667 MT/s (`1344 MHz`, `20-20-20-45`, Gear 2)**.

Because ASUS hides advanced memory settings in the BIOS—and enabling XMP would do nothing since no XMP profile exists in the SPD—the solution is to force a **Custom Profile** (`3200 MT/s`, `22-22-22-52` at `1.20 V`) directly in NVRAM.

### Benefits of this modification
* **Full hardware utilization:** Recovers **~533 MT/s** of memory bandwidth lost to the incomplete SPD table while keeping stock voltage (`1.20 V`).
* **Better integrated graphics performance (Intel Iris Xe):** Integrated GPUs rely directly on system RAM bandwidth; jumping from 2667 to 3200 MT/s improves responsiveness in graphics workloads, editing, and light gaming.
* **Improved overall snappiness:** Reduces latency in multitasking and memory-bound applications.

---

## 💻 Reference Hardware

* **Laptop:** ASUS Vivobook X515EA (Intel Core 11th Gen / Intel Iris Xe Graphics)
* **RAM:** 12 GB DDR4 (4 GB soldered + 8 GB Kllisre DDR4-3200 SO-DIMM)
* **Voltage:** `1.20 V` (stock)

---

## 📋 Phase 1: Windows Preparation

### 1. Decrypt BitLocker (System Drive)
Before disabling Secure Boot, make sure `C:` is fully decrypted to avoid BitLocker recovery screens:

```cmd
manage-bde -status C:
```
*Verification:* `Conversion Status: Fully Decrypted`, `Percentage Encrypted: 0.0%`, and `Protection Status: Protection Off`. *(If you have secondary encrypted drives, pause decryption with `manage-bde -pause D:` and disconnect external drives).*

### 2. Create a Bootable USB Drive (MBR + FAT32)
On ASUS AMI firmware, UEFI USB booting is most reliable using an **MBR** partition table formatted as **FAT32**.

1. Open **Command Prompt (Administrator)** and format the USB drive with `diskpart` *(replace `X` with your USB disk number)*:
   ```cmd
   diskpart
   list disk
   select disk X
   clean
   convert mbr
   create partition primary
   format fs=fat32 quick label="UEFI"
   assign letter=E
   exit
   ```
2. Download **`shellx64.efi`** from [pbatard/UEFI-Shell](https://github.com/pbatard/UEFI-Shell/releases) and **`RU.efi`** (X64 version).
3. Copy the files to the USB drive using this exact folder structure:
   ```text
   E:\
   ├── RU.efi
   └── EFI\
       └── BOOT\
           └── BOOTX64.EFI   <-- (renamed shellx64.efi)
   ```

### 3. BIOS Configuration
1. Reboot and enter BIOS using **`F2`** → **`F7`** (*Advanced Mode*).
2. Disable **Secure Boot** (`Security` → `Secure Boot`) and **Fast Boot** (`Boot`).
3. Save and exit with **`F10`**.

---

## 🔧 Phase 2: Modifying UEFI Variables in `RU.efi`

1. With the USB drive plugged in, reboot while pressing **`Esc`** repeatedly and select your **`UEFI:`** USB device.
2. In the **UEFI Shell** console, switch to the USB drive and launch `RU.efi`:
   ```text
   fs0:
   RU.efi
   ```
3. Press **`Alt + C`** → **`UEFI Variable`** to browse variables.
   * *Controls:* Use **`Ctrl + PgDn`** / **`Ctrl + PgUp`** to switch pages within a variable, **`Enter`** to edit/confirm a byte, and **`Ctrl + W`** to write changes to NVRAM.

### 1. `SaSetup` Variable (`Size: 0x0443`)

Enables the custom profile, disables *MRC Fast Boot* to force cold memory retraining, sets the memory ratio to 24 (`3200 MT/s`), and sets subtimings to `00` (Auto) while leaving voltage untouched at `1.20 V` (`B0 04` at `0x0003`–`0x0004`).

| Offset | Page / Row / Col | Parameter | Stock | New (Hex) | Function |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **`0x013B`** | Page `0001` · `0130:0B` | `Memory profile` | `00` | **`01`** | Enables `Custom profile` |
| **`0x013D`** | Page `0001` · `0130:0D` | `Fast Boot` (MRC) | `01` | **`00`** | Disables MRC Fast Boot (forces retraining) |
| **`0x000E`** | Page `0000` · `0000:0E` | `Memory Ratio` | `14` | **`18`** | Ratio 24 (`3200 MT/s`) |
| **`0x0010`** | Page `0000` · `0010:00` | `tCL` | `14` | **`16`** | CAS Latency = `22` |
| **`0x0011`–`0x0012`** | Page `0000` · `0010:01–02` | `tCWL`, `tFAW` | `14 2A` | **`00 00`** | Auto |
| **`0x0014`** | Page `0000` · `0010:04` | `tRAS` (low byte) | `2D` | **`34`** | tRAS = `52` *(keep `0x0015` at `00`)* |
| **`0x0016`** | Page `0000` · `0010:06` | `tRCD / tRP` | `14` | **`16`** | tRCD / tRP = `22` |
| **`0x0017`–`0x001A`** | Page `0000` · `0010:07–0A` | `tREFI`, `tRFC` | `A9 2A EA 01` | **`00 00 00 00`** | Auto |
| **`0x001C`–`0x001D`** | Page `0000` · `0010:0C–0D` | `tRTP`, `tWR` | `0C 18` | **`00 00`** | Auto |
| **`0x001F`** | Page `0000` · `0010:0F` | `NMode` | `01` | **`00`** | Auto *(set to `02` to force `2T` if extra stability margin is needed)* |

* **Visual Verification (Page `0000`):**
  * Row `0000`: `00 00 00 B0 04 00 00 00 00 00 00 00 00 00 18 00`
  * Row `0010`: `16 00 00 00 34 00 16 00 00 00 00 00 00 00 00 00`
* Press **`Ctrl + W`** to save and confirm the **`Updated OK: SaSetup`** prompt.

### 2. `CpuSetup` Variable (`Size: 0x024A`)

Unlocks the master flags required for the firmware to apply the custom memory profile configured in `SaSetup`.

| Offset | Page / Row / Col | Parameter | Stock | New (Hex) | Function |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **`0x00DF`** | Page `0000` · `00D0:0F` | `Overclocking Lock` | `01` | **`00`** | Disables OC Lock (MSR `0x194` bit 20) |
| **`0x0135`** | Page `0001` · `0130:05` | `OverClocking Feature` | `00` | **`01`** | Enables CPU/Memory Performance Menu |

* Press **`Ctrl + W`** to save and confirm **`Updated OK: CpuSetup`**.
* Press **`Ctrl + Alt + Del`** to reboot and **unplug the USB drive** as soon as the screen turns off. The first boot will take 30–60 seconds while the board completes cold memory training.

---

## 📊 Verified Results

| Metric | Before (Stock JEDEC) | After (NVRAM Mod) |
| :--- | :---: | :---: |
| **Effective Speed** | `2667 MT/s` | **`3200 MT/s`** |
| **DRAM Frequency (CPU-Z)** | `1344.1 MHz` | **`1612.7 MHz`** |
| **Primary Timings** | `20-20-20-45` | **`22-22-22-52`** |
| **tRFC** | `490 clocks` | **`560 clocks`** (Auto) |
| **Command Rate** | `1T` | **`1T`** |

---

## ✅ Final Notes & Persistence

1. **Stability Testing:** Validate memory stability with **OCCT (Memory test)** for 15–30 minutes or Windows Memory Diagnostic (`mdsched.exe`).
2. **Re-enable Security:** Re-enable **Secure Boot** and **Fast Boot** in BIOS (**do not** use *Load Optimized Defaults*, as it will revert NVRAM changes).
3. **NVRAM Persistence:** This model does not have a dedicated CMOS coin-cell battery (CR2032); it relies on the main internal battery to retain BIOS settings. If the laptop is used without an internal battery, disconnecting AC power will reset the BIOS to factory defaults. With a working battery installed, the 3200 MT/s configuration persists permanently.
