# Music-Reactive Speaker Stands

A pair of DIY speaker stands with addressable LEDs built in that react to the music playing through the speakers. The lights follow whatever the preamp is playing (WiiM streamer or turntable) without any extra switching, because the audio is tapped after the preamp.

## Goals

- LEDs react to the actual music, by frequency band (bass, mids, treble), not to room noise.
- Works the same for every source: WiiM streamer and Pro-Ject turntable (through the Mani).
- Zero effect on the audio path. The amp must sound exactly the same with the LED system connected, powered off, or unplugged.
- Stereo: the left stand reacts to the left channel, the right stand to the right channel.
- All LED electronics inside each stand. Each stand needs only one RCA cable and one 5 V power cable.
- Electronics bay is reachable through a removable panel for reflashing and repairs.

## System context

| Component | Model | Role |
|---|---|---|
| Streamer | WiiM (Amazon B0BJDY6D1W) | Digital source, line out to preamp |
| Turntable | Pro-Ject 2Xperience SB (walnut) | Analog source |
| Phono preamp | Schiit Mani | RIAA stage, line out to preamp |
| Preamp | Schiit Saga, older version (RCA outputs only) | Source selection and volume |
| Power amp | Hypex NCx252MP 2-channel (Buckeye) | Drives the speakers |

The Saga does source selection and volume control, so its RCA output already carries whatever is playing, at the listening level. That makes it the single tap point.

## Signal chain

```
                        Saga RCA out (L and R)
                                 │
                 ┌───────────────┴───────────────┐
           RCA Y-adapter (L)               RCA Y-adapter (R)
            │           │                   │           │
            ▼           ▼                   ▼           ▼
       Hypex L in   long RCA run       Hypex R in   long RCA run
                    to LEFT stand                   to RIGHT stand
                        │                               │
                        ▼                               ▼
                 (same electronics in each stand, below)

  RCA in ─► MCP6002 buffer ─► sensitivity trim ─► MSGEQ7 ─► ESP32 ─► 74AHCT125 ─► WS2812B strip
           (3.3 V, high Z)      (10k pot)        (7 bands)  (FastLED)  (3.3→5 V data)
```

### 1. Tap

Two RCA Y-adapters (one male to two female), one on each Saga output channel. One leg of each goes to the Hypex as before. The other leg feeds a single-channel shielded RCA cable to that side's stand.

This is a passive parallel connection, the same idea as running a preamp out to both an amp and a subwoofer. It is safe as long as the LED circuit's input impedance is high, so it doesn't load the preamp output. The buffer below is designed for about 235 kΩ input impedance (estimate), which is negligible next to the Hypex input.

### 2. Buffer (one per stand)

**Design change from the earlier chat:** the earlier plan named a TL072. The TL072 needs a supply of roughly 7 V or more and isn't rail-to-rail, so it won't work on the 3.3 V rail this design uses. Use an **MCP6002** (rail-to-rail, runs on 1.8 to 6 V) instead.

Circuit (unity-gain voltage follower, half of the MCP6002):

- RCA signal → 1 kΩ series resistor (input protection) → 1 µF film coupling cap → op-amp + input.
- + input biased to mid-rail (1.65 V) with two 470 kΩ resistors (one to 3.3 V, one to ground). This sets the input impedance at about 235 kΩ (hand calculation).
- − input tied straight to the output (voltage follower).
- 100 nF decoupling cap across the op-amp supply pins, close to the chip.
- Output → 10 kΩ trim pot (wired as a voltage divider) to set LED sensitivity → MSGEQ7 input network.

The output swings around 1.65 V, so signals above roughly 1.1 V RMS will clip in the buffer (estimate). That only affects the lights, never the audio. Turn the trim pot down if the bands stay maxed out.

### 3. Spectrum analyzer: MSGEQ7

The MSGEQ7 splits audio into 7 bands (63 Hz, 160 Hz, 400 Hz, 1 kHz, 2.5 kHz, 6.25 kHz, 16 kHz) and outputs each band's level one at a time on a single pin, stepped by a strobe signal. It does the frequency work in hardware, so the ESP32 just reads 7 analog values.

