# Cafe Menu (`app1_dev`)

A simple Flutter application that displays a scrollable **Cafe Menu** with styled cards for each item, description, and price.

## Overview

- **Package name:** `app1_dev`
- **Version:** `0.1.0+1`
- **Dart SDK:** `^3.14.3`
- **Platforms:** Android, iOS, Web

## Features

- Centered red `AppBar` with the custom `cnrcs` font (`Cafe Menu`).
- Scrollable `ListView` of menu item cards featuring rounded corners, subtle drop shadows, bold titles, descriptions, and prices in Rupees.
- Bundled custom fonts under `assets/fonts/`.

## Menu Items

| Item | Description | Price |
| --- | --- | --- |
| Paneer Noodles | Chinese Style Made With Donglee's Guidance! | 100 Rupees |
| Mushroom Noodles | Indian Style Made With Chef Damu's Love! | 100 Rupees |
| Ketchup | Heinz Original | 10 Rupees |
| Fresh Mayo | just blended mayo,but orignal taste! | 30 Rupees |
| Mushroom Stew | Tahiti Style Made With Dutch's Money! | 1000 Rupees |
| Fresh Lemonade | Farm Style Made With Water and Fresh Lemons! | 80 Rupees |
| Hot Chilly Noodles | Korean Style Made With ASA's Guidance! | 100 Rupees |
| Ocean Noodles | American Style Made With Aquaman's Guidance! | 100 Rupees |
| Death Chip | taste once! | 230 Rupees |
| Tea | The Regular Normal Tea.... | 25 Rupees |

## Project Structure

```text
menu_app/
├── lib/
│   └── main.dart            # App entry point and Cafe Menu UI
├── assets/
│   └── fonts/               # Custom font files (Baltime, Ohmanly, Tokyo Matcha, cnrcs)
├── android/                 # Android platform project
├── ios/                     # iOS platform project
├── web/                     # Web platform project
├── analysis_options.yaml    # Dart/Flutter lint configuration
└── pubspec.yaml             # Dependencies, metadata, and font declarations
```

## Dependencies

- `flutter` (SDK)
- `material_ui` (`^1.1.0`) — imported in `lib/main.dart`
- `google_fonts` (`^9.0.0`) — declared in `pubspec.yaml` (not currently used in `lib/main.dart`)
- `flutter_lints` (`^6.0.0`, dev dependency)

## Custom Fonts

Declared in `pubspec.yaml`:

| Font Family | Asset Path | Status |
| --- | --- | --- |
| `cnrcs` | `assets/fonts/cnrcs.otf` | Used in the `AppBar` title |
| `Baltime` | `assets/fonts/Baltime.ttf` | Declared, currently unused |
| `Ohmanly` | `assets/fonts/Ohmanly.otf` | Declared, currently unused |
| `TokyoMatcha` | `assets/fonts/Tokyo Matcha.ttf` | Declared, currently unused |

> **Note:** `assets/fonts/` also contains `Baltime.otf` and `Tokyo Matcha.otf`, which are not currently registered in `pubspec.yaml`.

## Getting Started

1. Ensure Flutter is installed and meets the Dart SDK constraint (`^3.14.3`).
2. Fetch packages:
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
