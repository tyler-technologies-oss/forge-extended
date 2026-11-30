# @tylertech/forge-extended-angular

## 3.2.0

### Minor Changes

- 07696ef: feat: added new landing page layout component (migrated from legacy forge-internal lib)

  The `<forge-landing-page-layout>` component provides a responsive layout with a themed header, an optional announcements region, one/two/three-column body modes, and a footer for citizen-facing landing pages.

  Note for consumers migrating from the legacy `forge-internal` landing page layout:
  - `mode`, `alignment`, `size`, and `image-url-*` no longer reflect to host attributes. Move `[mode="…"]`, `[alignment="…"]`, and `[size="…"]` selectors to `:state(mode-…)`, `:state(alignment-…)`, and `:state(size-…)`.
  - CSS parts have been renamed to drop the `-container` suffixes (`body-container` → `body`, `body-topcontainer` → `body-top`, `footer-container` → `footer`, etc.).
  - The header uses a fixed blue/indigo gradient and white text instead of the theme's `tertiary`/`primary` gradient and `on-primary` text. Restore the old look with `--forge-landing-page-layout-header-gradient-start`, `-gradient-end`, and `-header-color`.
  - Background images are darkened with a gradient overlay instead of `filter: brightness(0.5)`. Tune it with `--forge-landing-page-layout-header-overlay-start` and `-overlay-end`.
  - When the `top` slot is empty, the body now sits directly below the header, removing about 48px of space that `forge-internal` rendered by default.

  See the Landing Page Layout migration doc in Storybook for the full list of changes.

### Patch Changes

- Updated dependencies [07696ef]
  - @tylertech/forge-extended@1.9.0

## 3.1.1

### Patch Changes

- 01a4a96: Added i18n slots/labels to `forge-theme-toggle` and synced its state with OS `prefers-color-scheme` changes. Fixed `forge-user-profile` to show default theme toggle labels instead of blank text. Regenerated the Angular and React wrappers to expose the new `groupAriaLabel`/`themeToggleAriaLabel` inputs.
- Updated dependencies [01a4a96]
  - @tylertech/forge-extended@1.8.0

## 3.1.0

### Minor Changes

- 50bb0c7: feat: added new footer component (migrated from legacy forge-internal lib)

  Note for consumers migrating from the legacy `forge-internal` footer: the theming CSS custom properties have been renamed. Update any overrides accordingly:
  - `--forge-footer-theme-background` → `--forge-footer-background`
  - `--forge-footer-theme-on-background` → `--forge-footer-on-background`

### Patch Changes

- Updated dependencies [50bb0c7]
  - @tylertech/forge-extended@1.7.0

## 3.0.0

### Major Changes

- 76995ae: feat: add Angular 22 support by widening the supported Angular peer dependency range to `>=20.0.0 < 23.0.0`

## 2.2.0

### Minor Changes

- 4b3a229: feat(count-card): add Count Card component

  A new component for displaying labeled counts/metrics with optional icons, badges, and visualizations. Supports multiple theme variants (primary, secondary, tertiary, success, error, warning, info, info-secondary) and various slots for customization including icon, label, count, header-end, count-end, body, and full-width content areas.

### Patch Changes

- Updated dependencies [4b3a229]
  - @tylertech/forge-extended@1.6.0

## 2.1.0

### Minor Changes

- fcdf883: Created a new structured card component to help with consistent card UIs
- 7ed2aa1: Created a new app layout component. This component wraps the forge-scaffold component and provides it a bit of responsive functionality

### Patch Changes

- Updated dependencies [caf23d3]
- Updated dependencies [fcdf883]
- Updated dependencies [7ed2aa1]
  - @tylertech/forge-extended@1.4.0

## 2.0.1

### Patch Changes

- a2599ea: Applauncher and ApplauncherLink components added to public api export
- Updated dependencies [d43be5d]
  - @tylertech/forge-extended@1.3.0

## 2.0.0

