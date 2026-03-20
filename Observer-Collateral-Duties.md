# 60" Observer Collateral Duties (48" Oversight)

## Overview

The 48" telescope operates autonomously via a robot/script. Under normal circumstances its operation is invisible to the 60" observer, but it requires monitoring.

## Monitoring 48" Images

**VNC into the 48" desktop:**
```
vncviewer flwo48:2 &
```
(Password is on the 60" monitor.)

**Open DS9 on the 48" desktop:**
```
ds9 &
```
(A DS9 window may already be open on the third desktop of flwo48.)

**Pull up latest 48" images in DS9:**
File → Open Other → Open Mosaic IRAF → navigate to `/rdata/kep/YYYY.MMDD`

## Controlling 48" Open/Close Status in Sketchy Weather

The 48" weather sensor can struggle with certain uniform cloud conditions. To override:

1. VNC into the 48" and go to the **2nd desktop**.
2. Find the GUI labeled **"FLWO 1.2m Weather"**.
3. Adjust the **"sky temperature"** entry field. Normal range: **-29 to -36**.
   - Lower the value to force the dome to close.
   - Raise the value to force the telescope to open.
4. Humidity and Wind criteria should be left as-is.
5. Clicking **"Weather Timeout"** or **"Sky Timeout"** bypasses the countdown and opens the dome immediately.

## 48" Error Recovery

Most errors can be corrected by exiting the robot and using the hand paddle.

**To stop the 48" robot:**
1. In the 48" Telshell, type `Ctrl-C` (or type `STOProbot` in an xterm).
2. In an xterm, type `Rstop` — this exits the robot and allows manual control.
3. After correcting the error, type `clear_robot` to stop error notifications at the 60" control room.
