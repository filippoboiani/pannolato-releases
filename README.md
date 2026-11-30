# Pannolato 0.1.0-alpha.31

Pannolato is an indoor cycling app. It controls your smart trainer and shows a 3D ride.
Website: https://filippoboiani.github.io/pannolato-releases/

This is an early test build. Expect bugs.

## Install

1. Download the file for your system from the Releases page:
   - macOS (Apple Silicon): `Pannolato-0.1.0-alpha.31-mac-arm64.dmg`
   - macOS (Intel, macOS 11 or newer): `Pannolato-0.1.0-alpha.31-mac-x64.dmg`
   - Windows: `Pannolato-0.1.0-alpha.31-win-x64.exe`
2. The app is not signed yet. Your system shows a warning. This is normal.
   - macOS: open the dmg and drag Pannolato to Applications. Open the app once; macOS blocks it.
     Then open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to Pannolato. Confirm. Do this once.
     If macOS says the app is "damaged", run this in Terminal: `xattr -cr /Applications/Pannolato.app`
   - Windows: run the installer. When SmartScreen shows a warning, click **More info**, then **Run anyway**.
3. Allow Bluetooth when the system asks.
4. Enter the access code you received from the owner (format XXXXX-XXXXX-XXXXX-XXXXX). The app asks once. Codes from alpha.5 and older do not work. After a few wrong codes the app makes you wait.
5. The app asks once whether it may send an anonymous daily ping (app version and platform only), so we can count active riders. Change it any time in **Settings**.

## What is new in alpha.31

Changes since alpha.30:

- New area: Foreste Casentinesi. Park roads, the Ridracoli lake with its dam and waterfall, beech forest and villages.
- New rides: Saragozza redesign, Gabicce and Pesaro rides, 11 new rides per kind, and long loops of 70 km and 80 km or more.
- Junctions: roads join in one smooth curve. The rider leans, the camera follows and the rider signals the turn with the arm.
- Rider: drinks from the bottle. Il Pannolato comments on it. People on the road have a face, hands, belt and shoes.
- Weather: sunshine in the mountains with snowfalls that come and go. Tyre trails and spray on wet and snowy roads. Smoother snow banks at the road edge.
- Look: cooler clear-day haze, warmer sun, stronger shadows, calmer autumn colours, soft verges and grass, woods with hedges and tree groups.
- World: houses on slopes, dam abutments, a coast look without far scenery on the sea side, and a valley river that stays on the valley floor.
- Ride loading: a spinning wheel with tips, then a zoom through the wheel.
- Ride screen: a shorter steps list on short screens, so the coach balloon does not cover it.
- Fixes: tree crash on refill, and several reported bugs.

## Devices

- Smart trainers with FTMS (Bluetooth).
- Older Tacx trainers without FTMS (Flow Smart, Vortex): power, cadence, ERG and slope. No spin-down.
- Bluetooth heart-rate straps.
- Turn on Bluetooth and wake the device (pedal or put on the strap) before you pair.

## Group ride

Ride together with up to 10 friends. Everyone needs a trainer and an internet connection.

1. One rider opens **Group**, presses **New group** and shares the 6-letter code.
2. The others open **Group** and enter the code and press **Join**.
3. The host presses **Start in 10 s**. Keep-together holds the group on the road.

## Strava

Strava upload does not work in the alpha. Strava limits this app to one athlete.
Use **Export FIT** in History. Upload the FIT file to Strava or Garmin Connect by hand.

## Your data

Rides and settings live in the `data` folder inside the app folder:

- macOS: `~/Library/Application Support/Pannolato/data`
- Windows: `%APPDATA%\Pannolato\data`

The app does not write a log file yet. To get a log on macOS, start it from Terminal:
`/Applications/Pannolato.app/Contents/MacOS/Pannolato`
Copy the text it prints into your bug report.

## Feedback

Send feedback to [pannolato.indoor@gmail.com](mailto:pannolato.indoor@gmail.com?subject=Pannolato%20feedback). We read every message.

Please include:
- App version (bottom of Settings)
- Trainer model and OS
- What broke, and a screenshot

## Expiry

This alpha stops working on 2027-01-15. Download the new version from the Releases page.
