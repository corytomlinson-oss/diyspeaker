# Bench bring-up: electronics before the box

Goal: get sound through the full digital chain on the bench, in small stages, before any mains wiring, amp, or drivers. Do one speaker's set first, then repeat for the second.

Sources: DSPi README and its PCM1808 wiring diagram (`Images/pcm1808_pico2_i2s_wiring.svg`, checked 2026-12-23), TI PCM1808 datasheet, Adafruit PCM510x guide.

**Rules:** Unplug USB before changing any wire. Stages A and B use USB power only (5 V). No amp, no drivers, no mains.

## Stage 0: remove two capacitors from each PCM1808 board

The purple module has a known design flaw, documented by the DSPi project: the two ceramic input filter capacitors are the wrong value and cut everything above about 200 Hz. DSPi says to remove them.

- **Remove:** the two small tan parts directly below the two `103` resistors, between the resistors and the chip.
- **Leave alone:** both `103` resistors, all five round cans, the three small tan parts on the other side of the chip, and the `101` resistor pack.
- **How (blob method):** put flux on the capacitor. With a wide chisel tip, melt enough solder to cover the whole part, both ends at once. While it's all liquid, wipe the tip sideways and the capacitor comes off with the blob. Keep the blob off the resistor above. Clean up with solder wick, then isopropyl alcohol. Don't pry; that lifts pads.
- **If it fails:** see "Fallback ADC boards" in `parts-list.md`. The speakers can also run from USB without an ADC; see the fallback section in `README.md`.
- **Check:** no solder bridge between the empty pads, or from a pad to its neighbours. On the 20K range, each `103` should still read about 10 kΩ.

## Stage A: Pico 2 and DAC, playing from USB

> **2026-12-25:** steps 1, 2, and 4 are done on both boards. Start at step 3. Use DSPi Console v1.1.6 to match the firmware. Console 1.1.7 and later will be needed only if the firmware is updated, and the Console must be updated first.

1. Download the latest stable `DSPi-RP2350-<version>.uf2` from the DSPi releases page (v1.1.6 at the time of writing; the 1.1.7 tags are betas). Get the matching [DSPi Console for Windows](https://github.com/WeebLabs/DSPi-Console-Windows/releases/tag/v1.1.6) too. It needs the .NET 10 Desktop Runtime.
2. Hold BOOTSEL while plugging in the Pico 2. Drag the UF2 onto the `RP2350` drive. It restarts as a "Weeb Labs DSPi" audio device.
3. Unplug USB. The DAC and Pico come with loose header pins: solder those on first. **Pico: long ends pointing down**, away from the chips, because it plugs into sockets later. **DAC and ADC: long ends pointing up**, on the chip side, because those boards screw flat onto the tray in the box. Solder one end pin, check the strip is straight, then do the rest. Start with a DAC, because it has fewer pins. Then wire the DAC:

| DAC pin | Pico 2 | Physical pin |
|---|---|---|
| VIN | 3V3 | 36 |
| GND | GND | 38 |
| BCK | GPIO 14 | 19 |
| WSEL | GPIO 15 | 20 |
| DIN | GPIO 6 | 9 |

Leave the DAC's MCK, mute, and format pins unconnected.

4. Plug in USB and open DSPi Console. **Change output slot 0 from S/PDIF to I2S.** S/PDIF is the factory default, and the DAC won't play it.
5. Play music from the computer to the DSPi device. Listen from the DAC's line output into a line input (powered speakers or an amp's line in). It's line level: don't connect headphones or a bare driver. Master volume starts at −20 dB, so quiet is normal.

**Pass:** clean stereo sound.

## Stage B: add the PCM1808

Unplug USB. Wire the ADC (the silkscreen `FMY` is FMT, `MDO` is MD0):

| PCM1808 board | Pico 2 | Physical pin |
|---|---|---|
| +5V | VBUS | 40 |
| 3.3 (right-hand side) | 3V3 | 36 |
| GND (right-hand side) | GND | 13 |
| BCK | GPIO 14 (shared with the DAC) | 19 |
| LRC | GPIO 15 (shared with the DAC) | 20 |
| SCK | GPIO 13 | 17 |
| OUT | GPIO 4 | 6 |
| FMY, MD1, MDO | jumper to the board's own GND (left side) | n/a |

The board needs **both** 5 V and 3.3 V. Never put 5 V on a 3.3 pin.

Audio in: signal to RIN or LIN, ground to the pad between them (marked with a dash).

In DSPi Console: input source I2S; RX data GPIO 4 (check it, since the README's pin table says GPIO 1); master clock enabled on GPIO 13 at 256×.

**Test:** play equal-level tones at 100 Hz, 1 kHz, and 10 kHz from a phone or computer at modest volume. Read the input level on the DSPi spectrum analyser.

| Result | Meaning |
|---|---|
| All three within about 1 dB | Pass |
| 1 kHz about 14 dB below 100 Hz, and 10 kHz about 20 dB below that | Capacitors still in circuit |
| No signal at all | Check input source, SCK/master clock, GPIO 4, and the 3.3 V wire |

**Input level limit (hand calculation):** full scale is 3 Vp-p at the chip, about 1.2 V RMS at the RCA after the 10 kΩ resistor's loss. A source putting out a full 2 V RMS will clip. Keep the source volume down, or add a resistor divider at the RCA jack, ahead of the board.

## Stage C: amp and drivers (don't start yet)

These must be settled first:

0. **Supply voltage.** The PSU is the 15 V IRM-60-15ST. Measure it with nothing attached: about 14.6 to 15.4 V.
1. **Tweeter protection.** DSPi's factory state is flat, full range on both outputs. A lost or wrong preset would send bass and full power to a tweeter with 0.1 mm Xmax. Fit a series film or non-polar capacitor, about 47 µF, 50 V or higher (corner about 0.9 kHz, hand calculation), on each tweeter for good. DSPi EQ absorbs its small effect at the crossover.
2. **Save the preset first:** I2S input, one input channel routed to both outputs, crossover, levels, limiter. Set it as the startup preset. Power-cycle and confirm it loads **with no computer attached** before a driver is connected.
3. **Gain.** With the amp at 26 dB, a full-scale DAC signal (about 2.1 V RMS) asks for about 42 V RMS, but a 15 V supply clips near 10.6 V RMS. Hold the outputs at least 12 dB below full scale, or turn the amp's volume control down to match (hand calculation).
4. **Amp outputs are bridged.** Neither speaker terminal is ground. Never connect a speaker negative to GND or to the other channel.
5. **5 V feed.** Feed the buck's 5 V into VSYS through a Schottky diode (such as 1N5817), so USB and the internal supply can both be connected safely. Set the final board's 5 V wiring for the ADC at the same time, because VBUS is only live when USB is plugged in.
6. **Mains wiring** gets its own written procedure and check before first power.
