# Bootloader unlock + root — Lanix Ilium Pad RX10v8 (Unisoc UMS9230, eMMC)

Based on a real device (Nov 2026). **It wipes all data** and can leave the tablet
unbootable if something goes wrong. Read it fully before touching anything.

## Verified device

- Unisoc UMS9230 (T606), board `ums9230_6h10`, **eMMC** 128 GB, 4 GB RAM.
- Android 14, A/B slots, build `RX10v8_OPEN_SW_02`, patch 2024-06-05, verified boot green.
- Result: bootloader unlocked (`ro.boot.flash.locked=0`, verifiedboot `orange`) and
  Magisk 31.1 root.

## Warnings

- **Step 5 wipes data** (factory reset is mandatory for the unlock).
- There is no official PAC/firmware for the RX10v8: if it stops halfway, the safety
  net is BROM (always answers) + the boot-chain backup. Still not zero risk.
- Do not use USB 3 ports/hubs: BROM fails with `error -110` or "USB device not
  recognized". Use a **USB 2.0** (black) port and a data cable.

## Requirements

1. TomKing062's package (CVE-2022-38694): release `ums9230_universal_unlock_EMMC.zip`
   with `spd_dump`, `fdl1-dl.bin`, `fdl2-dl.bin`, `fdl2-cboot.bin`,
   `custom_exec_no_verify_65015f08.bin`, `misc-wipe.bin`, `gen_spl-unlock`, `chsize`.
2. **spd_dump with the reconnect fix** (step 3): the one from the Cubot KingKong ES3
   package (same board) — https://github.com/KiMiGuel/Cubot-KingKong-ES3-Unisoc-T615-Root/releases
   (Linux binary or build with `make`; the Windows binary does NOT have the fix).
3. Magisk v31.1 APK (https://github.com/topjohnwu/Magisk/releases).
4. SPD driver (Windows) or `libusb` (Linux).

## Entering BROM (every time)

1. Hold **PWR 12-15 s** (forced power off; unplugging the cable does **not** power it off).
2. Wait 3 s.
3. Hold **VOL−** and plug the USB 2.0 cable.
4. Black screen = BROM. Windows: "SPRD U2S Diag (COMx)"; Linux: `lsusb` → `1782:4d00`.

The tool must be waiting **before** connecting. It is flaky: 1-3 attempts.

## Step 0 — Backup (mandatory)

With BROM up and `spd_dump`:

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec path /backup/dir r all_lite reset
```

- **Do not use `blk_size`**: it breaks the FDL2 load (`0x8b`).
- `r all_lite` **includes `splloader`** (the SPL), even though it is missing from the
  GPT table.
- Verify sizes and hashes; keep two copies (another disk/USB).

## Step 1 — Erase the SPL

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec e splloader reset
```

(The original guide also erases `splloader_bak`; it does not exist on the RX10v8.)

## Step 2 — Cooperative bootloader

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec w uboot_a fdl2-cboot.bin reset
```

Wait ~10 s. On this device the partition is **`uboot_a`** (not `uboot`).

## Step 3 — Run the unlock (use the spd_dump WITH the fix)

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl spl-unlock.bin 0x65000800
```

Created earlier with `gen_spl-unlock splloader.bin` (`spl-unlock.bin`, 65,944 bytes).

Expected output: `CHECK_BAUD FAIL` → `port reopen` → `CHECK_BAUD FDL1` →
`BSL_REP_VER: "SPRD3"` → `CMD_CONNECT FDL1` (= unlock applied) → `timeout` (normal).
If you never see `CMD_CONNECT FDL1`, run it once more.

## Step 4 — Verify the flag

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec verbose 2 read_part miscdata 8192 64 m.bin reset
```

`m.bin` (64 bytes): **64 zeros = locked** (repeat step 3); **32-byte string + two
hashes = unlocked**.

## Step 5 — Restore and wipe

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec w splloader u-boot-spl-16k-sign.bin w uboot_a uboot.bin w misc misc-wipe.bin reset
```

- `u-boot-spl-16k-sign.bin`: patched SPL (65,944 bytes).
- `uboot.bin`: original uboot trimmed with `chsize` (1,198,744 bytes).
- `misc-wipe` triggers the factory reset; the tablet wipes and boots on its own.

## Step 6 — Root with Magisk

1. Install the Magisk APK; enable Developer options + USB debugging.
2. `adb push init_boot_a.bin /sdcard/Download/init_boot.img`
3. Magisk → Install → Patch firmware/image → Select from storage → `init_boot.img`.
4. `adb pull /sdcard/Download/magisk_patched-*.img`
5. `adb reboot fastboot` (fastbootd), `fastboot getvar current-slot` (a),
   `fastboot flash init_boot_a magisk_patched-*.img`, `fastboot reboot`.

On Magisk 31 the shell `su` returns "Permission denied": grants are per app in the
**Superuser** tab.

## Quirks that save hours

- Unplugging does not power off the tablet: force PWR 12-15 s.
- Motherboard USB 3 / Type-C ports fail. Use USB 2.0 black.
- `blk_size` breaks the FDL2.
- `r all_lite` includes the SPL; the GPT XML does not list it.
- Real partition names: `splloader`, `uboot_a`, `boot_a`, `init_boot_a`.
- Step 3 needs the spd_dump with the reconnect fix.
- Erasing the SPL (step 1) is required: without it the flag does not change.

## Credits

TomKing062 (CVE-2022-38694 and spreadtrum_flash), KiMiGuel (Cubot ES3 package with the
reconnect fix), Hovatek (BROM/CM2 guides). Lanix RX10v8 case write-up from direct
experience; share it under the same license as the tools.
