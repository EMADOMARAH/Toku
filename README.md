# Toku language practice

Practice Japanese vocabulary with spoken examples across numbers, family members, colors and phrases.

## How it works

The home screen opens a category. Its entries pair text with asset paths, and the shared item widget hands the selected sound to an audio player. The audio ships with the app.

**Flutter / Dart** · [HomeScreen.dart](lib/screens/HomeScreen.dart) · [NumbersScreen.dart](lib/screens/NumbersScreen.dart) · [ItemModel.dart](lib/models/ItemModel.dart) · [Item.dart](lib/components/Item.dart)

## Run locally

Use a Flutter release that bundles Dart `>=3.3.0 <4.0.0`, as specified in [pubspec.yaml](pubspec.yaml). Run these commands from the project root with an emulator or device connected.

```sh
flutter pub get
flutter run
```

## Try it

Open Numbers and play two different entries, then try Phrases in airplane mode. When adding a word, check the asset path against pubspec.yaml.
