# How To Build Typed Int Arrays

HarmonyOS smart watch codelab about typed integer arrays and binary buffers in ArkTS. A lesson index opens five screens that all read one shared 16-byte `ArrayBuffer`: signed vs unsigned bytes (`Int8Array`/`Uint8Array` plus `util.types` checks), 16- and 32-bit views with `DataView` little- vs big-endian reads, bytes decoded to text (`util.TextEncoder`, `util.TextDecoder` UTF-8 and UTF-16LE), a 16x16 RGBA `Uint8ClampedArray` drawn on a `Canvas` with `putImageData` (invert and brighten filters show clamping), and `collections.Array.concat` over `collections.ConcatArray` vs joining typed arrays with `.set()`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single `@Entry` page hosting a `Navigation` stack |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkTS (`util`, `collections`), ArkUI (`Canvas`, `Navigation`), Basic Services Kit (`BusinessError`) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio wearable simulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; maps route names to `NavDestination` builders and pushes the lesson index on first appear |
| `entry/src/main/ets/pages/RouteBuilders.ets` | One `@Builder` per route wrapping each lesson in a `NavDestination` |
| `entry/src/main/ets/pages/LessonIndex.ets` | Lesson list (L1 to L5) |
| `entry/src/main/ets/pages/BytesLesson.ets`, `WidthSignLesson.ets`, `TextLesson.ets`, `PixelsLesson.ets`, `ConcatLesson.ets` | The five lessons |
| `entry/src/main/ets/binary/SamplePayload.ets` | The shared 16-byte buffer and its typed views (`asUint8`, `asInt16`, `asUint32` ...) |
| `entry/src/main/ets/binary/TypedArrayInspector.ets` | Hex formatting and `util.types` predicates |
| `entry/src/main/ets/binary/TextCodec.ets` | UTF-8 encode/decode, UTF-16LE decode of a `Uint16Array` |
| `entry/src/main/ets/binary/PixelBuffer.ets` | RGBA grid builder, invert, brighten |
| `entry/src/main/ets/binary/ConcatDemo.ets` | `collections.Array.concat` vs `Int16Array` allocate-and-`set` |
| `entry/src/main/ets/common/constants/LessonRoutes.ets` | Route names |
| `entry/src/main/ets/common/util/AppNavigator.ets` | Keeps the `NavPathStack` in `AppStorage` for push/pop from any component |
| `entry/src/main/ets/common/components/` | `LessonScaffold` (header, back button), `ByteRow`, `TakeawayCard` |

## How the lessons work

- Every view in `SamplePayload.ets` wraps the same `ArrayBuffer`, so the lessons show different readings of identical bytes. Do not copy the buffer when adding a view, or the lesson point is lost.
- Routes are plain strings in `LessonRoutes`; a new lesson needs a route constant, a builder in `RouteBuilders.ets`, a branch in `Index.pageMap` and an entry in `LessonIndex.ets`. `main_pages.json` lists only `pages/Index`.
- `collections.Array<T>` needs a Sendable `T` and the `(first, ...rest)` constructor; built-in typed arrays have no `concat`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
