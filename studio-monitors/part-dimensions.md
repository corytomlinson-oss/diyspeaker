# Part dimensions for the enclosure CAD

Drivers: read from the Tymphany spec sheet drawings (rev 1, 2017). Cory measured both drivers on 2026-12-25 and they match the sheets. The drawings are low resolution, so unclear digits were cross-checked by scaling. Values marked "scaled" aren't printed on the drawing; check them on the part before a final print.

## Woofer: Peerless SLS-85S25CP04-04

| Dimension | mm |
|---|---|
| Frame, widest | Ø105 ±0.2 |
| Frame across the two flat sides | 91 ±0.2 |
| Screw circle | Ø96.5 ±0.25 |
| Screw holes | 6 × Ø4.2, every 60°, two of them on the widest axis |
| Basket behind the frame | Ø75.4 ±1.0, so use a Ø77 cutout |
| Depth behind the frame's mounting face | 69.7 ±1.8 |
| Overall depth | 76.1 |
| Frame thickness | about 2.8 |
| Magnet | Ø71 |
| Surround height above the frame front | about 3.6 (calculated) |
| Raised front ring | about Ø82 (scaled) |

Mount it with the flat sides at top and bottom: 91 mm tall, 105 mm wide.

## Tweeter: Peerless XT25SC40-04

| Dimension | mm |
|---|---|
| Rim (flange) | Ø44 +0.05 / −0.10 |
| Depth behind the rim's front face | 20.8 ±0.2 |
| Overall, back to phase plug tip | 32.6 or 32.8 (digit unclear; scaling favors 32.8) |
| Phase plug tip ahead of the rim's front face | about 12 (calculated) |
| Raised front face | about Ø39, about 3 ahead of the rim (scaled) |
| Phase plug at its base | about Ø10 (scaled) |
| Rim thickness | about 2 (scaled) |
| Terminals | 4.8 × 0.5 and 2.8 × 0.5 tabs, at the edge of the rim, pointing back |

There are no screw holes. It must be clamped by the outer few millimetres of the rim, without touching the diaphragm or surround.

## Baffle check (hand calculation)

91 (woofer) + 110 (waveguide mouth) + 3 gaps of 6 = about 219 mm tall, inside the 230 mm print limit. Width is at least 105 plus edges, so about 120 mm.

## Amp board: Parts Express 320-699 (TPA3116D2)

From the quick reference guide (2025-03-04). Cory confirmed it matches the board, 2026-12-25.

| Dimension | mm |
|---|---|
| Board | 84.1 × 50.8 (3.31" × 2") |
| Mounting hole spacing | 76.2 × 43.9 (3" × 1.73") |
| Mounting holes | Ø2.8 (0.11"). The guide's hole size suits M2.5; try M3 before relying on it. |
| Volume knob past the board edge | about 19 (scaled). Less with the knob pulled off. |
| Height at the tallest part (the large capacitors) | 22.5 (measured by Cory, 2026-12-25). Allow about 30 with standoffs and air space. |

Screw terminals, in order from the 3.5 mm jack side: right −, right +, supply +, supply −, left −, left +. Line input: 3.5 mm jack or 3-pin JST XH (L+, G, R+). The volume control is also the on/off switch, so it must be left on, at a fixed setting, inside the box.

## Power supply: Mean Well IRM-60-xxST

From the datasheet, ±1 mm. Every IRM-60 ST voltage uses this same case. Still to check against the part.

| Dimension | mm |
|---|---|
| Overall | 109 × 52 × 33.5 tall |
| Mounting hole spacing | 98 × 33 |
| Mounting holes | 4 × Ø3.5 |
| Mounting tab height | 6.7 |
| Terminals | AC/L and AC/N at one end; −V, −V, +V, +V at the other |

## Still needed

- Inlet (723W): confirm 46.5 × 27.5 cutout, 50 overall height, 18.8 behind the panel plus room for wire terminals
