# AstroDash


<!-- payhip-funnel -->
> **▶ Get AstroDash ready to use:** [Buy on Payhip — instant download](https://payhip.com/b/SENou?utm_source=github&utm_medium=readme&utm_campaign=AstroDash) · Support: amexsimoes@gmail.com
> Prefer building from source? This repo has you covered — see the install/build docs below.
<!-- /payhip-funnel -->

AstroDash is a native Android astronomy and space weather telemetry dashboard built with Jetpack Compose, Kotlin, Retrofit, and Material 3. It delivers real-time atmospheric and space science data streams optimized for modern Android displays.

## Features
- **Local Weather:** Live meteorological metrics and weather conditions for Singapore via Open-Meteo.
- **ISS Orbital Telemetry:** Real-time altitude, velocity, and geographic coordinates for the International Space Station.
- **Geomagnetic Kp Index:** Planetary K-index tracking via NOAA SWPC feeds.
- **Solar Wind (RTSW):** 1-minute solar wind proton speed and density telemetry.
- **Space Weather Alerts:** Active geomagnetic disturbance notifications.
- **Spaceflight News:** Curated space news feed with article thumbnails and direct external article links.
- **NASA TV Stream Link:** Quick-access link to official NASA video streams.
- **Corn Store Integration:** Dedicated branding and links to the Corn Store Index and Corn Store Android App.

## Tech Stack
- **UI:** Jetpack Compose, Material 3, LazyColumn widgets.
- **Networking:** Retrofit, OkHttp, Gson.
- **Image Loading:** Coil.
- **Platform:** Android (Targeting Oppo/ColorOS via Gradle & ADB).

## License
Distributed under the MIT License. See `LICENSE` for more information.

## Install

### Download an APK

Download the APK attached to a release on the
[Releases page](https://github.com/SimoesCTT/AstroDash/releases), transfer it to
your Android device if needed, and open it to install (you may need to allow
installing from your browser/file manager). Release-workflow APKs are unsigned unless the maintainer configures signing locally; a signed release build requires the maintainer's signing key.

### Build from source

Requirements: Android Studio, or JDK 17 plus the Android SDK.

```bash
git clone https://github.com/SimoesCTT/AstroDash.git
cd AstroDash
./gradlew assembleDebug
```

The debug APK is written under `app/build/outputs/apk/debug/`. You can also
open the project in Android Studio and run/build it from there.
