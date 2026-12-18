# Bluetooth Finder (iOS)

A SwiftUI app that lists nearby Bluetooth LE devices and helps you find one with a hot/cold proximity meter. It uses a clean, Instagram-like iOS style: the system font (San Francisco), thin SF Symbols, plain white or black backgrounds that follow Light and Dark Mode, one blue accent, and a Nearby/Saved tab bar.

## Features
- **Known / Unknown tabs**: devices that advertise a name or a recognisable maker go under Known. The rest go under Unknown.
- **Proximity ring**: signal strength is shown as 0–100 % and labelled Cold, Cool, Warm, Hot or 🔥 Very Hot!
- **Finder screen**: a large ring, a warmer/colder trend, an estimated distance, and haptic taps that speed up as you get closer. There's an optional click sound, and the screen stays awake while you search.
- **Device Info**: shows the type, manufacturer (from the Bluetooth company ID), signal and services. When the device allows it, the app also connects to read the model (e.g. `MacBookPro18,3`), maker, firmware and battery level.
- **Share as PDF** export of the Device Info sheet.
- **Saved tab**: touch and hold a device and tap Save, or tap the bookmark on the finder screen.
- Devices already connected to the iPhone (headphones, keyboards and so on) are included too.

## Run it
1. You need a Mac with **Xcode 16 or later** and an **iPhone on iOS 17 or later**. The Simulator has no Bluetooth.
2. Open `BluetoothFinder.xcodeproj`.
3. Select the **BluetoothFinder** target, open **Signing & Capabilities** and choose your Team. If Xcode says the bundle ID is taken, change `com.example.BluetoothFinder` to something unique.
4. Plug in your iPhone, select it as the run destination and press **Run**. Allow Bluetooth when the app asks.

### If the project file won't open
Create a new project instead: **File → New → Project → iOS App** (SwiftUI, name it `BluetoothFinder`). Delete the generated `ContentView.swift` and `BluetoothFinderApp.swift`, then drag in the `.swift` files and `Assets.xcassets` from the `BluetoothFinder/` folder. In the target's **Info** tab, add **Privacy – Bluetooth Always Usage Description** with any text.

## Files
| File | What it does |
|---|---|
| `BluetoothScanner.swift` | CoreBluetooth scanning, RSSI smoothing, connecting and reading GATT details |
| `BluetoothDevice.swift` | Device model, hot/cold scale, device-type guessing, distance estimate |
| `CompanyIdentifiers.swift` | Maps Bluetooth company IDs to maker names (extend as you like) |
| `DeviceListView.swift` | Nearby and Saved lists, Known/Unknown filter, help sheet |
| `FinderView.swift` | Hot/cold finder screen with haptics |
| `DeviceInfoView.swift` | Device Info sheet and PDF export |
| `Components.swift` | Proximity avatar, rows, flat buttons, info rows, status screens, share sheet |

## Limits (iOS rules, not bugs)
- **Classic Bluetooth can't be scanned on iPhone.** iOS only lets apps discover Bluetooth **Low Energy** devices. Most modern gear (phones, Macs, TVs, headphones, watches, trackers) also advertises over BLE, so it still shows up. Old classic-only devices (some car kits and older speakers) won't. To see those, you'd need an Android version.
- iOS hides MAC addresses. Each device gets an ID that is unique to this iPhone instead.
- Phones and Macs rotate their Bluetooth address every few minutes for privacy, so the same device can appear twice for a moment.
- Distance is a rough estimate. Walls, bodies and phone orientation can change the signal a lot, so trust the trend more than the number.
- To tune the proximity scale, edit `Proximity.farthest` and `Proximity.closest` in `BluetoothDevice.swift`.

## Install with appdb
Every push of `BluetoothFinder.zip` runs the **Build IPA** action, which publishes an unsigned IPA here:
`https://github.com/hasansky34/Bluetooth/releases/download/latest/BluetoothFinder.ipa`
