# LocalNetworkVideoPlayer

Smart wearable (HarmonyOS watch) video player that plays four bundled rawfile videos or any video URL typed in, on an `XComponent` surface driven by a singleton `AVPlayer` state machine. Controls cover play/pause, stop, previous/next, speed, loop mode and seeking on a circular progress ring; the crown and a right-half swipe change volume, a left-half swipe changes window brightness. It keeps playback history and favorites in Preferences, exposes an AVSession for system controls and starts an audio continuous task while playing. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, MVVM (`viewmodel/`, `services/`), one `Navigation` with a `navDestination` builder in `Index.ets` |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Bundle | `com.hmosdemos.wearable.local_network_video_player` |
| Kits | Media Kit (`AVPlayer`), AVSession Kit, Audio Kit, Background Tasks Kit, ArkData (Preferences), ArkUI (`window`, `display`, crown events), Ability Kit, Core File Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.KEEP_BACKGROUND_RUNNING` |
| Languages | `en_US`, `tr_TR`, `zh_CN` string resources |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads history, inits `AVPlayerService` and `AVSessionService`, releases them on destroy |
| `entry/src/main/ets/pages/Index.ets` | `ArcList` menu, `Navigation` stack and `PageMap` builder for all pages |
| `entry/src/main/ets/pages/LocalVideoPlayer.ets` | Rawfile list (`huawei_video_1..4.mp4`) and player |
| `entry/src/main/ets/pages/NetworkVideoPlayer.ets` | URL `TextInput` and streaming player |
| `entry/src/main/ets/pages/HistoryPage.ets`, `FavoritesPage.ets`, `SettingsPage.ets` | History, favorites, speed/loop/language/clear history |
| `entry/src/main/ets/services/AVPlayerService.ets` | Singleton `AVPlayer` state machine (url, fd, rawfile sources), speed, loop, volume |
| `entry/src/main/ets/services/AVSessionService.ets` | AVSession with play, pause, seek, stop, next, previous callbacks |
| `entry/src/main/ets/services/VideoHistoryService.ets` | History and favorites persisted with Preferences |
| `entry/src/main/ets/view/VideoPlayer.ets` | `XComponent` surface, control overlay, `onDigitalCrown` volume |
| `entry/src/main/ets/view/BrightnessGesture.ets`, `VolumeGesture.ets`, `ProgressSlider.ets` | Swipe gestures and circular seek ring |
| `entry/src/main/ets/common/utils/BackgroundUtil.ets` | `AUDIO_PLAYBACK` continuous task on play, stopped on pause/stop |
| `entry/src/main/ets/common/constants/` | Preference keys, limits, XComponent id, volume and brightness steps |
| `entry/src/main/resources/rawfile/` | Four bundled MP4 files (about 24 MB) |

## Gotchas

- `EntryAbility` in `module.json5` declares no `backgroundModes`, so `startBackgroundRunning(AUDIO_PLAYBACK)` is expected to fail; add `"backgroundModes": ["audioPlayback"]` if background playback is needed.
- The language setting is saved to Preferences but never applied to the app's locale.
- `AVPlayerService` is a singleton shared by both player pages; release or reset it through the service, not by creating new players.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use automatic signing or a manual profile with the watch UDID.
3. Build: `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable). Network playback needs internet on the watch; crown volume needs a real device.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Add every new string to all three locales (`en_US`, `tr_TR`, `zh_CN`) and `base`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
