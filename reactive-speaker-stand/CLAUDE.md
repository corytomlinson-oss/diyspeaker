# CLAUDE.md: reactive-speaker-stand

Context for Claude working in this folder. Read this before making changes.

## What this project is

A pair of DIY speaker stands by Cory with built-in WS2812B LEDs that react to the music. Audio is tapped from the Schiit Saga preamp's RCA output (older version, RCA out only) with RCA Y-adapters, so the lights work for both the WiiM streamer and the turntable (Pro-Ject 2Xperience SB through a Schiit Mani). The power amp is a Hypex NCx252MP. The full design is in README.md.

## Hard constraints (do not change without asking)

- The LED system must not change the audio. No speaker-level taps; tap line level after the preamp only. High-impedance buffer input.
- Stereo: left stand follows the left channel, right stand the right channel.
- All LED electronics inside each stand; each stand gets one RCA cable and one 5 V supply.
- Avoid ground loops: Class II 5 V supply preferred; isolation transformer is the fallback.

## Design decisions

- Buffer: MCP6002 on 3.3 V (replaced the TL072 from the original chat, which can't run on 3.3 V).
- Spectrum: MSGEQ7 on 3.3 V so its output stays inside the ESP32 ADC range.
- Controller: ESP32 DevKitC, FastLED, analog reads on ADC1 pins only.
- Level shift: 74AHCT125 for the 3.3 V to 5 V LED data line.
- LEDs: WS2812B, 60/m, 5 V, frosted acrylic diffuser in a routed channel.

## Working conventions

- Label calculated numbers as estimates or hand calculations unless from a datasheet or measurement.
- Prices are listing prices on the date checked. Re-check before purchase.
- Don't claim parts are in stock without a current source.
- Keep units explicit (V, A, mA, Ω, µF, mm).

## Files

- README.md: design document. Keep it current when decisions change.
- parts-list.md: purchase list with sources and status.
- CLAUDE.md: this file.

Add firmware, schematics, and test logs as separate files in this folder.
