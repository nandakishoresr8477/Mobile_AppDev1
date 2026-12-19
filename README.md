# `app1_dev`

A lightweight Flutter application built for Android, iOS, and Web.

## Overview

- **Package name:** `app1_dev`
- **Version:** `0.1.0+1`
- **Dart SDK:** `^3.14.3`
- **Platforms:** Android, iOS, Web

## Project Structure

```text
menu_app/
├── lib/
│   └── main.dart            # Application entry point
├── assets/
│   └── fonts/               # Bundled custom fonts
├── android/                 # Android platform project
├── ios/                     # iOS platform project
├── web/                     # Web platform project
├── analysis_options.yaml    # Dart/Flutter lint configuration
└── pubspec.yaml             # Dependencies, metadata, and asset declarations
```

## Dependencies

- `flutter` (SDK)
- `material_ui` (`^1.1.0`)
- `google_fonts` (`^9.0.0`)
- `flutter_lints` (`^6.0.0`, dev dependency)

## Custom Fonts

Fonts declared in `pubspec.yaml`:

- `cnrcs` (`assets/fonts/cnrcs.otf`)
- `Baltime` (`assets/fonts/Baltime.ttf`)
- `Ohmanly` (`assets/fonts/Ohmanly.otf`)
- `TokyoMatcha` (`assets/fonts/Tokyo Matcha.ttf`)

> **Note:** `assets/fonts/` also contains `Baltime.otf` and `Tokyo Matcha.otf`, which are not currently registered in `pubspec.yaml`.

## Getting Started

1. Ensure Flutter is installed and meets the Dart SDK constraint (`^3.14.3`).
2. Fetch dependencies:
   ```sh
   flutter pub get
   ```
3. Run the app:
   ```sh
   flutter run
   ```
4. Run static analysis:
   ```sh
   flutter analyze
   ```
