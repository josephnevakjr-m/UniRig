# Bluetooth Scanner — Design (short)

Date: 2026-12-16
Status: approved

## Intent

An Android app that shows the Bluetooth devices broadcasting around you and
says what kind of device each one is (phone, earbuds, watch, tracker, …),
working with no internet connection at all. Likely uses: curiosity about
what is broadcasting nearby, or noticing something like an unknown tracker,
including in places with no signal.

## Goals

- Live list of nearby Bluetooth Low Energy (BLE) devices, found by listening
  to the announcements they already broadcast.
- Listen-only: the app never disturbs or disconnects anyone's Bluetooth (see
  below).
- A guessed device type for each, from what the device itself broadcasts.
- Works fully offline: every lookup table is bundled in the app.
- Nothing leaves the phone.

## Non-goals

- Connecting to or pairing with devices.
- Classic Bluetooth discovery, so older Classic-only devices (some car kits,
  old speakers) aren't listed.
- Saving history between app launches, exporting, accounts, cloud anything.
- Tracker alerts or following-detection (trackers are labelled as a type,
  nothing more).
- Merging a phone's rotating random addresses into one device.
- iPhone, desktop or web versions.

## Anti-goals

- Requesting the INTERNET permission (the app must be unable to go online).
- Any third-party SDK, analytics or crash reporter.
- Anything that could disturb or disconnect nearby Bluetooth: connecting,
  pairing, advertising, Classic discovery, or switching Bluetooth on or off.

## Approaches considered

1. **Native Android app (Kotlin + Jetpack Compose)** — picked. Sees BLE and
   Classic devices, gets Classic device class and full advertisement data,
   so the best type detection. Installed from an APK.
2. **Desktop app (Python + bleak)** — easiest to build and test in the cloud
   box, but runs on a laptop, not a phone; BLE only on most platforms.
3. **iPhone app (Swift + CoreBluetooth)** — BLE only, addresses hidden, and it
   needs a Mac with Xcode to build; can't be built here.

A web page is ruled out: browsers can't passively scan for nearby devices.

## The app as approved

- **Main screen:** asks for the Nearby Devices and Location permissions (see
  the planning note below), then starts scanning. Live list sorted by signal strength,
  strongest first. Each row: icon + guessed type (phone, earbuds/headphones,
  watch, fitness band, tracker, speaker, car, computer, TV, keyboard/mouse,
  beacon, unknown), broadcast name if any, maker, signal bar with rough
  distance (very close / nearby / far), and "seen Ns ago". Devices that
  stop broadcasting fade out after about a minute.
- **Top of screen:** count of active devices, filter chips by type, and a
  pause / resume scanning button.
- **Device detail:** tap a row to see everything it broadcast, which clue the
  type guess came from, and how long it's been in range.
- **Privacy:** no internet permission, no account, nothing kept after the app
  closes.
- **Known quirk (accepted):** phones rotate their Bluetooth address about every
  15 minutes, so one phone can briefly appear twice.

## Planning note (changed after approval)

Android hides iBeacon and Eddystone adverts from apps that scan without
location access. Google Find My trackers use Eddystone, so skipping location
would hide a whole class of trackers. The app therefore asks for Location
permission on every Android version, and Location must be switched on while
scanning, or Android delivers no results at all. The app shows a banner
explaining this and never reads or stores the phone's location.

## Listen-only (requested after approval)

The app must not disturb or disconnect nearby Bluetooth activity.

- It only runs a BLE scan, in Android's balanced mode, and only while the app
  is on screen.
- It does not request `BLUETOOTH_CONNECT` or `BLUETOOTH_ADVERTISE`, so on
  Android 12+ the system itself prevents it from connecting, pairing or
  advertising.
- No Classic discovery. It pages nearby discoverable devices to ask their
  names, and can make the phone's own Bluetooth audio stutter.
- It never switches Bluetooth on or off. When Bluetooth is off, it sends the
  user to Bluetooth settings.
- A unit test fails the build if code that connects, pairs, advertises,
  discovers or toggles Bluetooth is ever added.
- Standard BLE scanning may send a scan request to a device that offers
  extra announcement data. That is normal Bluetooth behaviour, which every
  phone does, and it doesn't affect anyone's connections.

## Constraints

- The build machine has no Bluetooth radio: identification logic is tested
  with unit tests on recorded / synthetic advertisement data; the user is the
  first to run the app against real devices.
- Building needs the Android SDK (downloaded from dl.google.com).
- Lives in its own folder (`bluetooth-scanner/`) in this repository, separate
  from the UniRig code.

## Left to the builder

- Exact classification rules and their priority order (Classic device class,
  BLE appearance, service UUIDs, manufacturer data patterns, name keywords).
- Which subset of the Bluetooth SIG company-ID and service-UUID lists to
  bundle, and in what format.
- Minimum Android version, icons, colours, distance thresholds.
- Project layout, Gradle setup and test structure.
