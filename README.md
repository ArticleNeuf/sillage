<h1 align="center">
  <img src="https://raw.githubusercontent.com/Isoloir/.github/main/profile/banners/sillage.png" width="100%" alt="Sillage">
</h1>

**Sillage** <samp>/si.jaʒ/</samp> · French for *the wake of a boat*

Bring rides, runs and dives to your iPhone over Bluetooth. Sillage connects directly to your
bike computer, watch or dive computer, so you can sync an activity and inspect the route offline.

Sillage keeps your logbook on your iPhone. You can also save workouts to Apple Health.
Plan your next outing without creating an account.

[Try the demo](#try-the-demo) · [Privacy](#where-your-data-goes) · [Build from source](#build-from-source)

## Try the demo

Open **Devices** and choose **View a demo** to explore the logbook without connecting a device.
You can also turn on demo mode in **Settings → Dev**.

Search your activities, filter by sport and explore the maps and charts. To plan the next ride,
import a GPX route or build a structured workout.

## Supported devices

Features vary by model.

| Device | Models | What you can do |
| --- | --- | --- |
| iGPSport | BSC, iGS, BiNavi | Sync rides, adjust settings, manage sensors and send routes |
| Garmin | Forerunner, Edge, fēnix, Venu, Instinct and others | Sync activities and send routes and workouts |
| Shearwater | Peregrine, Perdix, Petrel, Teric | Review dive logs, depth profiles and gas mixes |

## Where your data goes

Sillage stores your activities on your iPhone. Syncing with your devices works offline.
You choose whether to write workouts to Apple Health or connect Strava and intervals.icu.
See the [privacy policy](AppStore/privacy.md#sillage--privacy-policy) for details.

## Build from source

Sillage uses Swift 6 and SwiftUI, targets iOS 26 or later and has no external package dependencies.
Open `Sillage.xcodeproj` in Xcode or build for the simulator from the repository root.

```sh
xcodebuild -project Sillage.xcodeproj -scheme Sillage \
  -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

Xcode keeps the project folders in sync with the file system.

- [Shared](Shared) contains the device drivers, Bluetooth protocols, FIT reader, training plans, integrations and assets.
- [iOS](iOS) contains the interface and the launch animation in [Wake.metal](iOS/Wake.metal).
- [Design](Design) contains the original artwork and [MakeIcon.swift](Design/MakeIcon.swift), which generates the icon and launch images.
- [AppStore](AppStore) contains the store listing and privacy policy.

### Debugging

At launch, debug builds test the encoders and decoders against real iGPSport, Garmin GFDI,
Shearwater and FIT samples. Launch with `-sillageAutotest` to check settings, sensors and
sync when an iGPSport computer connects. The Bluetooth log is in `Documents/Journal.log`.

Use `-splashFreeze 0.6` to pause the launch animation at 0.6 seconds.

## License and credits

Sillage is licensed under the [GNU Affero General Public License, version 3 only](LICENSE) (`AGPL-3.0-only`).

It incorporates protocol and implementation work from two projects.

- [Gadgetbridge](https://codeberg.org/Freeyourgadget/Gadgetbridge) (AGPL-3.0) covers iGPSport, Garmin GFDI, FIT transfers and GPX-to-FIT course conversion.
- [libdivecomputer](https://github.com/libdivecomputer/libdivecomputer) (LGPL-2.1) covers the Shearwater protocol and dive data format.

The iGPSport, Garmin, Shearwater, Strava, Komoot and intervals.icu names and logos belong
to their respective owners. Sillage is independent of these brands.

---

[Isoloir](https://github.com/Isoloir) · 03 · Sport · [Manifeste](https://github.com/Isoloir/.github#readme)
