# CLAUDE.md: studio-monitors

Context for Claude working in this folder. Read this before making changes.

## What this project is

A DIY two-way active studio monitor built by Cory as a learning project, inspired by the Genelec 4020C and kept as cheap as practical. Each speaker has its own PCM1808 ADC, Pico 2 running DSPi, PCM5102 DAC, TPA3116D2 class D amp, and Mean Well IRM-60-24ST PSU (Class II, screw terminals). The enclosure is 3D-printed on a Bambu Lab X1C. The full design rationale is in README.md.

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

- Woofer: Peerless SLS-85S25CP04-04 (3.5" paper cone), $21.00. Datasheet on file. Frame Ø105 mm trimmed to 91 mm; bolt circle appears to be Ø96.5 mm.
- Tweeter: Peerless by Tymphany XT25SC40-04 (1" ring radiator, faceplate-free), $18.00. Replaced the ND25FN-4 (out of stock long-term). Its "central waveguide" is the phase plug only; the baffle waveguide is still ours to design (the learning goal). Xmax 0.1 mm, so keep the crossover near 3 kHz. Spec sheet on file.
- Crossover: LR4 at about 2.5 to 3 kHz, starting at 3 kHz, in DSPi.
- Enclosure: ported, 3D-printed, size open. The 165 × 114 × 127 mm reference is too small for the woofer plus a useful waveguide; the first 3D layout is 130 × 150 × 220 mm outside, about 2.8 L net. See README.md, including the safety findings.
- Estimated cost: about $111 to $126 per speaker (parts about $91, plus filament and misc.).
- Stage: all parts in hand (2026-12-23). Next is `bench-bring-up.md`. The ordered open items are in README.md.
- PCM1808 boards: known flaw, remove the two ceramic input capacitors. Both input resistors are 10 kΩ (`103`); there is no 1 MΩ part.
- Fallback if the ADC rework fails: one Pico and two DACs run both speakers over USB, needing at most one ADC. See README.md. Not the main plan.
- Supply stays at 24 V (decided 2026-12-25). The amp board is recommended for 12 to 19 V, but its capacitors are 35 V and the chip is rated to 26 V. Fallback: IRM-60-15ST.
- Tweeter needs a series protection capacitor, because DSPi's factory state is full range on both outputs.
- Measurement gear to buy: UMIK-1 mic, 3.5 mm to RCA cable, multimeter, mic stand. USB interface is optional (timing loopback, impedance); use REW's acoustic timing reference instead. REW and WinISD are free.

## Files

- README.md: project overview, design decisions, costs, and open items. Keep this current when decisions change.
- bench-bring-up.md: staged electronics build and test guide. Replaces the functional test in pcm1808-board-test.md.
- datasheets/: PDFs for the chosen parts. Add each new part's document here as it comes in, unless it says not to reproduce it: this repo is public.
- part-dimensions.md: measured and datasheet dimensions for the enclosure CAD.
- parts-list.md: parts, sources, and missing items.
- pcm1808-board-test.md: static test record.
- measurements/: mic calibration and future measurements.
- CLAUDE.md: this file.

Add new files (calculations, WinISD exports, measurement logs, CAD notes) as separate files in this folder, not inside README.md.
