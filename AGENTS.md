# Gmaps Calculate

SportWatch sample that reads the current location and is meant to show the distance to preset places. A splash page leads after 10 seconds to a "Find My Location" button, then to a list of 9 hard-coded places, then to a result page. The distance calculation is not connected to the result page yet (see below). No Google Maps or other map service is used. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.1.0(18) target, 5.0.0(12) compatible (`build-profile.json5`) |
| System modules | `@system.geolocation`, `@system.app`, `@system.file`, `@ohos.router` |
| Permissions | `ohos.permission.LOCATION` |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js` | Splash, moves on after 10 seconds |
| `entry/src/main/js/MainAbility/pages/findLocation/findLocation.js` | `geolocation.getLocation` with a 90 second timeout |
| `entry/src/main/js/MainAbility/pages/locationList/locationList.js` | The preset places (`locationData`) |
| `entry/src/main/js/MainAbility/pages/result/result.js` | Result page with its own unused haversine function |
| `entry/src/main/js/MainAbility/pages/common/calculateDistance.js` | Working `calculateDistance` (meters) and `formatDistance`; not imported yet |
| `entry/src/main/js/MainAbility/pages/common/common.js` | File reading helper, not used |
| `entry/src/main/js/MainAbility/i18n/en-US.json` | Page strings; there is no other language file |
| `entry/src/main/config.json` | App and module config: bundle name, page list, permission |

## Before it runs

- Location must be on and allowed on the watch. A failed or timed out request is only logged, and the page does not change.

## State of the distance flow

| Step | What the code does |
|---|---|
| Find location | Passes `lat1`, `long1` to the list page |
| Select a place | `selectLocation()` ignores the tapped item and passes `lat2`, `long2` as 0 and `log1` as undefined |
| Result | The HML binds the method `haversineDistance` as text; nothing calls it, and `distance` keeps its sample value |

To complete it, pass the tapped item's `lat` and `long` from the list, use the same names (`long1`, `long2`) on both pages, and call `calculateDistance` and `formatDistance` in the result page's `onInit`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch). Real coordinates need a physical watch.

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. Pages use `@system.*` and `@ohos.router`.
- Every page must be listed in `module.js[].pages` of `config.json`; the route is that exact string, including case.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
