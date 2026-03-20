# FAST Afternoon and Morning Calibrations

> **Start calibrations at least 3 hours prior to 12-degree twilight** to ensure sufficient time, handle anomalies, and fill the camera with LN2.

**Dome must be closed and chamber lights off for all calibrations.**

## Calibration Sequence

| Type | Command | Notes |
|------|---------|-------|
| DARKS | `repeat 10 dark 900` | 10 × 15 min darks |
| BIAS | `bias 20` | 20 bias images |
| FLATS | `repeat 20 flat 10` | In yellow NTCS GUI: set Sky/Comp → **Comp**, Incand → **ON** |

## Afternoon vs. Morning

- **DARKS:** Only need to be done once. Preferred in the afternoon — morning darks risk being ruined by personnel turning on lights.
- **BIAS & FLATS:** Must be repeated in the morning after observing.

## LN2 Reminder

> **DO NOT FORGET TO FILL CAMERA WITH LN2 AT THE END OF THE NIGHT.**
> The camera has ~12 hours hold time and must be filled both in the afternoon and in the morning.
