# Pannolato 0.1.0-alpha.39

Pannolato is an indoor cycling app. It controls your smart trainer and shows a 3D ride.
Ride more than 270 km of road in Bologna and Emilia-Romagna: 45 routes from 4.9 km to 83.6 km, 20 areas, 11 rivers and 2 lakes. The library has 111 workouts.
Website: https://filippoboiani.github.io/pannolato-releases/

This is an early test build. Expect bugs.

## Install

1. Download the file for your system from the Releases page:
   - macOS (Apple Silicon): `Pannolato-0.1.0-alpha.39-mac-arm64.dmg`
   - macOS (Intel, macOS 11 or newer): `Pannolato-0.1.0-alpha.39-mac-x64.dmg`
   - Windows: `Pannolato-0.1.0-alpha.39-win-x64.exe`
2. The app is not signed yet. Your system shows a warning. This is normal.
   - macOS: open the dmg and drag Pannolato to Applications. Open the app once; macOS blocks it.
     Then open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to Pannolato. Confirm. Do this once.
     If macOS says the app is "damaged", run this in Terminal: `xattr -cr /Applications/Pannolato.app`
   - Windows: run the installer. When SmartScreen shows a warning, click **More info**, then **Run anyway**.
3. Allow Bluetooth when the system asks.
4. Enter the access code you received from the owner (format XXXXX-XXXXX-XXXXX-XXXXX). The app asks once. Codes from alpha.5 and older do not work. After a few wrong codes the app makes you wait.
5. The app asks once whether it may send an anonymous daily ping (app version and platform only), so we can count active riders. Change it any time in **Settings**.

## What is new in alpha.35

Changes since alpha.34:

- Night rides: pick "night" in the ride screen. Stars, Milky Way and moon, lit windows, street lamps, real headlights and tail lights, floodlights and spotlit landmarks.
- Time of day and weather: new pickers on the ride screen, with an auto mode and a smooth change.
- 15 new easter-egg events, for example a kite festival, a snowplough, a fallen tree, a fox, an owl and fireworks. Fireflies light the lagoon dykes.
- Map: a new navigator minimap with a turn banner, a 3D arrow on the road and a smoother world map with sector names.
- Forest roads: new S chicanes and a rolling profile.
- Cyclocross: three field levels, racers with name tags, and two new courses: Rimini Beach Cross and Monteveglio mountain bike.
- ANT+ trainers: FE-C trainers work through a USB stick.
- intervals.icu: upload a ride from Finish or History. Add your API key in Settings.
- History and Finish: a new design with totals, a map of the roads you rode and rides grouped by month.
- Settings: **Save bug report** puts the app info, the connection log and the last ride in one zip.

## Devices

- Smart trainers with FTMS (Bluetooth).
- Older Tacx trainers without FTMS (Flow Smart, Vortex): power, cadence, ERG and slope. No spin-down.
- ANT+ FE-C trainers with a Garmin USB2 or USB-m stick. Close other apps that use the stick.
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
Upload to intervals.icu works: add your API key in **Settings**.

## Your data

Rides and settings live in the `data` folder inside the app folder:

- macOS: `~/Library/Application Support/Pannolato/data`
- Windows: `%APPDATA%\Pannolato\data`

To send a report, use **Save bug report** in **Settings**.
To get the app log on macOS, start the app from Terminal:
`/Applications/Pannolato.app/Contents/MacOS/Pannolato`
Copy the text it prints into your bug report.

## Feedback

Send feedback to [pannolato.indoor@gmail.com](mailto:pannolato.indoor@gmail.com?subject=Pannolato%20feedback). We read every message.

Please include:
- App version (bottom of Settings)
- Trainer model and OS
- What broke, and a screenshot
- The zip from **Save bug report**

## Expiry

This alpha stops working on 2027-01-15. Download the new version from the Releases page.
