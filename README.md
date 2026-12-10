# Feiertage DE AT CH

A Flutter calendar app for Germany, Austria, and Switzerland that highlights public holidays, school holidays, and — its core feature — "bridge days": the specific extra day(s) off that turn a holiday into a long weekend.

## Why this idea

Public holidays in Germany, Austria, and Switzerland fall on different dates depending on which federal state (Bundesland/Kanton) you live in, and whether a holiday actually gets you a long weekend depends entirely on which weekday it lands on. Generic calendar apps just mark the date; they don't tell you "take Friday off and you get four days." This app exists to answer that specific question — it's a vacation-planning tool, not just a calendar — so it computes bridge-day (Brückentag) recommendations per federal state, ranks them by efficiency (days off per vacation day spent), and also tracks how many vacation days you've used so far and how efficiently. It started German-only and later expanded to cover Austria and Switzerland plus a "Grenzgänger" (cross-border commuter) premium mode for people who live near a border and care about both countries' holidays.

Development history (visible in the commit log) shows a typical solo-indie-app path: core calendar and bridge-day logic first, then Firebase Analytics, AdMob, an in-app purchase to remove ads, home-screen widgets, push notifications for upcoming holidays/vacations, and localization into five languages (German, English, Arabic, Russian, Turkish) to reach a broader Play Store audience — alongside the privacy-policy pages and store-listing fixes that come with actually shipping to Google Play.

## How it works

**Architecture.** Flutter with Riverpod for state management, structured as classic layered/clean architecture: `domain` (entities + use cases), `data` (repositories, local/remote datasources, models), and `presentation` (screens, widgets, providers). Local persistence uses Drift (SQLite) for vacation tracking; `path_provider` for file storage.

**Holiday data.** Public and school holidays are fetched from the [OpenHolidaysAPI](https://openholidaysapi.org) per country and federal-state subdivision code (`HolidayRemoteDataSourceImpl` in `lib/data/datasources/holiday_remote_datasource.dart`), then cached locally so the calendar works offline after first load.

**Bridge-day algorithm.** The core logic lives in `lib/domain/usecases/calculate_bridge_days.dart`. For each holiday it checks the weekday:
- Thursday holiday → Friday bridge day (1 vacation day → 4 days off)
- Tuesday holiday → Monday bridge day (1 vacation day → 4 days off)
- Wednesday holiday → either Mon+Tue or Thu+Fri (2 vacation days → 5 days off)

It also scans gaps of 2–4 days between consecutive holidays for additional bridge opportunities. Each recommendation's "efficiency" is `total days off ÷ vacation days needed`, including adjacent weekends, and results are sorted so the highest-leverage combinations surface first.

**Vacation tracking.** A Drift database (`lib/core/database/app_database.dart`) stores used vacation days, letting the app auto-calculate remaining allowance and show a "vacation efficiency" widget distinguishing actual vacation days from school holidays on the calendar.

**Other pieces.** `table_calendar` renders the monthly/yearly views; `flutter_local_notifications`-style service re-engages users ahead of upcoming holidays/vacations; Firebase Analytics tracks usage funnels; `google_mobile_ads` + `in_app_purchase` handle monetization (banner/native ads with a one-time remove-ads purchase); a home-screen widget (Android) shows a live D-day countdown to the next holiday or vacation. The UI is localized into German, English, Arabic, Russian, and Turkish via Flutter's `l10n` tooling.

## Setup

```
flutter pub get
flutter run
```

Requires API keys/config for Firebase and AdMob (see `secrets.json.example` for the expected format) and a `firebase.json` / `google-services.json` for the Firebase project.
