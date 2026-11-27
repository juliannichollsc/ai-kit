---
name: react-native-responsive-system
description: >
  Documents the responsive scaling utilities in src/utils/responsive.ts used across
  all components and the design system. Use this skill when sizing UI elements,
  implementing responsive layouts, handling different screen sizes, or detecting
  tablets vs phones. Apply it whenever using getScale, getVerticalScale,
  getModerateScale, getResponsiveSize, or getTabletResponsiveSize in any component
  or style file.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# react-native-responsive-system

Source: `src/utils/responsive.ts`

## Guideline Base Dimensions

All scaling is relative to a baseline device:

- **Width baseline**: `375` px — iPhone SE 2nd generation
- **Height baseline**: `812` px — iPhone X/SE3 portrait height

Any device wider or taller than these baselines will scale values up; smaller devices scale down.

## Three Core Scaling Functions

These are **hooks** — they call `useWindowDimensions()` internally and must be called inside a React component or custom hook.

### `getScale(size: number)`

```ts
const { width } = useWindowDimensions();
return (width / 375) * size;
```

Scales proportionally to screen **width**. Use for:
- Horizontal padding and margin
- Icon sizes that should grow with screen width
- Element widths expressed as a fraction of the screen

### `getVerticalScale(size: number)`

```ts
const { height } = useWindowDimensions();
return (height / 812) * size;
```

Scales proportionally to screen **height**. Use for:
- Fixed-height containers, headers, footers
- Vertical padding between sections
- Bottom insets and tab bar heights

### `getModerateScale(size: number, factor = 0.5)`

```ts
return size + (getScale(size) - size) * factor;
```

Applies a dampened horizontal scale. Use for:
- **Font sizes** — use factor `0.3`–`0.5` so text doesn't grow too aggressively on tablets
- Border widths and shadow radii
- Any value that should scale but not 1:1 with the device width

**Rule of thumb**: lower factor (0.2–0.3) for tighter control; higher factor (0.5) for more pronounced scaling.

## Choosing the Right Function

| What you are sizing | Function to use |
|---|---|
| Horizontal padding/margin | `getScale` |
| Element/container width | `getScale` |
| Row/container height | `getVerticalScale` |
| Vertical padding/margin | `getVerticalScale` |
| Font size | `getModerateScale(size, 0.3)` |
| Border radius | `getModerateScale(size, 0.25)` |
| Context-aware breakpoint size | `getResponsiveSize` |
| Phone vs tablet only | `getTabletResponsiveSize` |

## Tablet Detection

### `getScreenDiagonalInches()` — the accurate method

The project computes the physical diagonal of the screen in inches:

```ts
const pixelRatio = PixelRatio.get();
// Converts DP dimensions to physical pixels, then to inches
// using platform-specific DPI estimates:
//   iOS:  326 dpi (4.7"), 460 dpi (6.1" OLED), 458 dpi (6.5"), 264 dpi (iPad)
//   Android: derived from pixelRatio tiers (160–560 dpi)
const diagonalInches = diagonalDP / estimatedDPI;
```

This is more reliable than checking `width >= 768` alone because:
- A large Android phone in landscape can exceed 768 px wide without being a tablet
- iPads with high pixel ratios could be misclassified by raw DP checks

### Device Classification Functions

These use `Dimensions.get('window')` (non-reactive static read) and are safe to call outside components:

```ts
getIsSmallDevice()   // portrait width < 375 OR diagonal < 6.3"
getIsMediumScreen()  // portrait width 375–413
getIsLargeScreen()   // portrait width 414–767
```

`getIsTabletScreen()` uses `useWindowDimensions()` (reactive hook, must be inside a component):

```ts
const { width, height } = useWindowDimensions();
return Math.max(width, height) >= 768;
```

### Screen Breakpoints Summary

| Category | Portrait width |
|---|---|
| Small | < 375 |
| Medium | 375 – 413 |
| Large | 414 – 767 |
| Tablet | 768+ |

## Breakpoint-Aware Helpers

### `getResponsiveSize(small, medium, large, tablet?)`

Returns a fixed value from a set of breakpoint-specific values. Uses static `Dimensions.get()` — safe outside components.

```ts
const padding = getResponsiveSize(8, 12, 16, 24);
// Returns 8 on small, 12 on medium, 16 on large, 24 on tablets
```

Use this instead of `getScale` when you want **discrete jumps** at breakpoints rather than continuous scaling.

Width resolution:
- `<= 360` → `small`
- `375 – 413` → `medium`
- `414 – 767` → `large`
- `>= 768` → `tablet` (falls back to `large` if not provided)

### `getTabletResponsiveSize(phone, tablet)`

Simplest possible toggle — two values, one for phones, one for tablets.

```ts
const columns = getTabletResponsiveSize(1, 2);
```

Uses static width check `>= 768`. Safe outside components.

## Utility Exports

```ts
// Static snapshots at app startup (deprecated — prefer the dynamic functions above):
deviceWidth      // Dimensions.get('window').width
deviceHeight     // Dimensions.get('window').height
isTabletScreen   // staticWidth >= 768
isSmallDevice    // result of getIsSmallDevice() at startup

// Device info:
platform         // Platform.OS ('ios' | 'android')
getCurrentOrientation()   // 'landscape' | 'portrait'
getDeviceDimensions()     // { width, height } from Dimensions
getScreenDiagonalInches() // physical diagonal in inches

// Bundled theme object for convenience:
theme = { color, spacing, typography, measure, fonts, radius }
```

## Integration with Design System

`src/design-system/typography.ts` and `src/design-system/spacing.ts` do **not** call `responsive.ts` internally — they export static token values. Responsive scaling is applied at the component level when consuming those tokens:

```ts
import { Spacing } from '../design-system';
import { getScale, getVerticalScale } from '../utils/responsive';

const styles = StyleSheet.create({
  card: {
    paddingHorizontal: getScale(Spacing.m),    // 16 scaled to device width
    paddingVertical: getVerticalScale(Spacing.s), // 12 scaled to device height
  },
});
```

The `theme` export in `responsive.ts` bundles design tokens alongside responsive utilities as a convenience object, but direct named imports from `design-system` and `responsive` are preferred for clarity.

## Important: Hook Constraints

`getScale`, `getVerticalScale`, `getModerateScale`, and `getIsTabletScreen` call `useWindowDimensions()` and are React hooks. They:
- Must be called inside a function component or custom hook
- Cannot be used in `StyleSheet.create()` at module level
- Cannot be called conditionally

For module-level style definitions, use `getResponsiveSize`, `getTabletResponsiveSize`, `getIsSmallDevice`, `getIsMediumScreen`, `getIsLargeScreen`, or the static exports (`deviceWidth`, etc.).
