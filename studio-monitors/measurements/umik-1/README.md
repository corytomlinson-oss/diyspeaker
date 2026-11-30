# miniDSP UMIK-1 calibration files

Serial number: 7216623. Sensitivity factor: −0.935 dB (from the file header).

| File | Use |
|---|---|
| `7216623.txt` | 0-degree file. Use this for all speaker measurements: mic pointed straight at the speaker, on-axis. |
| `7216623_90deg.txt` | Auto-generated 90-degree file, for a mic pointed at the ceiling (room and multichannel measurements). Not used for this project. |

## Loading in REW

1. Plug in the UMIK-1 and open REW.
2. Open Preferences, then the Soundcard tab, and choose the UMIK-1 as the input device.
3. On the Cal files tab, load `7216623.txt` as the mic calibration file for the UMIK-1 input. REW reads the sensitivity factor from the header.
4. Point the mic straight at the speaker, at tweeter height, 1 m away.

Files downloaded from miniDSP by serial number. Re-download from miniDSP if they're ever lost.
