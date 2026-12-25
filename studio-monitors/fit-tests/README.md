# Fit-test prints

Small pieces cut from the real box parts, to check fit before printing a whole box. None has been printed yet. `all-fit-tests.3mf` holds all eight on one plate with wall and infill settings, but Bambu Studio reported "invalid config, load geometry data only" (2026-12-25), so set them by hand: 0.2 mm layers, 5 walls, 40% infill, supports off for the whole plate is fine for fit tests. The STL files are the same pieces one by one, without settings. No supports needed. Ordinary PETG is fine here; the real box needs V-0 PETG.

| File | Walls / infill | Check |
|---|---|---|
| 01-tweeter-seat | 5 / 40% | Tweeter drops in from behind and sits flat. Use a brim. |
| 02-tweeter-clamp-ring | default / 60% | Presses only on the rim, clears the terminals. |
| 03-inlet-panel | 4 / 60% | Unwired inlet clips in behind the 1.5 mm wall. |
| 04-port-turn | 5 / 40% | Channels are clear and 7 mm high. |
| 05-woofer-recess | 5 / 40% | Frame sits flush, six screw holes line up. |
| 06-heat-switch-posts | 5 / 40% | Needs the heat switch. Ring lands on both posts, push-on connectors fit. |
| 07-rca-jack-hole | 4 / 40% | Needs the RCA jack. Passes through and its nut tightens. |
| 08-adc-standoffs | 3 / 30% | The four holes line up (spacing was scaled from a picture). |
