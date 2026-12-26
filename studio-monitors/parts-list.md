# Parts List: Studio Monitors (pair)

Quantities are for the pair (two speakers) unless noted. Prices are from the checks noted below and change often, so confirm before ordering. "Verify" means the item hasn't been fully checked yet.

Main parts were received by 2026-12-23. The 24 V supplies were then returned. As of 2026-12-26 these are ordered: 15 V supplies, thermal switches, RCA jacks, all screws and inserts, filament and glue. Push-on connectors are to come from a hardware store. Screw terminals are ordered and header strips are in hand. **Still to get: signal wire** (an old audio cable will do). Cory thinks he already has the mains wire, terminals, heat shrink, cords and tools; check before stage C. Status notes below date from ordering.

Status key: **Chosen** = decided, **Verify** = needs a check before ordering.

## Drivers and audio electronics

| Item | Qty | Price (approx.) | Where | Status |
|---|---|---|---|---|
| Peerless SLS-85S25CP04-04 woofer (3.5", 4 Ω) | 2 | $21.00 each | [Parts Express](https://www.parts-express.com/Peerless-SLS-85S25CP04-04-3-1-4-Paper-Cone-Woofer-4-Ohm-264-1600?quantity=1)  | Chosen. Datasheet on file. |
| Peerless by Tymphany XT25SC40-04 tweeter (1" ring radiator, faceplate-free, 4 Ω) | 2 | $18.00 each | [Parts Express 264-1642](https://www.parts-express.com/Peerless-XT25SC40-04-1-Ring-Radiator-XT-Tweeter-4-Ohm-264-1642?quantity=1) | Chosen. Spec sheet on file. Replaced the ND25FN-4 (out of stock). |
| PCM1808 ADC module | 2 | Not verified | Amazon listing (link not saved) | Remove two capacitors before use (see `bench-bring-up.md`) |
| Raspberry Pi Pico 2 | 2 | ~$5 each | Not verified | Verify |
| PCM5102 I2S DAC breakout (Adafruit 6250 listing) | 2 | $4.95 each | [Adafruit](https://www.adafruit.com/product/6250) | Chosen |
| TPA3116D2 stereo amp board (2 × 50 W) | 2 | $13.98 each | [Parts Express](https://parts-express.com/TPA3116D2-2x50W-Class-D-Stereo-Amplifier-Board-with-Volume-Control-320-699)  | Chosen |

## Power

| Item | Qty | Price (approx.) | Where | Status |
|---|---|---|---|---|
| Mean Well IRM-60-15ST PSU (15 V, 4 A, 60 W, screw terminals, Class II) | 2 | $17.30 each | Digi-Key 1866-3066-ND | Ordered. Replaces the IRM-60-24ST (returned). Must be the **ST** version. |
| Traco Power TSR 3-2450N, buck module, 15 V to 5 V here (3 A) | 2 | $12.53 each (CAD, Digi-Key Canada) | [Digi-Key (Canada)](https://www.digikey.ca/en/products/detail/traco-power/TSR-3-2450N/25903120) | Chosen. Check the US Digi-Key page for USD pricing. |
| Panel-mount IEC C14 inlet with switch and fuse holder, 1 to 2 mm panel (Qualtek/Mean Well 723W-BEL3BR51A) | 2 | Not checked | Digi-Key: search "723W-BEL3BR51A" | Chosen. Unchanged by the PSU switch: the speaker still needs a mains inlet, switch, and fuse holder. Datasheet on file. In hand. Fuse drawer found and fit test passed 2026-12-26. Both inlets have a drawer. |
| Bel Fuse 5HT 2-R, 2 A slow-blow, 5×20 mm, 250 V | 4 | Not checked | [Digi-Key 5923-5HT2-R-ND](https://www.digikey.com/en/products/detail/bel-fuse-inc/5ht-2-r/1008982) | In hand. Two per speaker. Check the marking: 2 A, 250 V, T (slow-blow). |
| IEC C14 power cord (US, 3-prong) | 2 | Not checked | Digi-Key or local | Verify. The IRM-60 is Class II, so the cord's earth pin is not used by the PSU. A 3-prong cord is still the normal choice. |

## Wiring and connectors

| Item | Qty | Notes | Status |
|---|---|---|---|
| 18 AWG stranded wire, red, black, and green | 1 roll each | Mains live and neutral (inlet to PSU), 15 V and ground runs. Mains wire must be rated for at least 300 V. Green is only needed if you bond the inlet's earth terminal to something. | Verify |
| Ring or spade terminals for the IRM-60 screw terminals, sized for 18 AWG, with insulating sleeves | 1 kit | Mains L and N into the PSU, DC +15 V and −V out. | Verify |
| Switchcraft 3501FPX RCA jack, front panel mount | 2 | One per speaker. [Digi-Key SC1319-ND](https://www.digikey.com/en/products/detail/switchcraft-inc/3501FPX/1217818), about $3.47 each. 7.14 mm (0.281") hole, hex nut included, solder terminals. Its sleeve touches the panel, which is fine in a plastic box. | Ordered |
| Driver gasket tape (thin foam) | 1 roll | Seals the woofer and tweeter to the printed baffle so the front box doesn't leak anywhere but the port. | Have it already |
| Shielded signal cable | about 1 m | RCA jack to ADC, DAC to amp. An old RCA or 3.5 mm audio cable cut to length works. | Still to buy or find |
| Speaker connections | n/a | Solder the wires to the woofer and tweeter tabs. The woofer's tabs are 0.5 mm thick, so the inlet's 0.187" push-ons are too loose. | Decided |
| 2.54 mm headers (female and male) | 1 set | Pico and boards | Verify |
| Dupont jumper wires (female-to-female) | 1 pack | Testing I2S connections | Verify |
| Heat shrink tubing | 1 assortment | All crimped joints | Verify |

## Not on Digi-Key, or needs a local source

- Polyfill or fiberfill (damping): only if secured behind the woofer, away from the amp, supply and mains cover
- Insulating sheet (Mylar or similar) under the PSU, only if the mounting surface is conductive
- 3D printing filament, decided 2026-12-26 (weights are estimates from the 3D model, before waste):
  - **[Bambu PC FR](https://us.store.bambulab.com/products/pc-fr), two 1 kg rolls, ordered 2026-12-26 at $32.99 each (on sale, usually $54.99):** mains cover, inner wall, vented back cover and tray. About 505 g per speaker, 1.01 kg for the pair since the back got deeper, so the second roll is needed, with plenty to spare. Tested to UL 94 V-0. Dry it at 80 °C for 8 h, and use liquid glue on the plate.
  - **Ordinary PETG, two 1 kg rolls needed for the pair (ordered 2026-12-26):** front box and tweeter clamp ring. About 550 g per speaker, 1.1 kg for the pair.
  - Never PLA. The mains cover must always be V-0.
  - One-material alternative: Prusament PETG V0, three rolls.
- Cable gland or strain relief for the mains cable, optional

## Measurement gear (one-time)

| Item | Price (approx.) | Notes |
|---|---|---|
| miniDSP UMIK-1 calibrated measurement mic | About $140 at Parts Express (free shipping, 15% coupon) | Bought. Calibration files are in `measurements/umik-1/`. |
| 3.5 mm to RCA cable | Local | Computer output to the speaker's RCA input for REW sweeps |
| USB audio interface, 2-in / 2-out (Behringer UMC202HD) | $50 to $70 | Optional, buy later if needed. Adds a loopback timing reference, impedance measurements, and direct electronics measurements. |
| Multimeter | ~$20 | Resistance and voltage |
| Mic stand and tape measure | Local | |
| REW and WinISD | Free | Software |

## Missing parts (found in the 2026-12-23 review)

| Item | Qty | Why |
|---|---|---|
| 47 µF film or non-polar capacitor, 50 V or higher | 2 | Series protection for each tweeter. **Bought:** 47 µF 100 V bipolar, pack of 2. Don't use ordinary polarized electrolytics. |
| Schottky diode, 1N5817 or similar | 2, plus spares | Lets the internal 5 V and USB both power the Pico safely. **Bought:** 1N5817. Use only on the 5 V line (20 V rating). |
| Solderable breadboards | 2 large, 2 mini | Large: Pico and signal wiring. Mini: 15 V to 5 V converter, diode, terminals. **Bought:** EPLZON pack of 5 large and 2 mini, due about 2026-12-30. |
| Screw terminals, 2-pin | 6, plus spares | Two on each converter board, one on each Pico board. Ordered: pack of 20, 5.0 mm spacing, 10 A. Low voltage only, not mains. |
| Female header strips, 2.54 mm, single row, 20-pin | 4, plus spares | Sockets for the two Picos. A 1x40 strip can be cut, losing one position. Strips in hand; check they include 20-pin female ones. |
| Male header strips, 2.54 mm, 1x40 | 2 or 3 | Pins on the Pico boards for the jumper wires to the ADC and DAC. In hand. |
| Cantherm CS707025Y thermal switch (normally closed, 70 °C, 10 A at 24 V DC) | 2 | [Digi-Key 317-1523-ND](https://www.digikey.com/en/products/detail/cantherm/CS707025Y/2195537), $5.38 each, ordered. In the PSU's + output wire, above the amp heatsink. Not the CS707015Y, which is normally open. |
| Insulated female push-on connectors, 18 AWG | 10 of 0.250", 25 of 0.187" | 0.250" for the thermal switch: TE 2-520184-2, Digi-Key A27817-ND. From a hardware store, look for fully insulated female, 22-18 AWG, rated at least 300 V. 0.187" for the inlet: TE 2-520194-2, A27806-ND, for 0.8 mm thick tabs (inlet tabs measured 0.83 mm, so these fit). The woofer's tabs are 0.5 mm, so the 0.8 mm type is too loose there. |
| USB-C female to micro-USB male **data** cable, about 7 inches | 2 | Port on the back cover, to the Pico. Chosen: Veeloon 2-pack, about $7.99 on Amazon. Alternative: Adafruit 4056, with screw ears. |
| Heat-set inserts and screws | see "Fasteners" below | Enclosure. Ordered 2026-12-26. |
| Resistors for an input divider | optional | Only if a source puts out 2 V RMS at full level |

## Fasteners

Counted from the 3D model, 2026-12-26. The solder boards' screws are not included yet: their holes will be measured when they arrive. Add spares.

| Item | Per speaker | Pair | Where |
|---|---|---|---|
| M3 heat-set insert, 5.7 long, about 4.6 outside (for a 4.0 mm hole) | 30 | 60 | Inner wall 10, clamp ring 4, mains cover 4, supply 4, back cover 4, tray 4 |
| M4 heat-set insert, about 8 long, about 6.1 to 6.3 outside (for a 5.6 mm hole) | 6 | 12 | Woofer |
| M3 × 12 | 14 | 28 | Inner wall 10, supply 4. Never longer in the supply. |
| M3 × 10 | 14 | 28 | Clamp ring 4, mains cover 4, back cover 4, USB clamp plate 2 (straight into plastic) |
| M3 × 8 | 6 | 12 | Tray 4, heat switch 2 (straight into plastic) |
| M3 × 6 | 4 | 8 | ADC board, straight into plastic |
| M4 × 12 | 6 | 12 | Woofer |
| M2 × 8 | 4 | 8 | Amp board, straight into plastic (M2 × 6 is the shortest to use). Changed from M2.5 on 2026-12-26. |
| M2 washer, nylon | 4 | 8 | Under the amp screws: the board's holes are 2.8 mm |
| M2 × 6 | 4 | 8 | DAC board, straight into plastic. M2 × 4 also works. |
| M3 washer | 26 | 52 | Under heads that press on plastic, if using cap head screws |

Pan, button or cap head, not countersunk. Cap heads were checked in the model and clear everything.

## Fallback ADC boards (only if the PCM1808 capacitor removal fails)

Checked 2026-12-23. Neither has been tested with DSPi, which only documents wiring for the PCM1808. Buy one and test it before buying the second.

| Option | Price seen | For | Watch out for |
|---|---|---|---|
| **1st choice: [Digilent Pmod I2S2](https://digilent.com/reference/pmod/pmodi2s2/start)** (part 410-379; CS5343 ADC plus CS4344 DAC) | £24.20 before tax at RS UK. US price not checked. | Well documented ([manual](https://reference.digilentinc.com/pmod/pmodi2s2/reference-manual)). Runs on 3.3 V. Jumper JP1 set to SLV gives slave mode. 3.5 mm jacks. | Costs more. Check its maximum input level. |
| **2nd choice: WM8782S I2S ADC board** ([eBay example](https://www.ebay.com/itm/167527370256), also on Amazon) | $20.25 | DIP switch sets slave mode, no soldering. 3.5 mm or RCA input. | Must run from DSPi's master clock: move the jumper that disconnects its own crystal. [One builder](https://electro-dan.co.uk/electronics/ADAU1701_ADAU1401_dsp_info.aspx) had clicking until he did. Some listings add 6 dB of gain, so loud sources clip sooner. |

Either board needs: slave mode, standard I2S format, and DSPi's 256× master clock from GPIO 13. Data goes to GPIO 4, BCK to GPIO 14, LRCLK to GPIO 15, all at 3.3 V logic. Avoid other cheap PCM1808 modules unless they're confirmed not to have the same filter flaw.

## Open checks

1. Solder boards: mounting hole spacing and size, on one large and one mini.
2. Confirm the PSU received is the IRM-60-15**ST**.
3. Heat switch and RCA jack: fit tests when they arrive.
4. Bambu order: both rolls of flame-retardant filament should say **PC FR**.

Settled by fit tests on 2026-12-26: woofer cutout and screw holes, tweeter seat, inlet panel, fuse drawer found.
