# Firmware — Smoothieware on the MKS SBase V1.3

The Capi runs **[Smoothieware](https://smoothieware.org/)** on a
**MKS SBase V1.3** (LPC1768, on-board stepper drivers). Configuration is a
single text file, `config.txt`, read from the microSD card at boot — no
compiler, no IDE, nothing to flash if the board already runs Smoothieware.

| File | Purpose |
|---|---|
| `config.txt` | The printer configuration. Copy it to the SD card. |
| `FIRMWARE.CUR` | *(not shipped)* Smoothieware build already flashed on the board. |

---

## 1. Prepare the microSD card

The LPC1768 bootloader is picky. The card must be:

- **MBR** partition table — **not GPT** (this is what Windows usually writes on
  a new card, and the board will silently ignore it);
- **FAT32**;
- **4096-byte (4 KB) allocation unit**;
- ideally **≤ 32 GB**, and a small partition works better than a huge one.

If a new card is ignored, force it (Windows, `cmd` **as Administrator**,
replace `X` with your card's number from `list disk`):

```
diskpart
list disk
select disk X
clean
convert mbr
create partition primary size=2048
format fs=fat32 unit=4096 quick
assign
exit
```

> Double-check `select disk X` — picking the wrong disk wipes your system drive.

## 2. Copy the configuration

1. Put `config.txt` in the **root** of the card.
2. Make sure Windows did not save it as `config.txt.txt` (turn on *File name
   extensions* in Explorer, or use *Save as → All files*).

## 3. Flash the firmware (only once, on a blank / non-Smoothie board)

- **Already running Smoothieware:** skip this step. The board keeps the firmware
  in flash and only re-reads `config.txt`.
- **New board, or one that was running Marlin:** download the pre-built
  `firmware.bin` for the LPC1768 / MKS SBase from
  [Smoothieware](https://github.com/Smoothieware/Smoothieware/tree/edge/FirmwareBin)
  (pick the 3D-printer build, **not** the `-cnc` one) or from
  [makerbase-mks/MKS-SBASE](https://github.com/makerbase-mks/MKS-SBASE), and
  drop it in the root next to `config.txt`.
  - Use the file's **Download raw file** button — *Save link as…* saves an HTML
    page instead of the ~400 KB binary.
  - On the next power-up the LEDs blink for ~10 s and the file is renamed to
    `FIRMWARE.CUR`. That rename is your confirmation that it flashed.

## 4. Boot and verify

1. Power off, insert the card, power on.
2. Connect over USB at **115200 baud** (Pronterface, OctoPrint, …).
3. Send **`M105`** and check the reply:

   ```
   ok T:21.4 /0.0 B:20.8 /0.0
   ```

   - `T:` = hotend, `B:` = bed, both near room temperature → good.
   - Only `ok` and no `T:`/`B:` → `config.txt` was not read (wrong file name,
     wrong partition table, bad card).
   - `T:inf` / `B:inf` / `-14` / `0` → the config loaded but a thermistor is
     unplugged, or TH1/TH2 are swapped.
4. In Pronterface, tick **Monitor printer** or the temperature graph stays blank.

## 5. Useful console commands

| Command | Meaning |
|---|---|
| `M105` | Report temperatures |
| `M119` | Report endstop states |
| `M114` | Report current position |
| `M115` | Report firmware version |
| `M503` | Report current settings |
| `M500` | Save settings to the SD card |
| `ls /sd` | List the SD card (Smoothieware's built-in shell) |
| `cat /sd/config.txt` | Print the config file on the SD card |
| `reset` | Reboot the board |

`cat /sd/config.txt` is the trick to read a card that Windows refuses to mount
because the board left a dirty bit on it.

---

## Editing this config

`firmware/config.txt` in this repository differs from the file the author first
ran in three places, all of them because the rest of the machine had already
moved on:

| Setting | Original | Here | Why |
|---|---|---|---|
| `temperature_control.bed.enable` | `false` | `true` | The machine is built with the 180 × 180 mm heated bed. |
| `gamma_steps_per_mm` | `200` | `800` | Z now uses a T8 lead screw with an 8 mm lead. |
| `endstops_enable` | `false` | `true` | The X endstop is installed, with `alpha_min = -10`. |

Y and Z still have no endstop — their lines are `nc`, ready for the pin from
[`../docs/wiring.md`](../docs/wiring.md).
