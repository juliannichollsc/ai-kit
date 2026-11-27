---
name: react-native-custom-fonts
description: >
  Covers how custom fonts (Avenir Next LT Pro family) are registered, linked, and
  used in this React Native CLI project. Use this skill when adding new font files,
  debugging font rendering issues, using font family names in StyleSheet, or when
  the app renders system fonts instead of custom ones. Apply it when modifying
  react-native.config.js, src/assets/fonts/, or src/design-system/typography.ts.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# react-native-custom-fonts

## Font File Inventory

All font files live in `src/assets/fonts/`. The Avenir Next LT Pro family is split into individual `.otf` files:

| File | Usage |
|---|---|
| `Avenir Next LT Pro Regular.otf` | Body text, regular weight |
| `Avenir Next LT Pro Demi.otf` | Labels, semi-bold UI elements |
| `Avenir Next LT Pro Bold.otf` | Headings, display text |
| `Avenir Next LT Pro It.otf` | Italic variant |
| `AvenirNextLTPro-BoldCnIt.otf` | Bold Condensed Italic |
| `AvenirNextLTPro-CnIt.otf` | Condensed Italic |
| `AvenirNextLTPro-DemiCnIt.otf` | Demi Condensed Italic |
| `AvenirNextLTPro-DemiIt.otf` | Demi Italic |
| `AvenirNextLTPro-HeavyCnIt.otf` | Heavy Condensed Italic |
| `AvenirNextLTPro-MediumCnIt.otf` | Medium Condensed Italic |
| `AvenirNextLTPro-UltLtCnIt.otf` | Ultra Light Condensed Italic |
| `next Regular.ttf` | Supplemental regular (TTF format) |

## Registration in react-native.config.js

```js
module.exports = {
  project: { ios: {}, android: {} },
  assets: ['./src/assets/fonts/'],
};
```

This tells the React Native CLI where to find assets for auto-linking.

## Linking Fonts

Run once after adding new font files:

```bash
yarn react-native link
```

- **iOS**: Copies fonts into the Xcode project's "Copy Bundle Resources" phase and registers them in `Info.plist` under `UIAppFonts`.
- **Android**: Copies fonts into `android/app/src/main/assets/fonts/`.

After linking, a full rebuild is required — Metro cache alone is not enough.

## Critical: iOS vs Android Font Name Difference

This is the most common source of font rendering bugs.

**iOS** — `fontFamily` must be the **PostScript name** of the font (not the file name). Find it in macOS Font Book: open the font file → press `i` (Info) → look for "PostScript name".

**Android** — `fontFamily` must be the **file name without extension**, exactly as it appears on disk. React Native on Android maps the name directly to the file.

### Name Mapping

| Logical variant | iOS value (PostScript) | Android value (filename) |
|---|---|---|
| Regular | `Avenir Next LT Pro Regular` | `Avenir Next LT Pro Regular` |
| Demi | `Avenir Next LT Pro Demi` | `Avenir Next LT Pro Demi` |
| Bold | `Avenir Next LT Pro Bold` | `Avenir Next LT Pro Bold` |
| Italic | `AvenirNextLTPro-It` | `Avenir Next LT Pro It` |
| Condensed Italic variants | `AvenirNextLTPro-BoldCnIt` etc. | `AvenirNextLTPro-BoldCnIt` etc. |

The italic base font is the only one that diverges between platforms. All Condensed Italic variants happen to use the same PostScript name as the filename, so they are defined identically for both platforms in `typography.ts`.

## How FONT_FAMILY Is Defined (typography.ts)

```ts
import { Platform } from 'react-native';

// Only italic base differs between platforms:
const ITALIC_FONT_NAME =
  Platform.OS === 'ios' ? 'AvenirNextLTPro-It' : 'Avenir Next LT Pro It';

export const FONT_FAMILY = {
  REGULAR: 'Avenir Next LT Pro Regular',
  DEMI:    'Avenir Next LT Pro Demi',
  BOLD:    'Avenir Next LT Pro Bold',
  ITALIC:  ITALIC_FONT_NAME,
  // Condensed italic variants (same name on both platforms):
  BOLD_CONDENSED_ITALIC: 'AvenirNextLTPro-BoldCnIt',
  CONDENSED_ITALIC:      'AvenirNextLTPro-CnIt',
  // ... etc.
};
```

Predefined semantic text style objects (e.g. `FONT_FAMILY.titleLarge`, `FONT_FAMILY.bodySmall`) bundle `fontFamily`, `fontSize`, and `lineHeight` together. Import and spread them in `StyleSheet.create`:

```ts
import { FONT_FAMILY } from '../design-system';

const styles = StyleSheet.create({
  heading: {
    ...FONT_FAMILY.titleMedium, // { fontFamily, fontSize: 32, lineHeight: 40 }
    color: Colors.white,
  },
});
```

For italic styles, `typography.ts` also spreads `fontStyle: 'italic'` on iOS only:

```ts
...(Platform.OS === 'ios' && { fontStyle: 'italic' }),
```

Do not add `fontStyle: 'italic'` manually when using these predefined styles — it is already included.

## Why Not expo-font

These instructions assume a bare React Native CLI app (no Expo). `expo-font` is part of the Expo module ecosystem and introduces the full Expo native module chain. Using it here would add unnecessary dependencies and native configuration that conflicts with the existing bare CLI setup. Stick with the standard `assets` linking approach.

## Troubleshooting

### Fonts not rendering on iOS (shows system font)

1. In Xcode, open the project target → Build Phases → "Copy Bundle Resources". Verify each `.otf`/`.ttf` file is listed.
2. Open `Info.plist` and confirm `UIAppFonts` array contains entries matching the PostScript names.
3. Do a clean build: Product → Clean Build Folder (Shift+Cmd+K), then rebuild.
4. If still failing, verify the PostScript name in Font Book matches exactly what is in `fontFamily` (case-sensitive).

### Fonts not rendering on Android (shows system font)

1. Confirm files are in `android/app/src/main/assets/fonts/` after running `yarn react-native link`.
2. Run a clean Gradle build:
   ```bash
   cd android && ./gradlew clean && cd ..
   yarn android
   ```
3. The `fontFamily` string must match the filename exactly (without extension, case-sensitive, including spaces).

### After adding a new font file

1. Drop the `.otf`/`.ttf` file into `src/assets/fonts/`.
2. Run `yarn react-native link`.
3. Add the new variant to `FONT_FAMILY` in `src/design-system/typography.ts` using the correct platform-specific names.
4. Clean and rebuild both platforms.
