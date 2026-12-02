# Wiring — MKS SBase V1.3

Every pin below is the one used by [`firmware/config.txt`](config.txt) and is
silkscreened on the board. Pin numbers are Smoothieware / LPC1768 names
(`P2.7` is written `2.7`).

> ⚠️ **Power off and unplug the PSU before touching any terminal.** The MKS
> SBase V1.3 switches the **negative** side of the load (`low-side` MOSFET), so
> loads share a common +V rail.

---

## 1. Power

| Terminal | Connect to | Notes |
|---|---|---|
| `POWER` + / − | 24 V PSU (main) | Main board supply. **Never reverse polarity.** |
| `5V`/`VCC` | — | Not used when the PSU feeds the board. |
| USB | Host PC for flashing / serial | Keep the USB/INT jumper in the correct position for the source you use. |

The board itself runs on 24 V. Any 12 V part (fans, for example) needs a
separate step-down — see §6.

---

## 2. Stepper motors (A4988-style / DRV8825 on-board drivers)

| Axis | Connector | Step | Dir | Enable |
|---|---|---|---|---|
| X | `X` (M2) | 2.0 | 0.5 | 0.4 |
| Y | `Y` (M3) | 2.1 | 0.11 | 0.10 |
| Z | `Z` (M4) | 2.2 | 0.20 | 0.19 |
| E0 | `E0` (M1) | 2.3 | 0.22 | 0.21 |

- The 4-pin motor plugs are keyed; a NEMA 17 wired 1-2-3-4 goes in as-is. If an
  axis runs backwards, flip the plug or invert the `dir_pin` with a `!`.
- **Microstepping jumper:** the on-board drivers support **1/16 and 1/32**. The
  shipped `config.txt` assumes **1/32**. Check the jumper on the board before
  you calibrate — otherwise every steps/mm value is halved.

Currents in `config.txt`: X/Y/Z = 0.6 A, extruder = 0.9 A.

---

## 3. Thermistors

| Connector | Pin | Sensor |
|---|---|---|
| `TH1` | 0.23 | Heated bed |
| `TH2` | 0.24 | Hotend |
| `TH3` | 0.25 | free |
| `TH4` | 0.26 | free |

Both thermistors in this build are **100 k NTC (`EPCOS100K`)**, the standard
Ender-3 type.

The board needs its 3.3 V rail alive to read thermistors — if the USB/INT
jumper is in the wrong position the board will not even talk over serial.

---

## 4. Heaters (green screw terminals)

| Terminal | Pin | Load |
|---|---|---|
| `H-BED` | 2.5 | Heated bed, 180 × 180 mm, 24 V |
| `Heater1` / `E0` | 2.7 | Hotend heater cartridge |
| `Heater2` / `E1` | 2.6 | free (optional hotend heatsink fan) |
| `FAN` | 2.4 | Part cooling fan |

Heater cartridges and bed resistors have **no polarity**; respect `+`/`−` only
if the part has an LED or a marked terminal. Fans **do** have polarity — red to
`+`, black to `−`.

---

## 5. Endstops

| Connector | Pin | Signal |
|---|---|---|
| `X-` | 1.24 | X min ← used |
| `X+` | 1.25 | X max |
| `Y-` | 1.26 | Y min |
| `Y+` | 1.27 | Y max |
| `Z-` | 1.28 | Z min |
| `Z+` | 1.29 | Z max |

- `^` in `config.txt` enables the internal pull-up; append `!` to invert it.
- Mechanical switch, **normally open to GND**: pin `1.24^` (as shipped).
- Mechanical switch, **normally closed to GND**: pin `1.24^!`.
- Test before moving: send **`M119`** with the switch released, then pressed.
  Released must read `min_x:0`, pressed `min_x:1`.
- The `J4` jumper selects **3V3** or **5V** for the endstop connectors. Use
  `3V3` with the internal pull-up.

The X switch is mounted 10 mm to the left of the bed, which is why
`alpha_min = -10` in `config.txt`.

---

## 6. 12 V fans on a 24 V supply

**Do not** run a 12 V fan from a PWM output at 50 % and call it 12 V — the fan
still sees 24 V pulses and its internal driver will die. Use a step-down
converter (LM2596 or similar), set it to 12 V with a multimeter *before*
connecting the fan:

- **Heatsink fan (always on):** buck input from the 24 V PSU, fan on the buck's
  12 V output.
- **Part cooling fan (PWM controlled):** buck input from the 24 V PSU, fan `+`
  on the buck's 12 V output, fan `−` on the `FAN` terminal. Because the board
  switches the low side, the fan runs on a real 12 V and still responds to
  0–100 % from the slicer.

---

## 7. Communication

| Setting | Value |
|---|---|
| Baud rate | 115200 |
| Host software | Pronterface / OctoPrint / `screen` |

`uart0.baud_rate 115200` and `second_usb_serial_enable false` in `config.txt`.
