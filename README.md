# 🎬 MyApplication — Android TV Media Browser

A Leanback-based Android TV application for browsing and playing video content, built with Kotlin and Android's TV-optimized UI components.

---

## Overview

MyApplication is a native Android TV app that provides a lean-back browsing experience for media content. It features card-based navigation, video detail screens, playback controls, and error handling — all optimized for the big screen and remote control input.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI Framework | Leanback (Android TV) |
| Build System | Gradle (Kotlin DSL) |
| Playback | ExoPlayer / MediaSession |

---

## Features

- **Card-based browsing** — Browse media in a horizontally scrolling card layout
- **Detail screens** — Full media details with playback actions
- **Video playback** — Integrated player with transport controls
- **Error handling** — Graceful error fragments for failed loads
- **TV-optimized** — Designed for D-pad / remote control navigation

---

## Getting Started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (latest stable)
- Android TV emulator or physical device
- JDK 17+

### Build & Run

```bash
# Clone the repository
git clone https://github.com/mohamedyyy599-hue/android-my-application.git

# Open in Android Studio
# File → Open → select the project root

# Or build from CLI
./gradlew assembleDebug
```

---

## Project Structure

```
├── app/src/main/
│   ├── java/com/example/myapplication/
│   │   ├── MainActivity.kt           # Entry point
│   │   ├── MainFragment.kt           # Leanback browse fragment
│   │   ├── Movie.kt                  # Data model
│   │   ├── MovieList.kt              # Sample data
│   │   ├── CardPresenter.kt          # Card rendering
│   │   ├── DetailsActivity.kt        # Detail screen
│   │   ├── DetailsDescriptionPresenter.kt
│   │   ├── VideoDetailsFragment.kt
│   │   ├── PlaybackActivity.kt       # Video player
│   │   ├── PlaybackVideoFragment.kt
│   │   ├── BrowseErrorActivity.kt    # Error handling
│   │   └── ErrorFragment.kt
│   └── res/                           # Layouts, drawables, values
├── build.gradle.kts
└── settings.gradle.kts
```

---

## License

MIT