### Major Changes

- e33c209: For @tylertech/forge-extended-angular (MAJOR):

  Update to Angular 20 and fix security vulnerabilities

  BREAKING CHANGES:
  - Updated to Angular 20 (minimum Angular version now >=20.0.0 <22.0.0)

  Other changes:
  - Updated to @tylertech/forge-angular@7.0.0 which requires @tylertech/forge@^3.12.1
  - Removed deprecated BrowserDynamicTestingModule in favor of BrowserTestingModule
  - Updated Karma configuration for new @angular/build:karma builder
  - Updated test.ts files to use modern zone.js imports
  - Fixed polyfills configuration in angular.json for Angular 20 compatibility
  - Updated karma.conf.js to remove Angular-specific framework declarations
  - Fixed security vulnerabilities in transitive dependencies (koa, playwright, tar-fs, babel, nanoid, js-yaml, tmp)
  - Updated TypeScript to 5.9.3
  - Updated ng-packagr to 20.3.2

  For @tylertech/forge-extended (PATCH):

  Update peer dependencies and fix security vulnerabilities
  - Updated @tylertech/forge peer dependency from 3.9.1 to 3.12.1 for Angular 20 compatibility
  - Updated vite from 7.0.0 to 7.0.8 (security fixes)
  - Updated glob from 11.0.3 to 11.1.0 (security fix)
  - Fixed multiple security vulnerabilities in dev dependencies via pnpm overrides

### Patch Changes

- Updated dependencies [e33c209]
  - @tylertech/forge-extended@1.2.1

## 1.2.0

### Minor Changes

- edd5101: Updated user profile component to allow passing of image url to avatars
- cf198b7: Built the newly designed App Launcher component

### Patch Changes

- Updated dependencies [17d6833]
- Updated dependencies [edd5101]
- Updated dependencies [b1ba977]
- Updated dependencies [cf198b7]
  - @tylertech/forge-extended@1.2.0

## 1.1.0

### Minor Changes

- 3c79421: Created the new user profile component and dependency components

### Patch Changes

- Updated dependencies [3c79421]
  - @tylertech/forge-extended@1.1.0

## 1.0.0

### Major Changes

- e922ea4: initial stable release

### Patch Changes

- Updated dependencies [e922ea4]
  - @tylertech/forge-extended@1.0.0

## 0.2.0

### Minor Changes

- b806223: Bump dependencies and support Forge 3.8.0
- 215ba6a: Added new confirmation dialog component
- 87f4059: Added new responsive toolbar component

### Patch Changes

- f0454b4: feat(busy-indicator): added `headingLevel` property and fixed layout bugs
- f0454b4: define custom element when injecting `BusyIndicatorService` and allow for optional config parameter
- Updated dependencies [ad6c6f9]
- Updated dependencies [8859660]
- Updated dependencies [b806223]
- Updated dependencies [f0454b4]
- Updated dependencies [2820210]
- Updated dependencies [8f2ba06]
- Updated dependencies [c09b85e]
- Updated dependencies [215ba6a]
- Updated dependencies [f0454b4]
- Updated dependencies [87f4059]
  - @tylertech/forge-extended@0.2.0

## 0.1.4

### Patch Changes

- cfb1dad: consistency updates and release preparation
- Updated dependencies [1854abd]
- Updated dependencies [273f28c]
- Updated dependencies [cfb1dad]
  - @tylertech/forge-extended@0.1.1

## 0.1.3

### Patch Changes

- Updated dependencies [e9d1ed5]
  - @tylertech/forge-extended@0.1.0

## 0.1.2

### Patch Changes

- 0b2e765: Fix peer dependencies

## 0.1.1

### Patch Changes

- 7bb5888: Alpha release
- Updated dependencies [7bb5888]
  - @tylertech/forge-extended@0.0.1

## 0.1.1

### Patch Changes

- Alpha release
- Updated dependencies
  - @tylertech/forge-extended@0.0.1
