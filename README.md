# Desbloquear bootloader + root — Lanix Ilium Pad RX10v8 (Unisoc UMS9230, eMMC)

Guía basada en un caso real (nov-2026). **Borrar todos los datos** y puede dejar la
tablet sin arrancar si algo falla. Léela completa antes de tocar nada.

## Equipo verificado

- SoC Unisoc UMS9230 (T606), placa `ums9230_6h10`, **eMMC** 128 GB, 4 GB RAM.
- Android 14, A/B, build `RX10v8_OPEN_SW_02`, parche 2024-06-05, verified boot green.
- Resultado: bootloader desbloqueado (`ro.boot.flash.locked=0`, verifiedboot `orange`)
  y root con Magisk 31.1.

## Advertencias

- El **paso 5 borra los datos** (factory reset obligatorio del unlock).
- No hay PAC/firmware oficial del RX10v8: si queda a medias, la red es el BROM
  (siempre responde) + el respaldo del arranque. Aun así, no es riesgo cero.
- No uses cargadores/hubs USB 3: el BROM falla con `error -110` o "USB device not
  recognized". Usa un puerto **USB 2.0** (negro) y un cable de datos.

## Requisitos

1. Paquete de TomKing062 (CVE-2022-38694): release `ums9230_universal_unlock_EMMC.zip`
   con `spd_dump`, `fdl1-dl.bin`, `fdl2-dl.bin`, `fdl2-cboot.bin`,
   `custom_exec_no_verify_65015f08.bin`, `misc-wipe.bin`, `gen_spl-unlock`, `chsize`.
2. **spd_dump con el fix de reconexión** (paso 3): el del paquete de Cubot KingKong ES3
   (mismo tablero) — https://github.com/KiMiGuel/Cubot-KingKong-ES3-Unisoc-T615-Root/releases
   (binario Linux o compilar `make`; el binario de Windows NO trae el fix).
3. Magisk v31.1 (APK de https://github.com/topjohnwu/Magisk/releases).
4. Driver SPD (Windows) o `libusb` (Linux).

## Entrar al BROM (cada vez)

1. Mantén **PWR 12-15 s** (apagado forzado; desconectar el cable **no** apaga).
2. Espera 3 s.
3. Mantén **VOL−** y conecta el cable USB 2.0.
4. Pantalla negra = BROM. Windows: "SPRD U2S Diag (COMx)"; Linux: `lsusb` → `1782:4d00`.

El tool debe estar esperando **antes** de conectar. Es intermitente: 1-3 intentos.

## Paso 0 — Respaldo (obligatorio)

Con el BROM y `spd_dump`:

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec path /ruta/backup r all_lite reset
```

- **No uses `blk_size`**: rompe la carga del FDL2 (`0x8b`).
- `r all_lite` **incluye `splloader`** (la SPL), aunque no aparezca en la tabla GPT.
- Verifica tamanos y hashes; guarda dos copias (otro disco/USB).

## Paso 1 — Borrar la SPL

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec e splloader reset
```

(La guía original también borra `splloader_bak`; en el RX10v8 no existe y el comando falla.)

## Paso 2 — Bootloader cooperativo

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec w uboot_a fdl2-cboot.bin reset
```

Espera ~10 s. En este equipo la partición se llama **`uboot_a`** (no `uboot`).

## Paso 3 — Ejecutar el unlock (usar el spd_dump CON el fix)

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl spl-unlock.bin 0x65000800
```

Generado antes con `gen_spl-unlock splloader.bin` (crea `spl-unlock.bin` de 65,944 bytes).

Salida esperada: `CHECK_BAUD FAIL` → `port reopen` → `CHECK_BAUD FDL1` →
`BSL_REP_VER: "SPRD3"` → `CMD_CONNECT FDL1` (= unlock aplicado) → `timeout` (normal).
Si no ves `CMD_CONNECT FDL1`, repite una vez.

## Paso 4 — Verificar el flag

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec verbose 2 read_part miscdata 8192 64 m.bin reset
```

`m.bin` (64 bytes): **64 ceros = bloqueado** (repetir paso 3); **32 bytes de texto +
dos hashes = desbloqueado**.

## Paso 5 — Restaurar y borrar datos

```
spd_dump --wait 300 exec_addr 0x65015f08 fdl fdl1-dl.bin 0x65000800 fdl fdl2-dl.bin 0x9efffe00 exec w splloader u-boot-spl-16k-sign.bin w uboot_a uboot.bin w misc misc-wipe.bin reset
```

- `u-boot-spl-16k-sign.bin`: SPL parcheada (65,944 bytes).
- `uboot.bin`: uboot original recortado con `chsize` (1,198,744 bytes).
- El `misc-wipe` dispara el factory reset; la tablet borra y arranca sola.

## Paso 6 — Root con Magisk

1. Instala el APK de Magisk; activa Opciones de desarrollador + Depuración USB.
2. `adb push init_boot_a.bin /sdcard/Download/init_boot.img`
3. Magisk → Install → Patch firmware/image → Select from storage → `init_boot.img`.
4. `adb pull /sdcard/Download/magisk_patched-*.img`
5. `adb reboot fastboot` (fastbootd), `fastboot getvar current-slot` (a),
   `fastboot flash init_boot_a magisk_patched-*.img`, `fastboot reboot`.

En Magisk 31 el `su` del shell da "Permission denied": los permisos se dan por app
en la pestaña **Superuser**.

## Quirks que ahorran horas

- Desconectar el cable no apaga la tablet: hay que forzar PWR 12-15 s.
- USB 3 / Type-C de mother: falla. USB 2.0 negro.
- `blk_size` rompe el FDL2.
- `r all_lite` incluye la SPL; el XML GPT no la lista.
- Nombres reales: `splloader`, `uboot_a`, `boot_a`, `init_boot_a`.
- El paso 3 necesita el `spd_dump` con el fix de reconexión.
- El borrado de la SPL (paso 1) es necesario: sin él, el flag no cambia.

## Créditos

TomKing062 (CVE-2022-38694 y spreadtrum_flash), KiMiGuel (paquete Cubot ES3 con el fix
de reconexión), Hovatek (guías de BROM/CM2). Guía del caso Lanix RX10v8 recopilada de
la experiencia directa; compártela con la misma licencia que las herramientas.
