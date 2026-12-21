# Toku language practice

Practice Japanese vocabulary with spoken examples across numbers, family members, colors and phrases.

## Screen previews

These previews were reconstructed from the Flutter widgets and bundled assets. Spacing and typography may differ on a device.

| [Categories](lib/screens/HomeScreen.dart) | [Numbers](lib/screens/NumbersScreen.dart) | [Family Members](lib/screens/FamilyMembersScreen.dart) |
| :---: | :---: | :---: |
| <img src="docs/screens/homescreen.png" width="235" alt="Categories"> | <img src="docs/screens/numbersscreen.png" width="235" alt="Numbers"> | <img src="docs/screens/familymembersscreen.png" width="235" alt="Family Members"> |

| [Colors](lib/screens/ColorsScreen.dart) | [Phrases](lib/screens/PhrasesScreen.dart) |
| :---: | :---: |
| <img src="docs/screens/colorsscreen.png" width="235" alt="Colors"> | <img src="docs/screens/phrasesscreen.png" width="235" alt="Phrases"> |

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
