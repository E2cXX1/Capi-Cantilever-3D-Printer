# Capi — Cantilever 3D Printer

A small **cantilever** FDM 3D printer designed to be reproducible by someone
building their first machine. It uses 2020/2040 aluminium extrusion, **MGN9H
linear rails on the X, Y and Z axes**, four NEMA 17 motors, a T8 lead screw for
Z and a **180 × 180 mm** build area — all driven by a single **MKS SBase V1.3**
running **Smoothieware**, so the entire machine is configured with one text file
on a microSD card.

No compiled firmware. No host computer. No custom PCBs.

![Capi cantilever 3D printer](images/printer-render.png)

---

## Why this design

- **One upright.** A cantilever carries the X gantry on a single column, so
  there are fewer parts, fewer alignments and less to get square than on a
  gantry printer.
- **Linear rails everywhere.** MGN9H rails bolt straight to the extrusion and
  hold preload out of the box — no wheel tensioning, no flat spots.
- **One board.** The MKS SBase V1.3 has the drivers on-board and reads its whole
  configuration from `config.txt` on an SD card. Changing a setting is editing a
  text file and pressing reset.
- **Printable parts only.** Everything custom is a part you print; see
  [`CAD/STL`](CAD/STL).

## Specifications

| | |
|---|---|
| Kinematics | Cartesian, cantilever |
| Build volume | 180 × 180 mm |
| Bed | Heated, 180 × 180 mm, 24 V |
| Motion | MGN9H linear rails — X, Y, Z |
| Z drive | T8 lead screw, 8 mm lead |
| Motors | 4 × NEMA 17 |
| Structure | 2020 / 2040 aluminium extrusion |
| Control board | MKS SBase V1.3 (LPC1768) |
| Firmware | Smoothieware — `config.txt` on microSD |
| Hotend | Ender-3 type, 100 k NTC thermistor, 0.4 mm nozzle |
| Supply | 24 V |
| Host | Any PC, USB serial @ 115200 baud |

## Repository layout

```
CAD/
  STL/           printable parts, ready to slice
  SolidWorks/    parametric sources (.SLDPRT / .SLDASM)
firmware/
  config.txt     Smoothieware configuration for the MKS SBase V1.3
  README.md      how to prepare the card, flash and boot
docs/
  wiring.md      board pinout and how everything connects
  calibration.md steps/mm, current, PID, offsets, slicer settings
images/
  printer-render.png
BOM.csv          bill of materials
```

## Bill of materials

See [`BOM.csv`](BOM.csv). Grouped:

| Group | What |
|---|---|
| Electronics | MKS SBase V1.3, 24 V PSU, LM2596 buck converter, endstop, fans |
| Motion | 4 × NEMA 17, 3 × MGN9H rail, T8 lead screw + 5×8 coupler, GT2 belts/pulleys |
| Hotend | Ender-3 type hotend, 24 V heater cartridge, 100 k NTC thermistor |
| Bed | 180 × 180 mm 24 V heated bed, thermistor, magnetic surface, leveling kit |
| Structure | 2020 / 2040 extrusion, corner brackets, T-nuts, screws, heat-set inserts |
| Printed | The parts in [`CAD/STL`](CAD/STL) |

> Quantities and extrusion / rail **lengths are not fixed here** — read them off
> the CAD model, which is the single source of truth for this machine.

## Print the parts

All printable parts are in [`CAD/STL`](CAD/STL):

| Part | File |
|---|---|
| Z carriage / mount | `z mount.STL`, `z mount v3.STL` |
| X carriage | `x axis carrier.STL` |
| Extruder mount | `suport extruder.STL`, `support extruder.STL` |
| Hotend mount | `support hotend v2.STL` |
| Hotend fan enclosure | `hotend fan enclousure.STL` |
| Fan duct | `single fan airduct.STL` |
| Endstop bracket | `endstop bracket.STL`, `endstop bracket_v2.STL` |
| Feet | `feet 20x40.STL`, `pé perfil 20x40.STL` |

