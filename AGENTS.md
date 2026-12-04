# Project instructions

- This is a Flutter/Dart project. Follow the rules in `analysis_options.yaml` and the existing Dart formatting style.
- The Flutter app is in `lib/main.dart`. `Ass01.dart` is a separate standalone Dart exercise; only change it when a task explicitly concerns that exercise.
- Keep changes focused on the requested behavior. Avoid restructuring the current app or editing generated build and platform files unless required.
- Preserve the incident API contract in `ApiClient`: its report endpoints, JSON fields, and `X-Team-ID` header. Keep the API base URL and team ID configurable through the existing constants and `TEAM_ID` compile-time setting.
- Use the injectable `http.Client` when testing API behavior. Preserve the report-draft restore, save, and clear behavior backed by `SharedPreferences`.
- Keep the existing Material 3 UI conventions and Thai user-facing text when changing the app.
- Format changed Dart files with `dart format <file>`. Run `flutter analyze` after Dart changes, and run relevant tests with `flutter test` when tests cover the changed behavior.
