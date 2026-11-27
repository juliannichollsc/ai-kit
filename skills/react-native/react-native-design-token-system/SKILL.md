---
name: react-native-design-token-system
description: >
  Documents the modular design token system in src/design-system/ — colors, typography,
  spacing, radius, and measure tokens. Use this skill when adding new colors, defining
  text styles, adjusting spacing, or creating component-specific color variants.
  Apply it when modifying any file in src/design-system/ or when a component needs
  to consume design tokens instead of hardcoded values.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# react-native-design-token-system

Source directory: `src/design-system/`

## File Structure

```
src/design-system/
  colors.ts              # Full color palette (Colors object)
  typography.ts          # FONT_FAMILY presets + Typography scale tokens
  spacing.ts             # Spacing scale (Spacing object)
  radius.ts              # Border radius tokens (Radius object)
  measure.ts             # Numeric measures + sizeProps width table
  passwordInputColors.ts # Component-specific color set for password inputs
  textAreaColors.ts      # Component-specific color set for text areas
  index.ts               # Re-exports everything for single-import access
```

## Importing Tokens

Always import from the barrel export:

```ts
import { Colors, Typography, Spacing, Radius, Measure, FONT_FAMILY } from '../design-system';
```

Radius has a named export and a default export — the barrel only re-exports the named `Radius` (via `export * from './radius'`). Both forms work when importing directly from the file.

Component-specific color files are **not** re-exported from `index.ts` — import them directly:

```ts
import { PASSWORD_INPUT_COLORS } from '../design-system/passwordInputColors';
import { TEXT_AREA_COLORS }       from '../design-system/textAreaColors';
```

## colors.ts — Color Palette

`Colors` is a flat object. Key semantic groups:

```ts
// Brand primaries
yellow: '#F9A01B'    // primary CTA, active states, focus borders
gray:   '#3B3A3E'    // background, text on dark
blue:   '#2383B6'
green:  '#28B67A'
red:    '#F04438'

// Text
text:          '#FFFFFF'   // default white text on dark backgrounds
textDisabled:  '#6B7280'
textGray:      '#CECECF'
textHelp:      '#9CA3AF'

// Navigation bar
focusItem:  '#FBB854'   // active tab
noFocusItem: '#6C6B6E'  // inactive tab
background: '#3B3A3E'   // nav bar background

// Cards
cardBackground: '#2C2C2F'

// Inputs
border:                  '#4A4A4b'
borderButtonDefault:     '#BEBEBE'
backgroundInputDisabled: '#9E9E9E'

// Buttons (disabled state)
disabledButtonBackground: '#DFDFDF'
disabledButtonText:       '#7E7E7E'
disabledButtonBorder:     '#BEBEBE'

// Service icon backgrounds (translucent)
serviceRoofSealing:       'rgba(40, 182, 122, 0.3)'
servicePoolMaintenance:   'rgba(35, 131, 182, 0.2)'
// ... etc.

// Info container (warning style)
infoContainerBackground: 'rgba(249, 160, 27, 0.08)'
infoContainerBorder:     'rgba(249, 160, 27, 0.3)'

// Badge
badgeBackgroundYellow: '#F9A01B33'   // yellow at 20% opacity
```

## typography.ts — Text Style Tokens

Exports two objects:

### `FONT_FAMILY` — Semantic text style presets

Predefined complete style objects (fontFamily + fontSize + lineHeight). Use by spreading into `StyleSheet.create`:

```ts
// Title presets
FONT_FAMILY.titleLarge   // Demi, 48px, lineHeight 64
FONT_FAMILY.titleMedium  // Demi, 32px, lineHeight 40
FONT_FAMILY.titleSmall   // Demi, 24px, lineHeight 32

// Title italic variants
FONT_FAMILY.titleLargeItalic
FONT_FAMILY.titleMediumItalic
FONT_FAMILY.titleSmallItalic

// Title condensed italic variants
FONT_FAMILY.titleLargeCondensedItalic    // HeavyCnIt
FONT_FAMILY.titleMediumCondensedItalic   // DemiCnIt
FONT_FAMILY.titleSmallCondensedItalic    // CnIt

// Body presets
FONT_FAMILY.bodyLarge    // Regular, 20px, lineHeight 24
FONT_FAMILY.bodyMedium   // Regular, 18px, lineHeight 24
FONT_FAMILY.bodySmall    // Regular, 14px, lineHeight 20

// Body italic and condensed italic variants...
FONT_FAMILY.bodyLargeItalic / bodyMediumItalic / bodySmallItalic
FONT_FAMILY.bodyLargeCondensedItalic / bodyMediumCondensedItalic / bodySmallCondensedItalic

// Label presets
FONT_FAMILY.labelLarge   // Demi, 20px, lineHeight 32
FONT_FAMILY.labelMedium  // Demi, 16px, lineHeight 24
FONT_FAMILY.labelSmall   // Demi, 14px, lineHeight 16

// Label condensed italic variants...

// Display and headline (fontFamily only, no size):
FONT_FAMILY.displayLarge / displayMedium / displaySmall
FONT_FAMILY.headlineLarge / headlineMedium / headlineSmall

// Raw font family name constants:
FONT_FAMILY.REGULAR  // 'Avenir Next LT Pro Regular'
FONT_FAMILY.DEMI     // 'Avenir Next LT Pro Demi'
FONT_FAMILY.BOLD     // 'Avenir Next LT Pro Bold'
FONT_FAMILY.ITALIC   // platform-specific PostScript name
FONT_FAMILY.BOLD_CONDENSED_ITALIC / CONDENSED_ITALIC / DEMI_CONDENSED_ITALIC
FONT_FAMILY.DEMI_ITALIC / HEAVY_CONDENSED_ITALIC / MEDIUM_CONDENSED_ITALIC / ULTRA_LIGHT_CONDENSED_ITALIC
```