Suggested settings: **PETG or ABS**, 0.2 mm layers, **4 perimeters**, 40 %
infill. Parts that clamp onto extrusion or carry a rail want the extra walls.
The matching parametric sources are in [`CAD/SolidWorks`](CAD/SolidWorks) —
`impressora 3d montagem solid.SLDASM` is the full assembly, and it is the
reference for how everything fits together.

## Suggested build order

1. **Base frame** — 2020 extrusion + corner brackets + printed feet.
2. **Z column** — 2040 column, MGN9H rail and T8 lead screw with the coupler.
3. **Z carriage** — printed Z mount onto the rail and the lead screw nut.
4. **X gantry** — 2020 beam and MGN9H rail onto the Z carriage (the cantilever).
5. **Toolhead** — X carriage, hotend mount, fan duct, extruder, hotend.
6. **Y axis and bed** — rail, bed plate, springs, heated bed and surface.
7. **Electronics** — board, PSUs and the buck converter on the frame, then
   wire it following [`docs/wiring.md`](docs/wiring.md).

Square the frame as you go and re-check it before wiring.

## Electronics and wiring

Full pinout and connection notes: [`docs/wiring.md`](docs/wiring.md). Summary:

| Load | MKS SBase V1.3 terminal | Pin |
|---|---|---|
| Heated bed | `H-BED` | 2.5 |
| Bed thermistor | `TH1` | 0.23 |
| Hotend heater | `Heater1` | 2.7 |
| Hotend thermistor | `TH2` | 0.24 |
| Part cooling fan | `FAN` | 2.4 |
| X endstop | `X-` | 1.24 |
| X / Y / Z / E0 steppers | `X` / `Y` / `Z` / `E0` | drivers on-board |

Everything runs on 24 V. If you use 12 V fans, feed them from an LM2596
step-down set to 12 V — never from a 24 V PWM output at 50 %, which still
applies 24 V pulses and kills the fan.

## Firmware

[`firmware/config.txt`](firmware/config.txt) is the complete Smoothieware
configuration: it assumes a **1/32 microstepping jumper**, **16T GT2 pulleys**
(X/Y = 200 steps/mm) and a **T8 lead screw with an 8 mm lead** (Z = 800
steps/mm). The full procedure — MBR/FAT32 card preparation, flashing
`firmware.bin` on a blank board, and the `M105` sanity check — is in
[`firmware/README.md`](firmware/README.md).

## First start and calibration

Follow [`docs/calibration.md`](docs/calibration.md): microstepping and steps/mm,
motor current, X endstop offset, PID for the hotend and the bed, then extruder
steps/mm and the Z offset for the first layer.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `M105` replies only `ok` | The board did not read `config.txt` | File named `config.txt.txt`; card is GPT instead of **MBR**; not FAT32 |
| A new FAT32 card is ignored | Partition table / size | Rebuild as **MBR + 2 GB + FAT32, 4 KB clusters** (`diskpart`, see `firmware/README.md`) |
| PC cannot read the card, the board can | Dirty bit left by the USB mass-storage mode | `cat /sd/config.txt` over serial, or `chkdsk X: /f` |
| `T:inf` / `B:inf` / `-14` | Thermistor open circuit or TH1/TH2 swapped | Reseat TH1 (bed) and TH2 (hotend) |
| Temperature graph is blank | Monitoring not enabled | Tick **Monitor printer** in Pronterface |
| `firmware.bin` is not renamed | Board did not flash | Check the card is MBR/FAT32 and the file is a real ~400 KB binary |
| An axis runs backwards | Motor polarity | Flip the plug, or invert the `dir_pin` with `!` |

## Contributing

Issues and pull requests are welcome — especially measured corrections to the
BOM, better print settings, and fixes for parts that are hard to print.

## License

Released under **Creative Commons Attribution-ShareAlike 4.0 International** —
see [`LICENSE`](LICENSE). Use it, modify it, sell what you build; just credit
this project and keep derivatives under the same license.
