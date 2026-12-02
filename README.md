# WeatherApp

> Current weather by city with saved favorites - powered by OpenWeatherMap - built with Flutter and BLoC.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Weather](https://img.shields.io/badge/Data-OpenWeatherMap-EB6E4B)
![State](https://img.shields.io/badge/State-flutter__bloc%206-000000)

## What is it?

A Flutter weather app: search any city by name and see its current weather - temperature, maximum and minimum, description, and an animated weather icon. Save cities as favorites and they stay on your device, with pull-to-refresh to update them.

## Features

- Search a city and view its current weather
- Temperature, maximum, minimum, and description in Celsius
- Animated weather icons (Flare)
- Save cities as favorites - stored locally with sqflite
- Saved-city list with last-update time and pull-to-refresh

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| Weather data | OpenWeatherMap API via `http` 0.12.0 |
| State | `flutter_bloc` 6.1.3 with `equatable` |
| Local storage | `sqflite` 1.3.0 (favorites only) |
| Animations | `flare_flutter` 1.7.1 |

## Getting started

**Prerequisites:** Flutter (Dart 2 era) and an OpenWeatherMap API key.

```bash
git clone https://github.com/MuhammadGamalHamam/WeatherApp.git
cd WeatherApp
flutter pub get
flutter run
```

The app reads weather data from OpenWeatherMap - put your own API key in `lib/data/repository.dart`.

## Project structure

```
lib/
  main.dart          # Entry point, BLoC wiring
  start_page.dart    # Home: search + saved cities
  search_component.dart  # City search field
  current_weather.dart   # Detail screen: temp, min/max, icon
  city_list.dart     # Saved-city list with refresh
  bloc/              # WeatherBloc, events, states
  data/              # OpenWeatherMap calls (repository.dart)
  db/                # sqflite favorites database
  models/            # Weather model
assets/              # Flare animations
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
