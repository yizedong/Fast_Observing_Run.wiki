# The Galil TCS

## Introduction

In 2019, the old "Harvey" telescope control system was replaced by the **"Galil"** control system manufactured by DFM. The yellow NTCS GUI on the FLWO60 desktop is unchanged, but some functionality was lost and compatibility issues remain.

The Galil uses optical position sensors in RA and DEC with improved drive motors, making pointing much more reliable and extremely rarely lost.

The Galil uses **three position sensing systems**, each with its own limits:
1. Mercury switch on the top southwest corner of the mirror cell
2. Mechanical "ramp" limits on each axis
3. Internal Galil limits

The chart room rack houses the Galil computer (bottom) and telescope drive controls (top).

## Start-up

The Galil App is usually running on the wall-mounted monitor in the control room. If not:
1. Confirm the guide computer is running in the appropriate configuration (guider up for FAST, no guider for Tress).
2. Confirm the Realtime System is **NOT** running on FLWO60.
3. Double-click **"Start TCS Galil"** on the wall-mounted monitor.
4. Once the Galil App is running, start the Realtime System.
5. Go to the rack and turn the **"Drives"** switch on (all other switches remain on).

## Shut-down

At end of night, turn the **"Drives"** switch on the rack to off. (Normally the only required step.)

## Useful GUIs (via Galil App → Operation menu)

| GUI | Purpose |
|-----|---------|
| Controls GUI | Stowing the telescope at end of night |
| Handpaddle GUI | Focus moves, especially with the automatic focus routine when Tres is mounted |

## Galil Peculiarities

- Drop-down menus on the yellow NTCS GUI still work.
- **Do NOT use "Stow Tele" or "Stow All" in the yellow GUI** — these will often crash the yellow GUI after stowing.
- **Correct procedure:** Stow via Controls GUI → **"Stow Mount at Zenith"**, then use the yellow GUI on FLWO60 to stow the dome.

## Known Issues: Axis Failure

The Galil occasionally goes dead in one or both telescope axes (most commonly at start of night). Symptom: you load coordinates, click "Slew Enable", and an axis doesn't move.

**Recovery steps:**
1. Click **"Stow Mount at Zenith"** in the Controls GUI on the Galil monitor.
2. Exit the Realtime System on FLWO60.
3. Exit the Galil App (click "X" in upper right of GUI).
4. Restart the Galil App.
5. Restart the Realtime System.
6. Repeat if necessary.

## Recovering From a Limit Violation

First, try using the **hand paddle** to manually back the telescope off the violated limit.

If that fails, use the three **jumper plugs** (in a ziplock bag on the rack) for connectors labeled **"C2"**, **"DIR LIMITS"**, and **"INTERLOCK LIMITS"** on the back of the rack. Insert all three at once (it's hard to know which system flagged the limit). Then move the telescope off the limit via the hand paddle.
