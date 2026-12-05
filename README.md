<div align="center">

  <img src="app_icon.png" width="96" height="96" alt="Nexus Logo" style="border-radius: 20px;" />

  # Nexus

  <p align="center">
    <strong>Nexus — A free, ad-free cloud-synced daily planner, Pomodoro focus timer, and life-routine workspace for Android, built for work, personal goals, and seamless continuity.</strong><br />
    <span dir="rtl"><strong>نکسوس — پلنر روزانه و اپلیکیشن برنامه‌ریزی، تایمر تمرکز و پومودورو و مدیریت روتین با همگام‌سازی ابری امن برای کار، اهداف شخصی و تداوم در هر دستگاه.</strong></span>
  </p>

  <p align="center">
    <a href="https://github.com/rezagh-dev/Nexus/releases"><img src="https://img.shields.io/badge/Release-v1.1.0-00D2D3?style=flat-square" alt="Release v1.1.0" /></a>
    <a href="https://flutter.dev"><img src="https://img.shields.io/badge/Framework-Flutter-02569B?style=flat-square" alt="Flutter" /></a>
    <img src="https://img.shields.io/badge/Platform-Android%207.0%2B%20(minSdk%2024)-3DDC84?style=flat-square" alt="Android 7.0+ (minSdk 24)" />
    <img src="https://img.shields.io/badge/Access-Free%20to%20Use-10B981?style=flat-square" alt="Free to Use" />
  </p>

  <p align="center">
    <a href="https://nexusos.ir"><strong>Official Website &amp; Download (nexusos.ir)</strong></a> ·
    <a href="https://cafebazaar.ir/app/com.nexus.studyplanner"><strong>Cafe Bazaar</strong></a> ·
    <a href="https://github.com/rezagh-dev/Nexus/releases"><strong>GitHub Releases</strong></a> ·
    <a href="https://nexusos.ir/privacy/"><strong>Privacy Policy</strong></a> ·
    <a href="mailto:support@nexusos.ir"><strong>Support</strong></a>
  </p>

</div>

---

## About Nexus

**Nexus** is an all-in-one personal productivity workspace built for professionals, developers, creators, and students to structure daily tasks, sustain deep focus, and manage physical recovery routines. Designed around an offline-first architecture, Nexus works seamlessly on your device with no account required for local use—and when you want cross-device continuity, optional end-to-end cloud sync protects and synchronizes your workspace via your `NX-ID` and `NX-REC` recovery key.

---

## Core Features (v1.1.0)

* **Offline-First Daily Planner & Task Management**: Plan time-blocked sessions, duration-based tasks, and unscheduled checklist items with custom subject colors and daily quick notes. Operates 100% locally with zero account requirement.
* **Optional End-to-End Cloud Sync (`NX-ID` & `NX-REC`)**: Synchronize tasks, focus logs, routines, and progression seamlessly across devices. Protected with `HTTPS/TLS` transport, `bcrypt` credential hashing, and hardware-backed Android `Secure Storage` alongside a personal `NX-REC` recovery key.
* **Deep Focus Pomodoro Timer & Manual Logging**: Run structured Pomodoro intervals or open-ended focus sessions with background execution, custom alarm sounds, and full-screen lock-screen notifications—or log completed deep-work sessions manually at any time.
* **Routine & Wellness Tracking**: Optimize daily energy with interactive **90-minute ultradian sleep cycle** planning, **nutrition & macro tracking** (calories, protein, carbs, fats), and scheduled **medication & supplement reminders**.
* **Gamified Progression**: Earn XP from real completed focus sessions, climb through Levels and 8 rank tiers (*Bronze, Silver, Gold, Platinum, Diamond, Master, Grandmaster, and Legend*), maintain **Daily Streaks**, and protect your consistency with **Recovery Shields**.
* **Bilingual, Dual-Calendar & Dual-Theme**: Instant switching between **English (`EN`)** and **Persian (`FA`)**, native **Gregorian** and **Jalali (Solar)** calendars, and engineered **Obsidian Dark** and **Light** themes.

---

## Screenshots Gallery

### Obsidian Dark Mode

| Daily Planner | Focus Studio | Sleep &amp; Recovery | Nutrition &amp; Meds |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/en-dark/plan.jpg" width="200" alt="Nexus Dark Mode - Daily Planner" /> | <img src="screenshots/en-dark/focus.jpg" width="200" alt="Nexus Dark Mode - Focus Studio" /> | <img src="screenshots/en-dark/sleep.jpg" width="200" alt="Nexus Dark Mode - Sleep Cycles" /> | <img src="screenshots/en-dark/nutrition.jpg" width="200" alt="Nexus Dark Mode - Nutrition and Meds" /> |

| Monthly Trends | Deep Analytics | Legend Protocol |
| :---: | :---: | :---: |
| <img src="screenshots/en-dark/analytics-1.jpg" width="200" alt="Nexus Dark Mode - Monthly Trends" /> | <img src="screenshots/en-dark/analytics-2.jpg" width="200" alt="Nexus Dark Mode - Deep Analytics" /> | <img src="screenshots/en-dark/legend.jpg" width="200" alt="Nexus Dark Mode - Legend Protocol" /> |

### Light Mode

| Daily Planner | Focus Studio | Sleep &amp; Recovery | Nutrition &amp; Meds |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/en-light/plan.jpg" width="200" alt="Nexus Light Mode - Daily Planner" /> | <img src="screenshots/en-light/focus.jpg" width="200" alt="Nexus Light Mode - Focus Studio" /> | <img src="screenshots/en-light/sleep.jpg" width="200" alt="Nexus Light Mode - Sleep Cycles" /> | <img src="screenshots/en-light/nutrition.jpg" width="200" alt="Nexus Light Mode - Nutrition and Meds" /> |

| Monthly Trends | Deep Analytics | Legend Protocol |
| :---: | :---: | :---: |
| <img src="screenshots/en-light/analytics-1.jpg" width="200" alt="Nexus Light Mode - Monthly Trends" /> | <img src="screenshots/en-light/analytics-2.jpg" width="200" alt="Nexus Light Mode - Deep Analytics" /> | <img src="screenshots/en-light/legend.jpg" width="200" alt="Nexus Light Mode - Legend Protocol" /> |

---

## Tech Stack

* **Framework**: Flutter & Dart
* **State Management**: GetX
* **Local & Sync Architecture**: Offline-First On-Device Storage + Optional Cloud Sync (`NX-ID` / `NX-REC`)
* **Security**: `HTTPS/TLS` Transport, `bcrypt` Hashing, & Android `Secure Storage`
* **Native Integration**: Android Kotlin (`AlarmManager`, `WakeLock`, and Lock-Screen Window Flags)

---

## Installation

1. Visit the official website at [**nexusos.ir**](https://nexusos.ir) or open [**GitHub Releases**](https://github.com/rezagh-dev/Nexus/releases) to download **Nexus v1.1.0** for Android (`Android 7.0+` / `minSdk 24`).
2. Tap the downloaded APK on your device. If prompted, allow installation from your browser source.
3. Launch Nexus to start planning locally right away—or optionally enable cloud sync with your `NX-ID` and `NX-REC` key.

---

## Privacy & Author

* **Privacy Policy**: [nexusos.ir/privacy](https://nexusos.ir/privacy/)
* **Official Website**: [nexusos.ir](https://nexusos.ir)
* **GitHub**: [@rezagh-dev](https://github.com/rezagh-dev)
* **Email**: [r.ghazizadeh14@gmail.com](mailto:r.ghazizadeh14@gmail.com)

Designed and developed by **Reza Ghazizadeh**.
