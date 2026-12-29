# Hotelino

**Hotelino** is a Flutter app concept for discovering hotels and exploring a simple booking experience. The project is built as a portfolio sample, with hotel information bundled locally in JSON.

**Hotelino** یک نمونه اپلیکیشن فلاتر برای جست‌وجو و مشاهده هتل‌ها و تجربه اولیه رزرو است. اطلاعات هتل‌ها در نسخه فعلی به‌صورت محلی در فایل JSON نگهداری می‌شوند.

## Features

- Persian-first interface with Persian date localization
- Onboarding and hotel discovery screens
- Hotel details, favorites, and booking flow UI
- Profile and saved preferences
- Light and dark themes

## Tech stack

- Flutter and Dart
- Provider for state management
- Local JSON hotel data and `shared_preferences`
- `flutter_map` for map-related UI

## Run locally

You need Flutter installed. From the project directory, run:

```bash
flutter pub get
flutter run
```

## Download

See the [v1.0.0 release](https://github.com/mahdiizakerii/hotelino/releases/tag/v1.0.0). The APK can be added to the release assets when ready.

## Project structure

The app is organized by feature under `lib/features/`, with shared theme, constants, and utilities under `lib/core/`. Hotel sample data and visual assets are in `assets/`.
