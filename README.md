<div align="center">

# MyClock

**A full-screen landscape clock for Android with a flip display, stopwatch, timer, alarms and calendar.**

<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
<img src="https://img.shields.io/badge/Android-34A853?style=flat-square&logo=android&logoColor=white" alt="Android" />

[Download APK](https://github.com/Aarush47/MyTime/raw/main/MyClock.apk) · [Features](#features) · [Build from source](#build-from-source)

</div>

---

## Features

| Tab | What it does |
|---|---|
| **Clock** | Flip-style digits with seconds and AM/PM |
| **Stopwatch** | Custom-drawn analog dial with lap records alongside |
| **Timer** | Countdown timer |
| **Alarm** | Multiple labelled alarms with repeat days, sound and vibration |
| **Calendar** | Month view with today highlighted |

## Install

1. Download [MyClock.apk](https://github.com/Aarush47/MyTime/raw/main/MyClock.apk) on your Android device (7.0 or later).
2. Allow installs from unknown sources if Android asks.
3. Open the file, and grant the notification and alarm permissions so alarms can ring.

## Build from source

```bash
git clone https://github.com/Aarush47/MyTime.git
cd MyTime
./gradlew installDebug
```

## Under the hood

- Fragments with ViewPager2 for the tabs
- Canvas drawing for the analog stopwatch
- AlarmManager and broadcast receivers for exact alarms
- Min SDK 24, target SDK 36

The `lib/` folder holds a separate Flutter version inspired by iPhone StandBy. See [HOW_TO_RUN.md](HOW_TO_RUN.md).

## License

Available for personal and educational use.

---

<div align="center">

Built by [Aarush Yadav](https://github.com/Aarush47) · [Portfolio](https://aaarushyadav.me)

</div>
