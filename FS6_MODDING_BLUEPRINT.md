# Panasonic Lumix DMC-FS6 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FS6__110.bin` (v1.10, 6489600 bytes)
- **MD5**: `1820bb1a92c4fa3c58e3939d39fa1b93` (verified)
- **SHA-256**: `59c81411ea770a2a87b9eab3b520a98b7b586b4e6e09ff7d1a32948f97dccaa4`
- **SDRAM VMA**: `0x55be0000`
- **Ghidra 12.2 C**: **5,763 functions** (99.97% clean, 246,909 lines, 5.97 MB)

## Partitions (11)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `storage` | `0x2c4600` | `0x0` (0 KB) | `0x00320000` |
| `03` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00320000` |
| `04` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00324000` |
| `05` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00328000` |
| `06` | `eep_fix` | `0x2cb600` | `0x5000` (20 KB) | `0x0032b000` |
| `07` | `history` | `0x2d0600` | `0x10000` (64 KB) | `0x00330000` |
| `08` | `osdover` | `0x2e0600` | `0x180000` (1536 KB) | `0x00340000` |
| `09` | `osddata` | `0x460600` | `0x180000` (1536 KB) | `0x004c0000` |
| `10` | `frame_pack` | `0x5e0600` | `0x50000` (320 KB) | `0x00bd0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FS6 v1.10 ===
Partitions: 11
Program VMA (detected): 0x55be0000
Free Code Cave (0xFF) : 0x233408..0x2bffff (563.0 KB)
  DMC-          -> 0xff10:"DMC-FS6"
  .upd          -> 0x1e3303:"A:\\FS6e.upd", 0x1e330e:"A:\\FS6.upd"
  .AHX          -> 0x1ef020:"U\\FS6.AHX", 0x1ef02a:"\\FS6E.AHX"
  FIRMWARE.BIN  -> 0x2071f9:"B:\\FIRMWARE.BIN", 0x207209:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x2071db:"B:\\ROMDATA.BIN", 0x2071ea:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x206fcf:"B:\\SETUP.ADJ", 0x206fdd:"A:\\SETUP.ADJ", 0x2071bf:"UB:\\SETUP.ADJ"
  .RW2          -> 0x2072b8:".RW2", 0x2085f7:".RW2"
  .RAW          -> 0x2072b2:".RAW", 0x2085fd:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x9597c
```
