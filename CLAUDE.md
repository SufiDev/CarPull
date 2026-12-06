# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

CarPull is a carpooling app ("get to work on time, save on gas") built with Kotlin Multiplatform + Compose Multiplatform. Targets: Android, iOS, web (JS and Wasm). Package root: `com.sufidev.carpull`.

## Commands

```bash
./gradlew :androidApp:assembleDebug              # build Android app
./gradlew :androidApp:installDebug               # install on device/emulator
./gradlew :webApp:jsBrowserDevelopmentRun        # run web app (JS target)
./gradlew :webApp:wasmJsBrowserDevelopmentRun    # run web app (Wasm target)
./gradlew :shared:generateCommonMainCarPullDatabaseInterface  # regenerate SQLDelight code after editing .sq

# Tests (commonTest is set up but no tests exist yet)
./gradlew :shared:allTests
./gradlew :shared:testAndroidHostTest --tests "com.sufidev.carpull.SomeTest"   # single test, Android host
./gradlew :shared:jsTest / :shared:wasmJsTest / :shared:iosSimulatorArm64Test
```

iOS: open `iosApp/iosApp.xcodeproj` in Xcode; it consumes the `Shared` static framework produced by `:shared`.

### Backend

There is no real backend. The app calls `GET {baseUrl}/trips` on port 3030, and `mockdb.json` (top-level `trips` and `users` collections) is shaped for a `json-server`–style mock, e.g. `npx json-server mockdb.json --port 3030`. Base URLs are set per platform in the DI init: `http://10.0.2.2:3030` on Android (emulator → host loopback), `http://localhost:3030` on JS.

## Architecture

Modules: `shared` (all logic and UI), `androidApp` (thin `MainActivity`), `webApp` (JS/Wasm entry points + `index.html`), `iosApp` (SwiftUI wrapper calling `MainViewControllerKt.MainViewController()`).

Data flow, all in `shared/src/commonMain`:

`App()` composable → `MainViewModel` (`StateFlow` of `TripsScreenState`) → `CarPullSDK.getTrips(forceReload)` → returns cached rows from `Database` (SQLDelight) unless empty or `forceReload`, otherwise fetches via `CarPullApi` (Ktor + kotlinx.serialization) and rewrites the cache.

Key points that span multiple files:
- **DI (Koin) is bootstrapped per platform, asynchronously.** `CarPullSDK.create` is `suspend` because driver creation is suspend (web driver needs async schema creation). Each platform has an `initialize*Dependencies()` that starts Koin with a platform module providing `DatabaseDriverFactory`, builds the SDK, then loads `commonModule(api, sdk)`. `App()` pulls `MainViewModel` from `KoinPlatform.getKoin()`, so DI must be initialized before `App()` is composed. Currently only Android (`androidMain/AppModule.kt`) and JS (`jsMain/JsAppModule.kt`) do this; the iOS (`MainViewController`) and Wasm (`webApp/src/wasmJsMain/Main.kt`) entry points call `App()` without initializing Koin.
- **SQLDelight is configured with `generateAsync = true`** (required for the web worker driver). Queries use `awaitAsList()` etc. from async-extensions; Android/iOS drivers wrap the schema with `.synchronous()`. Schema lives in `shared/src/commonMain/sqldelight/com/sufidev/carpull/db/CarPullDataBase.sq` → generated `CarPullDatabase`.
- **Web DB** runs sql.js in a Web Worker (`@cashapp/sqldelight-sqljs-worker`). `webApp/webpack.config.d/sqljs-config.js` copies `sql-wasm.wasm` and stubs Node modules; the npm worker package version is tied to the `sqlDelight` version in `gradle/libs.versions.toml`. The sqldelight web driver is only wired into `jsMain`, not `wasmJsMain`.
- **Cache is partial:** `Database.clearAndCreateTrips` only writes the `Trip` table, not `User`/`TripPassenger`, so trips read back from cache have empty passenger lists.
- Trip times (`tripStart`/`tripEnd`) are display strings (e.g. "today at 08:00"), not timestamps.
- **Android 17+ (API 37)** requires the runtime `android.permission.ACCESS_LOCAL_NETWORK` permission to reach the local mock server; `MainActivity` requests it before initializing dependencies and falls back to offline (cache-only) if denied.

Dependency versions are managed in `gradle/libs.versions.toml`. JVM target is 11.
