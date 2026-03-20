# 60" Startup and Shutdown

## Startup

1. Turn on drives on rack in Chart Room.
2. Verify Axis Motor Torque values are roughly **"0"** on the TCSGalil app (control room monitor). If an axis shows full deflection, "bump" the corresponding axis button on the hand paddle to zero it out.
   - **MAKE CERTAIN TORQUE VALUES ARE ZERO BEFORE SLEWING TO AN OBJECT!**
3. In the yellow TCS GUI, under **"Tele Tasks"** drop-down: turn on **"Dome On"** and **"Tracking On"**. (If at zenith, dome will rotate east to track.)
4. Verify the sun is not a danger; open the slit via: `192.33.141.174`
5. Turn off chamber A/C via: `192.33.141.117`
6. Open mirror covers via the wall-mounted switch in the chamber.

## Shutdown

1. Using the **Controls GUI** on the Galil computer, click **"Stow Mount at Zenith"**.
2. Verify the mount has stopped moving; turn off drives on rack in Chart Room.
3. Close mirror covers via the switch in the chamber.
4. Close slit via `192.33.141.174`; turn on chamber A/C via `192.33.141.117`.

> **ALWAYS VERIFY TELESCOPES ARE STOWED AND DOME SLITS SHUT BEFORE DEPARTING AT THE END OF THE NIGHT**
