# FAST Observing Run — Operations Wiki

This wiki covers telescope limits, calibration procedures, startup/shutdown, the Galil TCS, and observer duties for the 60" telescope at FLWO.

**Other pages:** [Telescope Limits](Telescope-Limits) | [FAST Calibrations](FAST-Calibrations) | [Startup and Shutdown](Startup-and-Shutdown) | [Galil TCS](Galil-TCS) | [Restarting FAST and Galil](Restarting-FAST-and-Galil) | [FAST IRAF Parameters](FAST-IRAF-Parameters) | [Observer Collateral Duties](Observer-Collateral-Duties) | [Reduction Pipeline](Reduction-Pipeline) | [Standard Star Catalog](Standard-Star-Catalog)

---

## Overview

A FAST observing night has three major phases: **afternoon calibration**, **night observing**, and **morning calibration**.

---

## Afternoon Calibration

Afternoon calibration must begin **at least 3 hours before 12° twilight**.

1. **Take dark frames** — collect 10 darks at 15 min each (~2.5 hrs total). Typical count: ~780. You can check the 2D image by typing `view 19` (replace `19` with your frame number). You can return to the dorm during this time.
2. **Take bias and flats** — once you return to the control room with everything you need for the night. See [FAST Calibrations](FAST-Calibrations) for full details. Typical counts: ~780 for bias, ~31000 for flats. Flat counts must not exceed ~65000 (saturation).
3. **Fill nitrogen to the camera:**
   - Make sure the telescope is pointing to Zenith. If not, in the Controls window on [the monitor to your right](https://raw.githubusercontent.com/yizedong/Fast_Observing_Run/main/figures/Monitor2.JPG), click **"Stow Mount at Zenith"**. Once it shows "Follow Target", click **"Hold Position"**.
   - Go to the chamber and fill the nitrogen (~7 min).
   - Note: bias/flats can be taken while filling nitrogen, but **lights must be off** during flats/bias — bring a flashlight.
4. **Update the `qfast` date** — type `epar qfast` in the dedicated xterm window. Go to the `obsdate` row, enter the correct date, press Enter, then type `:q` to save and quit. If you accidentally exited the IRAF environment, type `ecl` to re-enter. See [FAST IRAF Parameters](FAST-IRAF-Parameters) for all `qfast` settings.

---

## Startup

After calibrations are complete, run through this checklist **in order** (full procedure: [Startup and Shutdown](Startup-and-Shutdown)):

1. Turn on the drives on the rack in the Chart Room. Verify that the **Axis Motor Torque** values are roughly 0 (see [Monitor2.JPG](https://raw.githubusercontent.com/yizedong/Fast_Observing_Run/main/figures/Monitor2.JPG)). If torque is pegged, see [Axis Torque Pegged at Startup](Restarting-FAST-and-Galil#axis-torque-pegged-at-startup).
2. In the yellow TCS GUI, click **"Dome On"** and **"Tracking On"** under "Tele Tasks".
3. Open the slit via `192.33.141.174` on the second desktop (move cursor to bottom-right of screen 1, click to switch desktops). In the browser, open a new tab, go to bookmarks, and click **"60 INCH TELESCOPE SLIT CONTROL"**. Close the tab when done.
4. Turn off chamber A/C via the **"60 INCH TELESCOPE THERMOSTAT"** bookmark.
5. Go to the chamber and open the mirror cover by rotating the controller on the wall. The cover opens in two steps (you'll hear two sounds). Afterward, inspect with a flashlight to confirm all covers are open.

---

## Night Observing

First, verify that **Sky/Comp** is set to "Sky" and **Incand** is "Off".

If sky twilight has not reached 18°, start with a standard star. The standard star catalog is `massey.mct` — see the [Standard Star Catalog](Standard-Star-Catalog) for details. If no appropriate standard is up at the start of the night, proceed with science targets until one rises.

> **Many things can go wrong during the night.** Depending on the issue, you can recover by [restarting the Realtime System or doing the full restart procedure](Restarting-FAST-and-Galil).

> **⚠️ Pointing Limit:** If you hit the telescope pointing limit, the telescope will stop moving. See [Recovering From a Limit Violation](Galil-TCS#recovering-from-a-limit-violation) to regain control.

### Target acquisition workflow

1. In the **ntcs** GUI (see [Galil TCS](Galil-TCS)), click **"New Coords"** and select your target from the catalog. To switch catalogs, click **"Load Cat"**. The catalog should be prepared before the observing run and placed in `/Realtime/lib/catalogs` on the FLWO 60" server. Setting up an SSH key to the server is recommended to make transferring and updating catalogs easier — see [this guide](https://www.ssh.com/academy/ssh/copy-id) for instructions. If you are a real observer, you will be able to find the FLWO 60" server address.
2. Check airmass (see [Telescope Limits](Telescope-Limits)):
   - West target: airmass < 2.0
   - East target: airmass < 1.45
3. Click **"Slew Enable"** to slew to the target.
4. Once the slew finishes, compare the real-time image to your finding chart or the DS9 finder. Use the hand paddle to center the target on the slit.
5. Click **"Begin Guide"** and select a guide star in the pop-up. Choose a star that is neither too bright nor too faint. Mark its position on the monitor with a sticker.
6. In the **Telshell** terminal, start the exposure:
   - Single exposure: `total 1800`
   - Multiple exposures (e.g., 2 × 1800 s): `repeat 2 total 1800`
   - To interrupt: type `sac` in Telshell. Note: the exposure will be interrupted and no data will be saved.
7. Monitor guiding — if the star drifts off the slit, correct its position.
8. After exposures finish (the ntcs GUI shows IDLE), take an arc:
   - 10 s arc: `cexx`
   - Custom exposure time: `cexv 20` (replace `20` with desired seconds)
9. After taking an arc, move to the next target. **Wait until the ntcs GUI shows IDLE or the Telshell window shows "OKAY TO SLEW"** before slewing.
10. Quick-reduce a frame by typing `qf 56` in the blue xterm window (replace `56` with your filename number). Type `q` to quit a previous reduction. See [FAST IRAF Parameters](FAST-IRAF-Parameters) for `qfast` settings.

---

## Shutdown and Morning Calibration

Full procedure: [Startup and Shutdown](Startup-and-Shutdown).

1. Turn off the guider. In the Controls window on [the monitor to your right](https://raw.githubusercontent.com/yizedong/Fast_Observing_Run/main/figures/Monitor2.JPG), click **"Stow Mount at Zenith"**. Once the noise stops and it shows "Follow Target", click **"Hold Position"**. 
2. Go to the chamber and turn off the drives.
3. Close the mirror covers.
4. Close the slit via the slit control website and turn on the A/C (see [Startup](#startup) for the bookmark locations).
5. Fill the nitrogen.
6. In **ntcs**, under "Tele Tasks", click **"Stow Dome"**.
7. Take bias and flats — see [FAST Calibrations](FAST-Calibrations) for full details. In the meantime, complete the night log from the website.
