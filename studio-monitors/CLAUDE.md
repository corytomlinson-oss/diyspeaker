# CLAUDE.md: studio-monitors

Context for Claude working in this folder. Read this before making changes.

## What this project is

A DIY two-way active studio monitor built by Cory as a learning project, inspired by the Genelec 4020C and kept as cheap as practical. Each speaker has its own PCM1808 ADC, Pico 2 running DSPi, PCM5102 DAC, TPA3116D2 class D amp, and Mean Well IRM-60-15ST PSU (Class II, screw terminals). The enclosure is 3D-printed on a Bambu Lab X1C. The full design rationale is in README.md.

## Hard constraints (do not change without asking)

- Enclosure must print on the X1C as one piece: longest side at or below about 230 mm (build volume 256 × 256 × 256 mm).
- Everything inside the box, including the PSU. Users connect only power and one RCA cable.
- Analog input, so the speakers work with a record player.
- Ported front box with a vented rear electronics space (Cory's decision, 2026-12-25; replaces sealed). See README.md.
- Learning project and cheap: prefer low-cost parts and simple builds, and say so when a choice costs more.

## Working conventions

- Label every calculated number as an estimate or hand calculation unless it's from a manufacturer datasheet or a measurement.
- Cite sources for driver specs. Note when a value is missing, like Xmax or a cutout diameter, rather than guessing silently.
- Keep units explicit: mm, L, Hz, Ω, Tm, dB.
- Don't present WinISD results as if they were run unless the output is actually provided. WinISD runs on Windows, and Cory runs it locally.
- Don't claim a driver is in stock or in production without a current source. Parts status changes.
- Parts prices are listing prices from the date they were checked. Re-check before purchase.
- Some data sources have errors. The ND20FB-4 data package readme referenced a different model, and its Fs disagreed with the spec sheet. Flag such conflicts instead of picking one silently.

## Current state

- Woofer: Peerless SLS-85S25CP04-04 (3.5" paper cone), $21.00. Datasheet on file. Frame Ø105 mm trimmed to 91 mm; bolt circle Ø96.5 mm, cutout Ø77 mm (both fit-tested 2026-12-26).
- Tweeter: Peerless by Tymphany XT25SC40-04 (1" ring radiator, faceplate-free), $18.00. Replaced the ND25FN-4 (out of stock long-term). Its "central waveguide" is the phase plug only; the baffle waveguide is still ours to design (the learning goal). Xmax 0.1 mm, so keep the crossover near 3 kHz. Spec sheet on file.
- Print materials: Bambu PC FR (UL 94 V-0) for the mains cover, inner wall, back cover and tray; ordinary PETG for the front box and clamp ring. Decided 2026-12-26. See README.md, "Print materials".
- Crossover: LR4 at about 2.5 to 3 kHz, starting at 3 kHz, in DSPi.
- Enclosure: ported, 3D-printed, fourth layout: 130 × 185 × 230 mm outside, with a USB-C port on the back for DSPi settings, about 1.89 L net. 3D model is linked in README.md. Fit tests: port, tweeter, woofer, inlet and ADC passed 2026-12-26 (see `fit-tests/README.md`); heat switch and RCA wait for parts. Don't print the whole box or the tray until they pass and the solder boards' holes and the USB cable's head are measured.
- Estimated cost: about $111 to $126 per speaker (parts about $91, plus filament and misc.).
- Stage (2026-12-26): see "Status" in README.md. Next: measure the solder boards' holes (due about 2026-12-30) and finish the tray, then solder header pins on one DAC and one Pico and start `bench-bring-up.md`, stage A, step 3. Cory is new to soldering.
- PCM1808 boards: known flaw, remove the two ceramic input capacitors. Both input resistors are 10 kΩ (`103`); there is no 1 MΩ part.
- Fallback if the ADC rework fails: one Pico and two DACs run both speakers over USB, needing at most one ADC. See README.md. Not the main plan.
- Supply is 15 V, IRM-60-15ST (changed 2026-12-25; the 24 V units were returned). Older notes saying 24 V mean this supply's output.
- Tweeter needs a series protection capacitor, because DSPi's factory state is full range on both outputs.
- Measurement gear: UMIK-1 mic bought, calibration files in `measurements/umik-1/`. Also needed: 3.5 mm to RCA cable, multimeter (Cory has one), mic stand. USB interface is optional (timing loopback, impedance); use REW's acoustic timing reference instead. REW and WinISD are free.

## Files

- README.md: project overview, design decisions, costs, and open items. Keep this current when decisions change.
- bench-bring-up.md: staged electronics build and test guide. Replaces the functional test in pcm1808-board-test.md.
- datasheets/: PDFs for the chosen parts. Add each new part's document here as it comes in, unless it says not to reproduce it: this repo is public.
- part-dimensions.md: measured and datasheet dimensions for the enclosure CAD.
- box-model/: draft STEP export of the whole box. Re-export it when the 3D model changes.
- fit-tests/: STL and 3MF test pieces, with print directions and what to check.
- parts-list.md: parts, sources, and missing items.
- pcm1808-board-test.md: static test record.
- measurements/: mic calibration and future measurements.
- CLAUDE.md: this file.

Fasteners: M2, M3 and M4 only. Counts are in parts-list.md, "Fasteners".

Add new files (calculations, WinISD exports, measurement logs, CAD notes) as separate files in this folder, not inside README.md.
