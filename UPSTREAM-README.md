<div align="center">

<img src="Logo.png" alt="SpotyHi" width="160" />

# SpotyHi Mobile (Android)

**Android phone, TV and Wear OS clients of SpotyHi**

</div>

This repository holds the Android side of SpotyHi: the phone app (`app/`), the
Android TV app (`tv/`), the Wear OS app (`wearos/`), the shared Kotlin
Multiplatform code they build on (`shared/`, `sharedUi/`) and the JNI audio
work in `native/`. The backend the apps talk to lives in `backend/`.

## Build

Requirements: JDK 17 and the Android SDK (set `ANDROID_HOME` or write
`local.properties` with `sdk.dir=...`).

```bash
./gradlew assembleDevDebug     # dev APK
./gradlew assembleProdRelease  # signed release APK (needs keystore.properties)
./gradlew testDevDebugUnitTest # unit tests
```

Release signing reads `keystore.properties` (see `keystore.properties.example`).

## CI

- `check.yml` - tests and a dev APK on every push / pull request.
- `android.yml` - signed release APK.
- `tv.yml` - the TV build.
- `deploy-backend.yml` - deploys `backend/`.

## Credit and license

SpotyHi is built on [BitChord](https://github.com/kushagrasinghx/BitChord)
by Kushagra Singh and contributors. The original project README is kept in
[`UPSTREAM-README.md`](UPSTREAM-README.md). Licensed under GPL-3.0 (see
[`LICENSE`](LICENSE)); this project is not affiliated with YouTube or Google.
