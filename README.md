# Flutter Hot Reload Script

This script enables **automatic Flutter hot reload** by watching Dart source files and sending reload commands to a running `flutter run` process.

It is designed for **macOS** and works well with Flutter desktop apps. Works great with Zed!

---

## What it does

- Starts your Flutter app using `flutter run`
- Watches `lib/**/*.dart` for file changes
- Automatically triggers **hot reload** when files change

No manual `r` key presses needed.

---

## Requirements

- Flutter SDK installed and available in `PATH`
- macOS desktop support enabled:
  ```bash
  flutter config --enable-macos-desktop
