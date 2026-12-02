# Calibration

Do these in order. Each one depends on the previous.

---

## 1. Microstepping jumper and steps/mm

`config.txt` assumes the on-board microstepping jumper is at **1/32**:

```
steps_per_mm = motor_steps * microsteps / mm_per_revolution
```

| Axis | Motor | Microsteps | mm / rev | steps/mm |
|---|---|---|---|---|
| X | 200 | 32 | 32 (16T GT2) | **200** |
| Y | 200 | 32 | 32 (16T GT2) | **200** |
| Z | 200 | 32 | 8 (T8, 8 mm lead) | **800** |

If your pulley or screw is different, recompute. If the jumper is at 1/16,
every value halves.

**Verify empirically:** command a 100 mm move, measure the real travel, then

```
new_steps_per_mm = current_steps_per_mm * (requested / measured)
```

## 2. Motor current

Start at the values in `config.txt` (X/Y/Z `0.6 A`, extruder `0.9 A`) and change
one axis at a time. Too low → the motor skips under load. Too high → the driver
and the motor get hot enough to burn you.

Smoothieware's `currentcontrol_module_enable true` lets you tune the current at
runtime, without editing the file:

```
M907 X0.6 Y0.6 Z0.6 E0.9
M500        # save
```

## 3. X endstop and offset

1. Switch released, send `M119` → expect `min_x:0`; press it → `min_x:1`.
   Inverted? Add or remove the `!` on the pin in `config.txt`.
2. Set `alpha_min 0`, run `G28 X` (do **not** run a bare `G28` while Y and Z have
   no endstop).
3. Jog X until the nozzle is exactly over the bed's left edge and note the
   distance moved (say 12.5 mm).
4. Set `alpha_min -12.5`. After homing, `X = 0` is now the bed's left edge.

## 4. Hotend and bed PID

```
M303 E0 S200 C8      # hotend, 200 C, 8 cycles
M303 E-1 S60 C8      # bed, 60 C, 8 cycles
```

Paste the reported `P`/`I`/`D` into `config.txt` as `p_factor`, `i_factor`,
`d_factor` (Smoothieware names), then re-run and check the temperature holds
steady without overshoot.

## 5. Extruder steps/mm

1. Remove the nozzle, or mark the filament 120 mm above the extruder inlet.
2. Heat the hotend, then: `G91` / `G1 E100 F100` / `G90`.
3. Measure how much filament actually went in. If it was 95 mm instead of 100:

   ```
   new_steps = 200 * 100 / 95 = 210.5
   ```
4. Repeat until within ~1 %.

## 6. Z offset / first layer

Home Z, then jog down until a sheet of paper drags slightly under the nozzle.
Record the height and set it as your slicer's Z offset (or `G92 Z0` +
`M500`). Re-check after any change to the bed or the toolhead.

---

## Slicer starting point

| Setting | Value |
|---|---|
| Build volume | 180 × 180 mm |
| Nozzle | 0.4 mm |
| Filament | 1.75 mm |
| Layers | 0.2 mm typical |
| Print speed | ≤ 60 mm/s (see `max_velocity` in the config) |
| Bed temperature | ≤ 115 °C (`max_temp` in `config.txt`) |
| Nozzle temperature | ≤ 260 °C (`max_temp` in `config.txt`) |

Nothing in the slicer needs a negative origin — the printer compensates on
homing. A purge line at `X-2` in the start G-code cleans the nozzle off the bed
before the first layer.
