# LT8609 Buck Converter: 12 V to 3.3 V at 2 A

A synchronous buck converter built around Analog Devices' LT8609, designed from the datasheet up. Every component was calculated by hand, the circuit was simulated in LTspice, the board was laid out in KiCad (through to Gerbers), and then it was rebuilt in Altium Designer with orderable manufacturer parts.

**Status:** designed and simulated. Not yet fabricated.

![Altium 3D view](images/altium_3d_angle.png)

## Key results (LTspice, 12 V input, 25 °C)

| Quantity | Result |
|---|---|
| Output | 3.31 V (3.316 V calculated), 2 A |
| Input | 9–15 V, 12 V nominal |
| Switching frequency | 2 MHz (RT = 18.2 kΩ) |
| Efficiency at 2 A | 91.4 % |
| Output ripple at 2 A | 1.1 mV peak-to-peak |
| Load step 0.2 → 2 A | 142 mV dip (4.3 %) |
| Load step, capacitors derated to 45 µF | 158 mV dip (4.8 %), still below the 5 % target |
| Load release 2 → 0.2 A | 126 mV overshoot (3.8 %) |
| Soft start | about 0.39 ms |
| Board | 48 × 12 mm, 2 layers, DRC 0 errors / 0 warnings in KiCad and Altium |

## Main design choices

- **Inductor:** 2.2 µH Coilcraft XGL4020-222ME. Ripple is about 0.54 A (27 % of 2 A), and the 2.3 A peak stays below the 2.7 A saturation rating.
- **Output capacitors:** 3 × 22 µF X7R 1206 ceramics (Murata).
- **Feedback:** 324 kΩ / 100 kΩ divider, giving 0.782 V × (1 + 324/100) = 3.316 V.
- **Feed-forward capacitor:** 68 pF C0G (Murata GRM1885C1H680JA01D). This and the third output capacitor brought the load-step dip from 5.9 % to 4.3 %. With the capacitors derated for DC bias, two capacitors failed the 5 % target and three still pass, which is why the third capacitor stays.
- **Layout:** hot loop first (100 nF input capacitor at VIN with its own ground via), a small switch node, solid ground planes on both layers, and thermal vias under the exposed pad.

## Repository contents

| Folder | Contents |
|---|---|
| `LTspice/` | Simulation file and result plots |
| `KiCad/` | KiCad schematic, PCB and symbol library |
| `KiCad/Gerbers/` | Gerber and drill files (11 files) |
| `Altium/` | Altium Designer project, schematic, PCB and DRC report |
| `images/` | 3D views from Altium and KiCad |
| `docs/` | Design summary and bench test plan (PDF) |

## Next steps

1. Fabricate and assemble the board, then run the bench test plan in `docs/`.
2. Confirm the load step on hardware with the capacitors' real (DC-bias-reduced) capacitance, since this is the result with the least margin.
3. Add an input filter, and check the 2 MHz harmonics in the 118–137 MHz VHF airband with a near-field probe.

## Author

Ishara Abeyrathne, Master of Engineering (Electrical), ANU
