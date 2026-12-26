# DIY Active Studio Monitors

A learning project: a pair of small DIY two-way active studio monitors, inspired by the Genelec 4020C and kept as cheap as practical. Each speaker is self-contained: power cord, one RCA input, and everything else inside a 3D-printed box.

## Goals

- All electronics inside each speaker, including the power supply. Each speaker needs only a power cord and one RCA cable.
- Analog input, so the speakers work with a record player as well as a computer.
- DSP crossover, EQ, and level control via WeebLabs DSPi on a Raspberry Pi Pico 2.
- Enclosure printed on a Bambu Lab X1C (256 × 256 × 256 mm build volume) as a single piece, with no split parts.
- Lowest practical cost. This is a learning build, so the goal is to see what can be done.

## Enclosure

- **Print limits:** Keep the longest side at or below about 230 mm, leaving margin for brims and warping. The Micro-C envelope (262 mm long) no longer applies because it won't fit the X1C.
- **Current size:** 130 wide × 185 deep × 230 mm tall outside, about 5.1 × 7.3 × 9.1 inches (fourth layout, 2026-12-26). Allow about 50 mm behind it for plugs and airflow. Earlier sizes no longer apply.
- **Walls:** Printed plastic, sized in the 3D model. The earlier 1/2-inch (12.7 mm) wall target was for wood and is no longer used.
- **Type:** Ported front box with a vented electronics space behind it (decided 2026-12-25). See "Enclosure direction" below. It was sealed until then.
- **Volume:** About 1.89 L net for the woofer, from the 3D model.
- **Stiffness:** Printed plastic rings more than MDF. Use ribs and damping material to keep resonance down.

## Signal chain (per speaker)

1. RCA input into a PCM1808 stereo ADC (one per speaker).
2. Pico 2 running DSPi: matrix mixing, PEQ, crossover, delay, output gain.
3. Stereo I2S DAC (PCM5102 class), one channel per driver.
4. TPA3116D2 class D amplifier (2 × 50 W board), one channel per driver, 26 dB gain.
5. Mean Well IRM-60-15ST screw-terminal Class II power supply (15 V, 4 A, 60 W, single output).

The PSU is Class II (no FG pin), so it needs no earth bond to the enclosure. The panel inlet's earth terminal is not used by the PSU. Signal ground stays separate. Earlier choices were the EPS-65-24-C and then the 24 V IRM-60-24ST. See "Supply voltage" below for why it is now 15 V.

## Drivers

