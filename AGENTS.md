# How To Build Cross Device Continuation

HarmonyOS smart watch codelab for the receiving side of cross-device migration (continuation) with quick start: the ability declares a `continueType` ending in `_ContinueQuickStart`, so the target renders a loading dial at once, listens for `continueManager.on('prepareContinue')`, and shows the migrated route leg ("Leg N") when the data arrives. `onContinue` packs the same `leg` value on the source side. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Compatible HarmonyOS 6.0.1(21), target 6.1.1(24) (`build-profile.json5`) |
| Kits | Ability Kit (`continueManager`, `UIAbility` continuation callbacks), Basic Services Kit, Performance Analysis Kit (`hilog`) |
| Permissions | `ohos.permission.DISTRIBUTED_DATASYNC` (declared with reason `continue_reason`; not requested at runtime in code) |
| Continuation | `EntryAbility`: `"continuable": true`, `continueType: ["routeGuide_ContinueQuickStart"]` |
| Bundle name | `com.hmosdemos.wearable.how_to_build_cross_device_continuation` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | `PREPARE_CONTINUATION` launch sets `AppStorage` `quickStart` and returns; `CONTINUATION` launch (in `onCreate` or `onNewWant`) restores `want.parameters.leg` into `AppStorage` `leg`; `onContinue` writes `leg` and returns `AGREE` |
| `entry/src/main/ets/pages/Index.ets` | Registers and unregisters `prepareContinue`; spinner until `ContinueStateCode.SUCCESS`, then `Leg N`; shows error codes |
| `entry/src/main/module.json5` | `continuable`, `continueType`, permission |

## How continuation works

- Quick start launches the target twice: first with `LaunchReason.PREPARE_CONTINUATION` (no data yet), then with `CONTINUATION` carrying the `want` parameters.
- The source and target must be the same bundle, signed with the same certificate, logged in to the same Huawei ID, with Bluetooth and Wi-Fi on, and `DISTRIBUTED_DATASYNC` granted. The `continueType` must match on both sides.
- There is no UI to change the route leg; the source always sends the `AppStorage` value, which defaults to 1.
- On a normal launch (not a migration) the page stays on the spinner with "Preparing".

## Before it runs

- Two devices that both run this app; with only `wearable` in `deviceTypes`, a phone source needs its own build with `phone` added.
- `DISTRIBUTED_DATASYNC` is a user-granted permission; grant it in settings or add a runtime request before testing.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the device UDIDs.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Install on both devices, open the app on the source, then trigger migration from the target's recent-tasks dock. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Always pair `continueManager.on` with `off` in `aboutToDisappear`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
