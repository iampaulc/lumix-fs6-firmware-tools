# Panasonic Lumix DMC-FS6 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (5,763 functions / 246,909 lines of C)** for the **Panasonic Lumix DMC-FS6** (v1.10, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `1820bb1a92c4fa3c58e3939d39fa1b93`.
  - SHA-256: `59c81411ea770a2a87b9eab3b520a98b7b586b4e6e09ff7d1a32948f97dccaa4`.
- **Full C Decompilation Included (`decompiled/fs6_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x55be0000`** (`mn10300:LE:32:default`).
  - **5,763 functions** decompiled (**99.97% clean**, **246,909 lines of C**, ~5.97 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fs6_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x55be0000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `FS6__110.bin` | Official v1.10 firmware image |
| `FS6_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fs6_program.elf auto
```