| Role | Part | Key specs | Price |
|---|---|---|---|
| Woofer | Peerless SLS-85S25CP04-04 (3.5" paper cone) | Fs 72.6 Hz, Qts 0.35, Vas 1.39 L, Xmax 4.5 mm, 83.3 dB at 1 W / 1 m, 86.0 dB at 2.83 V, 30 W RMS | $21.00 |
| Tweeter | Peerless by Tymphany XT25SC40-04 (1" ring radiator, faceplate-free) | Fs 1,018 Hz (±15%), Qts 0.63, Re 3.22 Ω, Zmin 3.79 Ω, Le 0.01 mH, Sd 8 cm², Xmax 0.1 mm, 91.1 dB at 2.83 V, 87.9 dB at 1 W / 1 m, 100 W rated noise power. Front about Ø44 mm, body about 20.8 mm behind the mounting face, about 32.6 mm overall including the phase plug (read from a small drawing, confirm on the part). | $18.00 |

The tweeter is locked in for a baffle-mounted waveguide. It ships without a faceplate for custom mounting. Its "central waveguide" is the bullet-shaped phase plug in the middle of the ring diaphragm, not an outer flare, so the whole waveguide is still ours to design; the throat must clear the phase plug. The Voz Pacifica build (a4eaudio.com) uses this tweeter in a Visaton WG 148 R waveguide, which shows the approach works. Xmax is tiny (0.1 mm, normal for ring radiators), so keep the crossover at about 3 kHz and don't go much below 2.5 kHz. The tweeter is about 5 dB more sensitive than the woofer, so attenuate it in DSPi. At 91 dB, amp hiss may be audible near-field; lower the TPA3116D2 gain setting if so.

**Crossover:** 4th-order Linkwitz-Riley at about 2.5 to 3 kHz, set in DSPi. Start at 3 kHz (about 3× the tweeter's Fs). The 3.5" woofer will be near its limit at 2.5 kHz, and the tweeter's tiny Xmax sets a floor around 2.5 kHz.

**Previously considered:**
- Dayton ND91-4 (3.5" full-range, $27.98): Very close on paper to the Peerless, but about $7 more per speaker. Replaced by the Peerless.
- MAC-04 (4" midrange): Dropped for the 3.5" ND91-4. Its official datasheet was not accessible, and its Xmax (3 mm, from the overhang figure) was lower than the ND91-4's 4.6 mm.
- SB12NRXF25-4 (4"): Discontinued from the standard range (OEM only, MOQ 100).
- Tang Band W4-1720 (4"), Dayton SIG120-4 (4"), SB12PACR25-4 (4"): Viable, but larger than the reference box.
- Dayton ND25FN-4 (1" silk dome, $11): The previous choice. Replaced by the XT25SC40-04 because it went out of stock for a long time. The XT25 also has a lower Fs (1,018 vs 1,350 Hz) and far higher power handling (100 W vs 20 W), at $7 more per speaker.
- Dayton TD25F-4 (1" tweeter, about $23): Replaced by the ND25FA-4 at lower cost.
- ND20FB-4 (¾" tweeter, about $14): Usable, but its Fs (1.7 to 2.1 kHz) and lower power rating made the ND25FA-4 the better fit.

## Cost (per speaker, estimate)

| Item | Cost |
|---|---|
| Woofer, Peerless SLS-85S25CP04-04 | $21.00 |
| Tweeter, XT25SC40-04 | $18.00 |
| Electronics (ADC, Pico 2, DAC, amp, PSU) | ~$52 |
| Filament and misc. hardware (IEC inlet, RCA jack, wire, fasteners, damping) | ~$20–35 |
| **Total** | **~$111–126** |

For the pair: roughly $222 to $252 before shipping and tax. The tweeter switch to the XT25SC40-04 added $7 per speaker. An earlier version of this table counted the MAC-04 woofer twice, so the total was overstated by about $20 per speaker. This corrects it. The filament and misc. line is an estimate.

## Measurement gear

- **Calibrated measurement mic:** miniDSP UMIK-1, about $140 from Parts Express with free shipping (before a 15% coupon). miniDSP lists it at $79, but shipping (about $30) and a tariff (about $20) bring the direct price to about the same. Each unit has its own calibration file, downloaded by serial number; use the 0-degree file. Purchased; calibration files are in `measurements/umik-1/`. Thread is 3/8"-16 for a standard mic stand.
- **3.5 mm to RCA cable:** carries REW's test signals from the computer's headphone or line output to the speaker's RCA input.
- **USB audio interface (optional, buy later if needed):** 2 in / 2 out, such as the Behringer UMC202HD (roughly $50 to $70). Not needed to start, because the UMIK-1 is a USB mic. It adds a loopback timing reference for accurate tweeter-to-woofer delay, impedance measurements (with a resistor jig), and direct DAC or amp measurements. Without it, use REW's acoustic timing reference with the second speaker as the reference.
- **REW (Room EQ Wizard):** free. Frequency response, impedance, distortion, and gating.
- **Multimeter:** for resistance and wiring checks.
- **Mic stand and tape measure:** for consistent 1 m on-axis placement.
- **WinISD:** free, for box modeling.
- **Thiele-Small measurement:** not essential. REW doesn't extract Thiele-Small parameters directly, and the manufacturer values are close enough for this design.

Prices are rough. Verify before purchase.

## Fallback: one Pico runs both speakers

Use this only if the PCM1808 capacitor removal fails, or for a quick proof of concept. The main plan is still one full set of electronics per speaker.

- **Input:** USB from a computer, which is DSPi's default input. It must be a computer or other USB host. A USB DAC won't work, because it and the Pico are both USB devices. DSPi also accepts S/PDIF from a TV or streamer through an optical receiver part or a suitable receiver circuit (3.3 V output only).
- **Why one Pico:** with a Pico in each speaker, a computer sees two separate sound cards, which takes extra software for stereo and can drift out of sync.
- **Outputs:** set slots 0 and 1 both to I2S, and enable outputs 3 and 4 (off by default).

| DSPi output | DAC | Drives |
|---|---|---|
| Out 1 and 2 (slot 0, GPIO 6) | DAC 1 | Left woofer, left tweeter |
| Out 3 and 4 (slot 1, GPIO 7) | DAC 2 | Right woofer, right tweeter |

- Both DACs share BCK (GPIO 14) and LRCLK (GPIO 15). Keep the Pico and both DACs together, and run a shielded two-channel line-level cable to the second speaker's amp. Don't run the I2S wires between speakers.
- **Routing:** left input to Out 1 and 2, right input to Out 3 and 4, with a crossover on each pair.
- **Record player:** each PCM1808 board is stereo, so this layout needs only one working ADC for both speakers, fed from a phono preamp. If both boards fail, buy one replacement instead of two (see `parts-list.md`).
- **Trade-off:** the speakers are no longer independent, because of the cable between them.
- The tweeter protection capacitors and the rest of stage C in `bench-bring-up.md` still apply.

Not tested yet.

## Status (2026-12-26)

- **In hand:** drivers, amps, Pico 2s, DACs, ADCs, 5 V converters, mains inlets with fuse drawers, and fuses.
- **Ordered:** 15 V supplies, heat switches, RCA jacks, all screws and inserts, filament (PC FR and PETG) and glue, jumper wires, and solder, flux and solder boards (due about 2026-12-30).
- **Still to get:** push-on connectors (hardware store), signal wire (an old audio cable will do). Screw terminals are ordered. See `parts-list.md`.
- **Electronics:** both Pico 2 boards run DSPi v1.1.6, with output slot 0 set to I2S and saved to a preset (board 1's ID is 7CF5702A). The Pico and DAC boards came with loose header pins, so those must be soldered first.
- **Box:** five of the eight fit tests have passed (port, tweeter, woofer, inlet, ADC).

**Next steps:** measure the solder boards' mounting holes and finish the tray, solder the header pins on one DAC and one Pico, then wire the first DAC (`bench-bring-up.md`, stage A, step 3).

- **PCM1808 boards need rework.** DSPi's wiring diagram shows this same purple module and calls out a known flaw: the two ceramic input capacitors cut everything above about 200 Hz and should be removed.
- DSPi supports this board directly, so no separate receiver program is needed.
- The box has a third 3D layout, and most of its fit tests have passed (see `fit-tests/`). The waveguide is an untuned first shape. WinISD has not been run. No acoustic measurements yet.
- **Corrected 2026-12-25:** the "−3 dB about 101 Hz" given here before was the box resonance (fc), not the −3 dB point. Hand calculation: at 1.5 L, Qtc 0.49, fc 101 Hz, −3 dB about 163 Hz. At 2.8 L (an earlier sealed layout), Qtc 0.43, fc 89 Hz, −3 dB about 171 Hz. Box volume barely moves it, so deeper bass needs DSPi EQ (at the cost of headroom) or a subwoofer. That is why the box is now ported.

## Supply voltage: 15 V (changed 2026-12-25)

The PSU is now the **Mean Well IRM-60-15ST** (15 V, 4 A), one per speaker. The two 24 V units were returned. Same case, mounting and wiring as the 24 V version, so the box doesn't change.

- **Why:** it puts the amp in its recommended 12 to 19 V range, cuts the worst-case heat, and limits the woofer to about 25 W into 4 Ω in hardware, below its 30 W rating. It costs about 1 dB of maximum output (hand calculation).
- The TSR 3-2450N converter accepts 15 V.
- Order the **ST** version only. The plain IRM-60-15 has bare pins for a circuit board.
- **Before connecting the amp,** measure the output with nothing attached. It should read about 14.6 to 15.4 V.
- Older notes that say 24 V or "+24 V wire" mean this supply's output.

## Enclosure direction: ported front box, vented rear (decided 2026-12-25)

Replaces the earlier sealed-only decision, which was made with a different woofer.

- **Front:** an airtight box for the woofer and waveguide, closed by an inner wall, with a folded slot port opening below the woofer.
- **Rear:** the electronics mount to the inner wall, behind a vented back cover. The mains cover stays.
- **Port as drawn:** two slots, 36 × 7 mm each, side by side below the woofer; effective length about 166 mm, folded along the floor and up the inner wall. Calculated tuning about 69 Hz with 1.89 L net. Block print supports inside the port, because they couldn't be removed.

| Simulated, about 1.8 L, before EQ | Sealed | Ported |
|---|---|---|
| −3 dB | about 160 Hz | about 62 Hz |
| Output limit at 80 Hz (Xmax or 30 W) | about 87 dB | about 96 to 99 dB |

- DSPi needs a high-pass at about 50 Hz, because the cone unloads below the tuning.
- Port air noise is possible on loud, deep bass (estimated peak air speed about 40 to 55 m/s at the limit).
- Plugging the slot with foam makes it sealed again, for comparison.

Simple lumped simulation from the datasheet values, not WinISD and not measured.

## Safety check of the box, first version (2026-12-25)

Found by review and hand estimates. Nothing has been built or tested, and the check can miss things. Items 1 to 3 went into the second version of the model the same day (M3 screws in metal inserts; a holder for a 70 °C thermal switch, which still has to be bought; V0 PETG for every printed part, since changed: see "Print materials"). With the vented rear, the estimated air rise is about 12, 24 and 33 °C at 8, 20 and 30 W.

1. **Mains cover screws don't grip.** The holes are 2.6 mm for 2.5 mm screws. Change to bosses with M3 inserts, or thread-forming holes.
2. **Heat in the sealed plastic box is limited only by software.** Estimated air rise: about 15 °C at 8 W of heat inside, 35 to 40 °C at 20 W, 55 to 60 °C at 30 W. PETG softens at roughly 70 to 80 °C. Add a 70 °C normally closed thermal cutoff (24 V DC, 5 A or more) in the +24 V wire near the amp heatsink, and run a supervised soak test with a temperature probe. The 15 V supply would also cut the heat.
3. **Only the back panel and mains cover are flame-retardant.** Print the tray and shell in V0 PETG too, drop the PA12 alternative, and never use PLA. Keep polyfill away from the amp, supply and mains.
4. PSU mounting screws: M3 × 12. An M3 × 16 would come out through the back.
5. Mains procedure must cover: fuse and switch in the live wire, every tab insulated, cover fitted before first power, unplug before opening. Have someone qualified check the wiring before it is first plugged in.

## Safety check of the ported, vented box (third version, 2026-12-25)

From the model, datasheets and hand estimates. Nothing has been built or tested, and the check can miss things. It found no hazard that a good shop-bought speaker wouldn't have, **provided every instruction here is followed.** Points 2, 3 and 5 were added to the model later the same day. They have not been printed or tested:

1. **The 70 °C thermal switch is essential, not optional.** With the vents blocked, the air inside is estimated to reach about 80 °C, where PETG softens. **Chosen: Cantherm CS707025Y** (normally closed, 70 °C ±5 °C, 10 A at 24 V DC).
2. **The PSU can be mounted upside down,** which would leave its mains terminals outside the cover. The inner wall is now marked "AC END DOWN".
3. **A gap of about 1.2 mm (up to about 3 mm with tolerances)** between the mains cover and the PSU case could let in a loose wire end. The cover now has an overlapping lip. Tie the supply's output wires away from it.
4. **Woofer power.** Resolved 2026-12-25 by switching to the 15 V supply, which limits it to about 25 W in hardware. Keep a DSPi limit as well.
5. **The inlet has three pins but no earth connection.** The back now carries a label saying so. Never attach metal parts to the mains side.

Before first power: fit the thermal switch, fit the inlet's fuse drawer with its 2 A slow-blow fuse, write and follow the mains procedure, and have someone qualified check the wiring.

## USB port on the back (decided 2026-12-26)

A USB-C port near the top of the back cover reaches the Pico, so DSPi settings can be changed with the cover on.

- A 7 inch USB-C female to micro-USB male data cable. Its head slides into a pocket in the back cover, and a small printed plate with two M3 × 10 screws holds it. No glue: super glue can crack polycarbonate.
- **The back is 15 mm deeper for this** (170 to 185 mm). The third layout left almost no room behind the Pico for a USB plug, or for jumper wires on the ADC and DAC pins.
- The Pico sits low on its solder board, so the cable has room to bend above it.
- Use a USB-A to USB-C cable to the computer. Unplug USB for normal listening, because a computer connected by both USB and RCA can cause hum. Connect one speaker at a time.
- The USB and internal supplies meet through the Schottky diode (see `bench-bring-up.md`, stage C, item 5).
- A firmware update may still need the Pico's BOOTSEL button, so the cover would come off for that.
- The pocket's size is a guess until the cable is measured.

## Print materials (decided 2026-12-26)

- **Mains cover, inner wall, vented back cover, tray:** Bambu PC FR, tested to UL 94 V-0.
- **Front box, tweeter clamp ring, USB clamp plate:** ordinary PETG.

**Why V-0 at all:** it is about fire, not everyday heat. A loose mains connection or a failed part can get far hotter than the air inside, and V-0 plastic is meant to put itself out. PC FR also softens at a higher temperature than PETG (about 114 °C, against roughly 70 to 80 °C).

**Why not the front box:** the earlier advice to use V-0 everywhere dates from the first layout, where the electronics shared the box with the drivers. Now they are all behind the inner wall, which is meant to be the barrier. The front box itself can burn, so point this out to whoever checks the wiring.

Repeat the inlet, heat switch, RCA and ADC fit tests in PC FR before printing the big parts, because the fit may differ from PETG.

## Open items, in order

1. Bench bring-up of one speaker's electronics (`bench-bring-up.md`, stages 0, A, B), then the second set.
2. Buy the missing small parts (see `parts-list.md`, "Missing parts" and "Fasteners").
3. Part dimensions are collected in `part-dimensions.md`. Fit tests for the port, tweeter, woofer, inlet and ADC passed 2026-12-26. Still to do: check the heat switch and RCA pieces in `fit-tests/`, and measure the solder boards' mounting holes and the USB cable's head. The tray's ADC and DAC posts now match the real boards.
4. Box layout, fourth version (2026-12-26): ported, 130 wide × 185 deep × 230 tall outside, about 1.89 L net for the woofer, inner wall carrying the electronics, vented back cover. 3D model: [Studio monitor box](https://claude.ai/artifact/WaCVZmMSg1CFnqCbrsm8kR) (private to Cory), with a draft STEP copy in `box-model/`. The waveguide in it is a first shape, not tuned. **Don't print the whole box yet.** The heat switch mounts by its ring on two posts above the amp (two M3 × 8 screws), and the back cover fits the Switchcraft 3501FPX. Eight fit-test prints are in `fit-tests/`, with results.
5. WinISD run at the new volume.
6. Waveguide design: throat matched to the ring diaphragm and clear of the phase plug, about 110 mm mouth, and a mounting method. The generator in `floorstanding-tower/cad/waveguide_gen.py` is a starting point.
7. Enclosure CAD: airtight front box (gasket on the inner wall, sealed speaker-wire hole), vented rear cover, 1.5 mm panel for the inlet, enclosed mains wiring. Flame-retardant PC for the parts around the electronics, ordinary PETG for the front box (see "Print materials"). PLA softens at about 60 °C, so never use it.
8. Amp stage, tweeter protection, gain setting and mains wiring (`bench-bring-up.md`, stage C).
9. Measurements: driver responses in the box, crossover, delay, level match.

## Sources

- Peerless SLS-85S25CP04-04: Tymphany driver spec sheet (attached PDF, rev 1, 2017), Parts Express (price, $21 from user).
- ND91-4: loudspeakerdatabase.com listing and Parts Express (price).
- XT25SC40-04: Tymphany driver spec sheet (attached PDF, rev 1, 2017-03-03), Parts Express (price, $18 from user). Voz Pacifica design, a4eaudio.com (waveguide use reference).
- Passive Aggressive Mini kit (box size reference): Parts Express.
- TPA3116D2 board: Parts Express (price).
- PCM5102 DAC: Adafruit (price).
- Raspberry Pi Pico 2: Core Electronics (price).
- PCM1808 board: Fruugo (price, currency not confirmed).
- Mean Well IRM-60-15ST: Mean Well IRM-60 spec sheet (attached PDF, 2025-11-21), Digi-Key 1866-3066-ND ($17.30, from user).
- Bambu Lab X1C build volume: MakeItLabs wiki (256 × 256 × 256 mm).
- DSP: WeebLabs DSPi (github.com/WeebLabs/DSPi).

Hand calculations are estimates. Confirm them in WinISD and by measurement before building.