### `Typography` — Raw scale tokens

For lower-level control when you don't want to use the preset objects:

```ts
Typography.fontFamily         // 'Avenir Next LT Pro Regular' (default)
Typography.fontSize.body      // { xsmall: 8, small: 12, normal: 14, medium: 16, large: 20, xlarge: 24 }
Typography.fontSize.heading   // { h1: 48, h2: 40, h3: 32, h4: 24, h5: 20 }
Typography.fontWeight         // { regular: '400', demi: '600', bold: 'bold' }
Typography.lineHeight.body    // { small: 16, medium: 16, large: 24 }
Typography.lineHeight.heading // { h1: 44, h2: 40, h3: 32, h4: 28, h5: 24 }
```

## spacing.ts — Spacing Scale

T-shirt size naming, values in logical pixels:

```ts
Spacing['3xs'] = 2
Spacing['2xs'] = 4
Spacing.xs     = 8
Spacing.s      = 12
Spacing.m      = 16
Spacing.xm     = 20
Spacing.l      = 24
Spacing.xl     = 32
Spacing['2xl'] = 48
Spacing['3xl'] = 64
```

## radius.ts — Border Radius Tokens

```ts
Radius.none   = 0
Radius.small  = 48   // pill/fully-rounded for small elements
Radius.medium = 18   // card corners
Radius.large  = 20   // large card corners
Radius.higher = 48   // pill shape (same as small)
```

Note: `small` and `higher` are both 48 — they are semantic aliases. Use whichever name communicates intent better.

## measure.ts — Numeric Measures and Width Table

`Measure` is a set of general numeric size tokens (originally for border or gap-like values):

```ts
Measure.none   = 0
Measure.light  = 4
Measure.medium = 8
Measure.normal = 16
Measure.large  = 20
Measure.higher = 48
```

`sizeProps` is a lookup table of element **widths** keyed by semantic size:

```ts
sizeProps.xxxxsmall = { width: 85 }
sizeProps.xxxsmall  = { width: 100 }
sizeProps.xxsmall   = { width: 120 }
sizeProps.xsmall    = { width: 159 }
sizeProps.small     = { width: 177 }
sizeProps.normal    = { width: 214 }
sizeProps.medium    = { width: 245 }
sizeProps.large     = { width: 277 }
sizeProps.xlarge    = { width: 309 }
```

Use `sizeProps` for components that need a predefined fixed width (e.g. buttons in a row).

## Component-Specific Color Variants

### When to create a component-specific variant

Create a dedicated color file (like `passwordInputColors.ts` or `textAreaColors.ts`) when a component has a complete, distinct set of states (default, hover, focus, error, success, disabled) that diverge from the base palette, or when the component is used across many screens and benefits from a single source of truth for its visual states.

Do not create a component color file for simple one-off color usages — use `Colors` directly.

### `PASSWORD_INPUT_COLORS` (passwordInputColors.ts)

Implements the `ColorsTypes` interface for password input fields. References `Colors.yellow` for primary/focus states and adds error (#EF4444) and success (#10B981) feedback colors. Background is `#333333`.

```ts
import { PASSWORD_INPUT_COLORS } from '../design-system/passwordInputColors';
```

### `TEXT_AREA_COLORS` (textAreaColors.ts)

Implements the same `ColorsTypes` interface but references `Colors.*` tokens (rather than hardcoded hex), making it easier to maintain consistency with the base palette. Background is `Colors.cardBackground` (`#2C2C2F`).

```ts
import { TEXT_AREA_COLORS } from '../design-system/textAreaColors';
```

## Usage Patterns

### Spreading FONT_FAMILY presets

```ts
import { Colors, FONT_FAMILY } from '../design-system';

const styles = StyleSheet.create({
  title: {
    ...FONT_FAMILY.titleSmall,
    color: Colors.text,
  },
  caption: {
    ...FONT_FAMILY.bodySmall,
    color: Colors.textGray,
  },
});
```

### Combining Spacing with responsive scaling

Tokens are raw numbers; apply responsive scaling at the component level:

```ts
import { Spacing, Colors } from '../design-system';
import { getScale, getVerticalScale } from '../utils/responsive';

const styles = StyleSheet.create({
  container: {
    paddingHorizontal: getScale(Spacing.m),       // 16 scaled
    paddingVertical:   getVerticalScale(Spacing.s), // 12 scaled
    backgroundColor:   Colors.cardBackground,
    borderRadius:      Radius.medium,
  },
});
```

### Adding a new color

Add it to `Colors` in `src/design-system/colors.ts`. Name it semantically (what it is used for) rather than literally (its hex value):

```ts
// Good
invoicePendingBadge: 'rgba(249, 160, 27, 0.15)',

// Avoid
lightOrangeAlpha15: 'rgba(249, 160, 27, 0.15)',
```

No other file needs to be updated — `index.ts` re-exports `Colors` automatically.
