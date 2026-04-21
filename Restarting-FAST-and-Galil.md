# Restarting FAST and/or Galil

For most issues (e.g. the `ntcs` window disappeared), restarting the Realtime System is sufficient. If that doesn't help (e.g. the TCS server appears to be down), follow the [Full Restart Procedure](#full-restart-procedure) below.

## Restarting the Realtime System

1. Exit the Realtime System on FLWO60: type `bye` or `exit` in the black "Telshell" window. If there is no command line, open a new xterm and type `killcom`.
2. Type `gofast` in an xterm. This will relaunch the Realtime System and close/reopen the `ntcs`, `ds9`, and TelShell windows.
3. In the TelShell pop-up, enter `2` to select 2×2 binning.
4. In the small DS9 pop-up window, click **Preferences** and select **"Current Frame"**.
5. Check everything as you did during [startup](Startup-and-Shutdown#startup).


## Axis Torque Pegged at Startup

If one or both axis torque indicators (RA/DEC) are pegged at a limit after turning on drives:
- Momentarily press the axis button opposite the torque direction on the hand paddle.
- If that fails, follow the full restart procedure below.

## Full Restart Procedure

1. Exit the Realtime System on FLWO60: type `bye` or `exit` in the black "Telshell" window. (If no command line, open a new xterm and type `killcom`.)
2. Once all Realtime System windows are gone (IRAF windows will remain), exit the TCS App on GALIL: click the "X" in the upper right of the main GUI, then click "yes" in the pop-up.
3. Double-click the yellow **"TCS Galil"** app on the desktop to restart it.
4. Confirm the previous `tcsserver` has been stopped on FLWO60:
   ```
   ps aux | grep tcsserver
   ```
   If still running:
   ```
   kill -9 *process number*
   ```
5. Restart FAST (the Realtime System) by typing in any xterm window on FLWO60:
   ```
   gofast &
   ```

> **Note:** If unable to kill the previous tcsserver, it will time out in 5–10 minutes.
