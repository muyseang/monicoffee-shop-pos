# Moni Coffee — Android Client App

Native Android app (Kotlin) for Moni Coffee customers: browse the menu, order for dine-in or pickup, pay by KH QR and track the order until it is ready. All data comes from the Moni Coffee Django backend in [`../backend`](../backend).

## Deliverables in this folder

| Requirement | File |
|---|---|
| Android Native source (`.kt`) | [`app/src/main/java/com/monicoffee/pos/`](app/src/main/java/com/monicoffee/pos/) |
| Mobile build (`.apk`) | [`apk/MoniCoffee-v1.0.apk`](apk/MoniCoffee-v1.0.apk) |
| Android dependencies (`build.gradle`) | [`build.gradle.kts`](build.gradle.kts), [`app/build.gradle.kts`](app/build.gradle.kts), [`settings.gradle.kts`](settings.gradle.kts) |
| UI design: Figma link and feature note | [`docs/FEATURES.md`](docs/FEATURES.md) |
| Client User Guide (PDF) | [`docs/Client-User-Guide.pdf`](docs/Client-User-Guide.pdf) |
| Installation & Deployment Guide, mobile app (PDF) | [`docs/Android-Installation-Guide.pdf`](docs/Android-Installation-Guide.pdf) |
| Test cases and test report (PDF) | [`docs/Android-Test-Report.pdf`](docs/Android-Test-Report.pdf) |
| Code layout and API usage notes | [`UI-NOTES.md`](UI-NOTES.md) |
| Screenshots used in the guides | [`docs/images/`](docs/images/) |

## Versions used

| Tool | Version |
|---|---|
| Kotlin | 2.0.21 |
| Android Gradle Plugin | 8.7.3 |
| Gradle (wrapper) | 9.0.0 |
| Android SDK — compile SDK | 35 (Android 15) |
| Android SDK — target SDK | 34 (Android 14) |
| Android SDK — minimum SDK | 24 (Android 7.0) |
| Java | Compiled for Java 17; built with JDK 21 (Temurin 21.0.10) |
| Android Studio | Ladybug (2024.2) or newer (needed for Android Gradle Plugin 8.7) |
| Third-party libraries | None — Android platform APIs only |

App version: **1.0** (version code 1), package `com.monicoffee.pos`.

## Run the whole system

1. **Start the backend** — follow [`../backend/README.md`](../backend/README.md) (MySQL, `pip install -r requirements.txt`, `python manage.py migrate`, `python manage.py seed_demo`). To let a real phone connect, start it with:
   ```sh
   python manage.py runserver 0.0.0.0:8000
   ```
   and add the computer's IP address to `ALLOWED_HOSTS` in `backend/.env`.
2. **Install the app** — either install [`apk/MoniCoffee-v1.0.apk`](apk/MoniCoffee-v1.0.apk) on a phone or emulator, or open this `android` folder in Android Studio and press **Run**.
3. **Point the app at the server** — on the login screen, **long-press the "Moni Coffee" title**, enter the server address and tap **Save**:
   - Android emulator on the same computer: `http://10.0.2.2:8000`
   - Real phone on the same Wi-Fi: `http://<computer's IP address>:8000`

   The built-in default is set in [`core/AppConfig.kt`](app/src/main/java/com/monicoffee/pos/core/AppConfig.kt) (`DEFAULT_SERVER`).
4. **Sign in** with the demo customer phone number `012345678`, or sign up with a new number. The code is confirmed by the shop's SMS Forwarder phone (see the Client User Guide).

Full step-by-step instructions, including troubleshooting, are in the [Installation Guide](docs/Android-Installation-Guide.pdf).

## Build from source

```sh
cd android
./gradlew :app:assembleRelease :app:lintRelease
```

The APK is written to `app/build/outputs/apk/release/app-release.apk`. Release builds are signed with the standard Android debug key so they install directly for testing and grading; a Play Store release would use the shop's own signing key.

For a debug build: `./gradlew :app:assembleDebug` (`app/build/outputs/apk/debug/app-debug.apk`).