**Run it at 3.3 V, not 5 V.** Its output swings up to its supply voltage, and the ESP32's ADC tops out near 3.1 V. At 3.3 V no divider is needed. SparkFun lists the supply range as 2.7 to 5.5 V with 3.3 V or 5 V operation; 5 V is slightly better for performance, but 3.3 V keeps the ESP32 safe and the circuit simple.

Reference network (from the MSGEQ7 datasheet application circuit, confirm against the datasheet before building):

| MSGEQ7 pin | Connection |
|---|---|
| 1 VDD | 3.3 V, with 100 nF to ground |
| 2 VSS | Ground |
| 3 OUT | ESP32 GPIO 34 (ADC1, input only) |
| 4 STROBE | ESP32 GPIO 25 |
| 5 IN | From the trim pot through a 22 kΩ resistor in series with a 10 nF cap |
| 6 CG | 100 nF to ground (internal mid-rail reference) |
| 7 RESET | ESP32 GPIO 26 |
| 8 CKIN | 200 kΩ to VDD and 33 pF to ground (sets the internal clock) |

The MSGEQ7 biases its own input from the CG pin, so the 10 nF coupling cap blocks the buffer's 1.65 V DC offset.

The output has a DC floor of a few hundred millivolts with no signal. Subtract a measured noise floor in firmware.

### 4. Controller: ESP32

ESP32 DevKitC (WROOM-32E) running FastLED. It pulses RESET, then strobes through the 7 bands and reads each from the ADC (11 dB attenuation for the full 0 to about 3.1 V range), then maps band levels to LED color and brightness.

GPIO plan (change in firmware if needed):

| Function | ESP32 pin |
|---|---|
| MSGEQ7 OUT | GPIO 34 |
| MSGEQ7 STROBE | GPIO 25 |
| MSGEQ7 RESET | GPIO 26 |
| LED data out | GPIO 16 → 74AHCT125 |

Use ADC1 pins (GPIO 32 to 39) for analog reads. ADC2 doesn't work while Wi-Fi is on, and Wi-Fi may be useful later for over-the-air updates or a phone control page.

Power the ESP32 from the 5 V supply through its 5V/VIN pin. Its onboard regulator supplies the 3.3 V rail for the MCP6002 and MSGEQ7, which draw only a few milliamps.

### 5. LED data level shift

The ESP32 outputs 3.3 V logic. WS2812B strips running on 5 V expect a logic high of about 0.7 × VDD (3.5 V), so 3.3 V data is marginal and can flicker. A **74AHCT125** powered from 5 V fixes it: data into an A pin, out the matching Y pin, /OE tied to ground. Add a 330 Ω resistor in series at the strip's DIN.

### 6. LEDs and diffuser

- **Strip:** WS2812B, 5 V, 60 LEDs/m, IP30 (non-waterproof, so the silicone sleeve doesn't fight the diffuser). Choose black or white PCB to match the channel color.
- **Channel:** Route a channel about 12 to 15 mm wide by 8 to 10 mm deep where you want the light, so the strip sits below the surface.
- **Diffuser:** Frosted or opal acrylic or polycarbonate, set into a shallow rabbet on each side of the channel, flush or slightly proud. More depth between the LEDs and the diffuser gives a smoother glow with no visible dots. Aim for at least 8 mm if the channel allows.
- **Wire path:** Drill 5 to 6 mm holes through internal partitions from the channel to the electronics bay for the 3-wire strip lead (5 V, ground, data).

### 7. Power (one supply per stand)

- **Budget:** Each WS2812B pixel draws up to about 60 mA at full white. One meter (60 LEDs) is about 3.6 A worst case (hand calculation). Music-reactive patterns rarely light every pixel white, so cap it in firmware with FastLED's power limit (for example 5 V, 2,500 mA) and size the supply with margin.
- **Supply:** A 5 V, 6 A desktop adapter per stand covers up to about a meter of strip with headroom. The candidate is the Mean Well GST60A05 (see parts list). Prefer a Class II (2-prong, ungrounded output) version; see Grounding.
- **Bulk cap:** 1,000 µF, 6.3 V or higher electrolytic across the strip's 5 V and ground at the strip input, to absorb the inrush when the strip turns on.
- **Power injection:** Only needed for runs over about 1 to 2 m. Run a separate 5 V and ground pair from the supply to the far end of the strip, wired in parallel, not daisy-chained through the strip. Under-powered strips drift yellow at the far end.
- **Fusing:** Optional inline 5 A blade fuse on the 5 V lead inside the stand.

## Grounding and hum

**Correction to the earlier chat:** the earlier advice said to keep the buffer ground separate from the LED supply ground. That isn't possible in this design: the buffer, MSGEQ7, ESP32, and strip must share one ground, because the ESP32 reads the MSGEQ7 output directly. So the shared ground connects to the RCA shield, which connects to the Saga and Hypex signal ground.

That's fine as long as there's no second path to earth through the LED system:

- **Use a Class II (2-prong) 5 V supply** whose DC output isn't connected to mains earth. Then the LED system only touches the audio ground at one point (the RCA shield), and no ground loop forms.
- If a Class I (3-prong) supply is used and its DC negative is earthed, it can form a loop with the Hypex's earth through the RCA ground. Check with a multimeter (continuity from the DC barrel's outer contact to the earth pin) before installing.
- Keep the RCA cable to each stand away from mains cords along the run.
- **Fallback if hum shows up anyway:** add a 1:1 audio isolation transformer (600 Ω : 600 Ω) between the RCA tap and the buffer input. It breaks the ground connection completely and costs a few dollars.

