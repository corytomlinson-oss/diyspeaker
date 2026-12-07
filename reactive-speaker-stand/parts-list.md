# Parts List: Music-Reactive Speaker Stands (pair)

Quantities are for the pair (two stands) unless noted. Prices are from listings checked on 2026-12-06 where a source is given, otherwise rough estimates. Prices and stock change often, so confirm before ordering.

Status key: **Chosen** = decided, **Verify** = needs a check before ordering, **Optional** = nice to have.

## Audio tap and cabling

| Item | Qty | Price (approx.) | Where | Status |
|---|---|---|---|---|
| RCA Y-adapter, 1 male to 2 female | 2 | ~$5–8 for a pair | Amazon, Monoprice, Parts Express | Chosen. One per Saga output channel. |
| Single-channel shielded RCA cable, length to reach each stand | 2 | ~$8–15 each | Monoprice or similar | Verify the length after placing the stands. |
| Panel-mount RCA jack (female, isolated from the panel) | 2 | ~$2 each | Amazon or Parts Express | Chosen |
| 1:1 audio isolation transformer, 600 Ω : 600 Ω | 2 | ~$2–5 each | Amazon or AliExpress | Optional. Only if the hum test fails. |

## Buffer and spectrum analyzer (per stand × 2)

| Item | Qty | Price (approx.) | Where | Status |
|---|---|---|---|---|
| MCP6002 dual rail-to-rail op-amp, DIP-8 | 2 (+1 spare) | ~$0.40 each | Digi-Key, Mouser | Chosen. Replaces the TL072 from the earlier chat (TL072 won't run on 3.3 V). |
| MSGEQ7 7-band graphic EQ IC, DIP-8 | 2 (+1 spare) | $5.75 each | [SparkFun COM-10468](https://www.sparkfun.com/graphic-equalizer-display-filter-msgeq7.html) (in stock on 2026-12-06) | Chosen |
| DIP-8 sockets | 4 | ~$0.20 each | Digi-Key, Amazon | Chosen. Socket both chips. |
| 10 kΩ trim pot (sensitivity) | 2 | ~$0.50 each | Digi-Key, Amazon | Chosen |
| 1 µF film cap (input coupling) | 2 | ~$0.50 each | Digi-Key | Chosen |
| 10 nF film or C0G ceramic (MSGEQ7 input) | 2 | ~$0.20 each | Digi-Key | Chosen |
| 100 nF ceramic (decoupling and MSGEQ7 CG pin) | 10 | ~$0.10 each | Digi-Key | Chosen. Buy a strip. |
| 33 pF C0G ceramic (MSGEQ7 clock) | 2 | ~$0.10 each | Digi-Key | Chosen |
| Resistors, 1/4 W: 1 kΩ, 22 kΩ, 200 kΩ, 470 kΩ (×2 per stand), 330 Ω | 1 kit | ~$10 for an assortment | Amazon resistor kit | Chosen. Confirm the kit has 200 kΩ and 470 kΩ. |
| Perfboard or protoboard, about 5 × 7 cm | 2 (+1 spare) | ~$5 for a pack | Amazon | Chosen |

## Controller and LED drive (per stand × 2)

| Item | Qty | Price (approx.) | Where | Status |
|---|---|---|---|---|
| ESP32 DevKitC, WROOM-32E module | 2 (+1 spare) | ~$10–12 each (Espressif board), ~$6–8 each for clone multipacks | [Digi-Key ESP32-DEVKITC-32E](https://www.digikey.cn/en/products/detail/espressif-systems/ESP32-DEVKITC-32E/12091810), or Amazon multipacks | Verify the price. A clone board is fine; check that GPIO 16, 25, 26, and 34 are broken out. |
| 74AHCT125 quad level shifter, DIP-14 | 2 (+1 spare) | $1.50 each | [Adafruit 1787](https://www.adafruit.com/products/1787) (out of stock on 2026-12-06), or Digi-Key / Mouser (SN74AHCT125N) | Verify stock. Any 74AHCT125 or 74HCT125 in DIP-14 works. |
| DIP-14 socket | 2 | ~$0.20 each | Digi-Key, Amazon | Chosen |
| 2.54 mm female headers (to socket the ESP32) | 1 set | ~$5 | Amazon | Chosen |

## LEDs and diffuser

| Item | Qty | Price (approx.) | Where | Status |
|---|---|---|---|---|
| WS2812B strip, 5 V, 60 LEDs/m, IP30, black or white PCB | 1 × 5 m reel (covers both stands up to 2.5 m each) | ~$20–30 | BTF-Lighting via [Newegg](https://www.newegg.com/btf-lighting-ws2812b5m60lb30e/p/35B-00G3-00001) or Amazon | Verify the length needed per stand. Buy 1 m reels instead if each stand needs under 1 m. |
| Frosted or opal acrylic (or polycarbonate) strip, 2 to 3 mm thick, cut to the channel width | Length to match | ~$10–20 | Local plastics shop, Amazon, or TAP Plastics | Verify. Test-diffuse a piece over the strip before routing the rabbet. |
| 3-pin JST-SM pigtails (strip connectors) | 1 pack | ~$8 | Amazon | Optional. Lets the strip unplug from the electronics bay. |

## Power (per stand × 2)

| Item | Qty | Price (approx.) | Where | Status |
|---|---|---|---|---|
| 5 V 6 A desktop adapter, 2.1 × 5.5 mm plug, Class II preferred | 2 | $19.40 each (Mean Well GST60A05-P1J) | [Jameco](https://www.jameco.com/z/GST60A05-P1J-MEAN-WELL-5-Volt-6-Amp-30-Watt-3-Wire-Regulated-Switching-Desktop-Power-Adapter-2-1mm-Plug-Level-VI_2224358.html) | Verify. The P1J listing is a 3-wire (C14, likely Class I) version and needs a separate AC cord. Look for a 2-prong / Class II variant, or measure DC-negative-to-earth continuity before using it. See Grounding in README.md. |
| IEC C13 power cord (only if the adapter has a C14 inlet) | 2 | ~$5 each | Local or Amazon | Verify |
| Panel-mount DC barrel jack, 2.1 × 5.5 mm, rated 5 A or more | 2 | ~$2 each | Amazon or Digi-Key | Chosen |
| 1,000 µF electrolytic, 10 V or higher (strip bulk cap) | 2 | ~$0.50 each | Digi-Key | Chosen |
| Inline blade fuse holder + 5 A fuse | 2 | ~$3 each | Amazon or auto parts store | Optional |

## Wiring and hardware

| Item | Qty | Notes | Status |
|---|---|---|---|
| 18 AWG stranded wire, red and black | 1 roll each | 5 V power to the strip and injection runs | Verify |
| 22 AWG stranded hookup wire, assorted colors | 1 set | Board wiring, LED data | Verify |
| Shielded 24 AWG signal wire | Short length | RCA jack to buffer input inside the stand | Verify |
| Heat shrink tubing | 1 assortment | All splices | Verify |
| M3 standoffs and screws | 1 kit | Mount the board in the electronics bay | Verify |
| Magnets or screws for the removable access panel | As needed | Electronics bay access | Verify |

## Optional extras

| Item | Qty | Notes |
|---|---|---|
| Momentary push button, panel mount | 2 | Cycle LED effects without Wi-Fi |
| Panel-mount USB extension (to the ESP32) | 2 | Reflash without opening the bay. OTA over Wi-Fi is the alternative. |
| Breadboard + jumper wires | 1 set | For the one-channel prototype before building both |

## Tools you may need

- Soldering iron and solder (for the perfboard)
- Multimeter (grounding check, supply voltages)
- Router with a straight bit and rabbet bit (LED channel and diffuser rabbet)
