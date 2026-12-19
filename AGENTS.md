# Diabetes Tracker App

HarmonyOS smart watch app for people with diabetes. On first launch the user registers a profile (name, diabetes type, daily insulin need, daily medication), stored with Preferences; after that an `ArcList` menu opens "Add Measurement" (type, unit, value, notes, saved to a relational store) and "Diabetic Metrics" (all measurements, newest first). At startup the app asks for notification permission and publishes a daily alarm reminder through the reminder agent. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map (`NavPathStack` provided by `SplashScreen`) |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `promptAction`), Ability Kit (`wantAgent`), Background Tasks Kit (`reminderAgentManager`), Notification Kit, Sensor Service Kit (`vibrator`), ArkData (`@ohos.data.relationalStore`, `@ohos.data.preferences`) |
| Permissions | `ohos.permission.PUBLISH_AGENT_REMINDER`, `ohos.permission.KEEP_BACKGROUND_RUNNING`, `ohos.permission.INTERNET`, `ohos.permission.VIBRATE` (`entry/src/main/module.json5`) |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/SplashScreen`; keeps the ability context in `GlobalContext` (`getGlobalContext()`) |
| `entry/src/main/ets/pages/SplashScreen.ets` | Entry page: inits Preferences, requests notifications, publishes the reminder, routes to `RegistrationPage` or `Index` |
| `entry/src/main/ets/pages/RegistrationPage.ets` | Profile form, saved with `saveUser` |
| `entry/src/main/ets/pages/Index.ets` | Round `ArcList` menu built from `data/MainMenuItems.ets` |
| `entry/src/main/ets/pages/MeasurementPage.ets` | New measurement form |
| `entry/src/main/ets/pages/UserPage.ets` | Measurement list |
| `entry/src/main/ets/services/NotificationService.ets` | Daily alarm reminder (14:50, every day) and notification permission request |
| `entry/src/main/ets/utils/DataManager.ets` | RDB store `DiabetesTracker.db`, table `measurements` |
| `entry/src/main/ets/utils/PreferencesManager.ets` | Preferences file `diabetes_pref`, key `current_user` |
| `entry/src/main/ets/types/` | `User`, `Measurement`, `MainMenuItem` interfaces |
| `entry/src/main/resources/base/profile/route_map.json` | `Navigation` routes: `Index`, `MeasurementPage`, `RegistrationPage`, `UserPage` |

## Data model

- `User` lives as one JSON string in Preferences; there is no login, "registration" only checks that a user exists.
- `measurements` columns: `id`, `type`, `value` (REAL), `unit`, `timestamp`, `date` (`dd.MM.yyyy HH:mm`), `notes`. `getAllMeasurements` reads `value` with `getLong`.
- `DataManager` and the Preferences helpers swallow errors and return `false`, `null` or `[]`; failures are silent.
- The reminder time is hard-coded in `sendDailyMeasurementNotification` (`hour: 14`, `minute: 50`), and it is published again on every launch.

## Before it runs

- The `wantAgent` in `NotificationService.ets` uses the bundle name `com.hmosdemos.wearable.diabetesTracker`, while `AppScope/app.json5` declares `com.hmosdemos.wearable.diabetes_tracker`. Keep them in sync if the reminder should open the app.
- Reminders and notifications need a real watch; the README states the app does not work in the Previewer or emulator.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (the README names 5.1.0.828 SP1).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