**Test before final install:** connect the full LED system and listen at high volume with no music playing, with the LED supply on and off. The noise floor must not change.

## Enclosure layout (per stand)

- Electronics bay in a cavity that doesn't affect anything acoustic, such as a false bottom or the column's rear, behind a removable panel (magnets or a few screws).
- Mount the board on M3 standoffs to the inside wall.
- Rear panel: RCA jack (panel mount) and a 2.1 × 5.5 mm DC barrel jack (panel mount). Optional: a USB-C or micro-USB pass-through for reflashing without opening the bay, and a small momentary button for changing effects.
- Keep the electronics bay near the LEDs, so the data line to the strip is short (well under 1 m).
- Route the RCA input and the 5 V lead on opposite sides of the bay where possible.

## Firmware outline

1. Pulse RESET, then for each of the 7 bands: STROBE low, wait about 36 µs for the output to settle, read the ADC, STROBE high.
2. Subtract the noise floor (measured with music stopped) and clamp at zero.
3. Smooth each band (fast attack, slower decay) so the lights move with the music without jitter.
4. Map bands to effects. Starting idea: bass (63 and 160 Hz) drives a pulse in brightness and a warm color across the whole strip; mids drive the hue; treble (6.25 and 16 kHz) adds white sparkles.
5. Use FastLED's power limiter so the supply is never overloaded.
6. Later options: auto-gain (track a running peak, so the lights stay lively at any volume), an idle animation or fade-out after a few seconds of silence, Wi-Fi control page, OTA updates.

## Cost (pair, estimate)

| Item | Cost |
|---|---|
| Analog and control electronics (MCP6002, MSGEQ7, ESP32, 74AHCT125, passives, perfboard) × 2 | ~$35–45 |
| WS2812B strip (one 5 m reel covers both stands) | ~$20–30 |
| 5 V 6 A supplies × 2 | ~$40 |
| RCA Y-adapters, RCA cables, panel jacks | ~$20–35 |
| Diffuser, wire, connectors, fasteners | ~$20–30 |
| **Total** | **~$135–180** |

Prices are rough estimates from December 2026 listings; see `parts-list.md`.

## Open items

- Stand dimensions and LED run length per stand. This sets the strip quantity and whether power injection is needed.
- Where the LEDs go on the stand (front edge, sides, underlit base, top plate) and the channel profile.
- Confirm the Saga's output level at normal listening volume to set the trim pot range.
- Confirm the GST60A05 variant (inlet type and Class II status) or pick another Class II 5 V supply.
- Breadboard test of one channel before building both: buffer, MSGEQ7, ESP32, short strip. Check for hum per the test above.
- Write the firmware.
- Decide on optional extras: effect button, USB pass-through, Wi-Fi control.
