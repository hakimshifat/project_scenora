# Scenora

Scenora is a Flutter and Dart MVP for discovering movies and sharing reviews. The app supports watchlists, reviews and comments, profiles, an activity feed, and a Shoutbox. A local REST API supplies demo movie data and can use TMDB credentials for live results.

This repository contains my Android client work and the local MVP snapshot. The original collaboration is tracked in [the Scenora project](https://github.com/Emon095/Scenora), including [my initial Android app and architecture PR](https://github.com/Emon095/Scenora/pull/1).

## Run the Android demo

Start the API from the repository root:

```sh
cd server
dart pub get
dart run bin/server.dart
```

In a second terminal, with an Android emulator running:

```sh
flutter pub get
flutter run --dart-define=SCENORA_API_URL=http://10.0.2.2:8080
```

On a physical Android device connected to the same network, replace `10.0.2.2` with your development machine’s LAN address before the first login. You can change it later in **Profile → Settings → Backend server**.

See the [backend README](server/README.md) for environment settings and routes, and [MVP status](docs_updated/BACKEND_STATUS.md) for implemented features and deployment requirements.
