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
| Mounting holes | Ø2.8 (0.11"). The guide's hole size suits M2.5. The box's posts are made for M2 × 8 with a nylon washer (2026-12-26). |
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

## Power inlet: Qualtek 723W-BEL3BR51A

From the 723W-BEL drawing (2024-02-28). Fit test passed 2026-12-26.

| Dimension | mm |
|---|---|
| Front lip | 50 × 30.5, 3 thick |
| Panel cutout | 46.5 × 27.5 (+0.2 / 0), corner radius 3.5 |
| **Panel thickness** | **1.5 (+0.3 / 0)**. The "A" suffix is the 1.5 mm version; other suffixes are 1.0, 1.2 and 2.0. |
| Body depth, front of lip to back of body | 18.8, so about 15.8 behind the panel's front face |
| Metal tabs, front of lip to tab ends | about 29 (scaled), so about 26 behind the panel's front face |
| Space to reserve behind the panel | about 45, for push-on connectors and wire bends (estimate) |
| Tabs | 4.8 wide, 0.83 thick (measured 2026-12-26) |

Held by snap-in clips on the sides, no screws. Make the back wall 1.5 mm thick around the cutout, and leave clearance behind it for the clips to open.

**Fuse holder:** a small drawer that slides into the middle slot and holds one 5 × 20 mm fuse. Found 2026-12-26.

**Wiring note:** the drawing shows separate tabs for the inlet (L, N, E, fuse) and the switch (1A, 2A, 3B, 4B). They appear not to be joined inside, so short jumper wires are needed between them. Confirm with the meter, unplugged, when the mains procedure is written.

## ADC: PCM1808 module (purple)

| Dimension | mm |
|---|---|
| Board | 34 × 27 (seller's drawing, from Cory 2026-12-25) |
| Mounting hole spacing | 30 × 23 (confirmed by fit test, 2026-12-26) |
| Mounting holes | about Ø3.5 (scaled) |

## DAC: Adafruit 6250 (PCM5102)

From [Adafruit's board file](https://github.com/adafruit/Adafruit-PCM510x-I2S-DAC-PCB), checked against Cory's measurements on 2026-12-26.

| Dimension | mm |
|---|---|
| Bare board | 30.48 × 20.32 |
| Overall, with the jack sticking out | 32.5 × 20.3 × 6.2 |
| Mounting hole spacing | 25.4 × 15.24 (Cory confirmed the 25.4 with calipers) |
| Mounting holes | 4, each 2.54 from the edges; drilled 2.5, measured 2.4 |

M2 screws fit these holes. M2.5 and M3 don't.

## RCA jack: Switchcraft 3501FPX

| Dimension | mm |
|---|---|
| Panel hole | 7.14 (0.281") |
| Thread | 1/4-32, hex nut on the inside |
| Maximum panel thickness | 4.8 (0.19", maker's drawing) |
| Outside dimension at the front | 11.1 (0.438") |
| Overall length | about 21.8 (0.86", maker's drawing) |

## Heat switch: Cantherm CS707025Y

From the maker's R53 datasheet drawings.

| Dimension | mm |
|---|---|
| Cap | 16.2 across, 12.3 deep |
| Mounting ring | 29.5 long, holes 23.8 apart, 3.6 wide |
| Blades | 6.3 × 0.8 |
| Across the blade tips | about 39.6 (scaled) |

The posts suit a ring at 45° to the blades, as drawn. A ring fixed at 90° or at the opposite 45° won't fit.

## Solder boards: EPLZON pack (5 large, 2 mini)

Sizes from sellers' listings for the same pack, 2026-12-26. Due about 2026-12-30.

| Dimension | Large | Mini |
|---|---|---|
| Board | 88.9 × 52.1 | 50.8 × 38.1 |
| Mounting hole spacing | **to measure** | **to measure** |
| Mounting hole size | Ø3.2 or Ø2.2 (listings don't say which board) | same |

## USB cable: Veeloon USB-C female to micro-USB male, 7 inch

| Dimension | mm |
|---|---|
| Head (USB-C end), width × thickness × length | **to measure** (drawn as 12.5 × 7.5 × 25) |
| Plug (micro-USB end), width × thickness × length | **to measure** (drawn as 11.5 × 8 × 25) |

## Fit tests

Results are in `fit-tests/README.md`.
