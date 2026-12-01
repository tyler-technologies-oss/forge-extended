# @tylertech/forge-extended

## 1.9.0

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

## 1.8.1

### Patch Changes

- beb93bd: Replaced Lit's `@customElement` decorator with the `tryDefine()` helper from `@tylertech/forge-core` when registering custom elements. This guards against `customElements.define()` throwing when a consuming application bundles multiple copies of `forge-extended`, matching the fix applied to core Forge components.

## 1.8.0

### Minor Changes

- 01a4a96: Added i18n slots/labels to `forge-theme-toggle` and synced its state with OS `prefers-color-scheme` changes. Fixed `forge-user-profile` to show default theme toggle labels instead of blank text. Regenerated the Angular and React wrappers to expose the new `groupAriaLabel`/`themeToggleAriaLabel` inputs.

## 1.7.3

### Patch Changes

- e5ac9e3: fix(footer-item): set the default `listitem` role directly instead of via `setDefaultAria`

  Completes the fix started in #145. `footer-item.ts` still imported `setDefaultAria` from
  `@tylertech/forge/esm/core/utils/a11y-utils`, a specifier that `@tylertech/forge`'s `exports` map
  resolves to a non-existent `a11y-utils/index.js`. Because `footer.ts` imports
  `./footer-item/footer-item`, that unresolvable import remained in the graph for any consumer
  rendering a footer, breaking `esbuild`/Vite/Angular CLI builds.

## 1.7.2

### Patch Changes

- 5d822c1: fix(footer): set the default `contentinfo` role directly instead of via `setDefaultAria`

## 1.7.1

### Patch Changes

- 35f0642: fix(footer): fixed an issue where the footer component had to be imported from `@tylertech/forge-extended/footer/footer` instead of `@tylertech/forge-extended/footer`, inconsistent with other components

## 1.7.0

### Minor Changes

- 50bb0c7: feat: added new footer component (migrated from legacy forge-internal lib)

  Note for consumers migrating from the legacy `forge-internal` footer: the theming CSS custom properties have been renamed. Update any overrides accordingly:
  - `--forge-footer-theme-background` → `--forge-footer-background`
  - `--forge-footer-theme-on-background` → `--forge-footer-on-background`

## 1.6.3

### Patch Changes

- b158256: fix:(app-layout): forward default slot content to the body slot

## 1.6.2

### Patch Changes

- fc2bef5: fix(structured-card): fixed an issue with multiple cards used within a flex container

## 1.6.1

### Patch Changes

- 830f100: fix(structured-card): more responsive footer
  - modified the footer layout to use flex and wrap when needed

## 1.6.0

### Minor Changes

- 4b3a229: feat(count-card): add Count Card component

  A new component for displaying labeled counts/metrics with optional icons, badges, and visualizations. Supports multiple theme variants (primary, secondary, tertiary, success, error, warning, info, info-secondary) and various slots for customization including icon, label, count, header-end, count-end, body, and full-width content areas.

## 1.5.0

### Minor Changes

- abd3b21: feat(structured-card): add `after-header-actions` slot for edge-aligned icon buttons
  - Added new `after-header-actions` slot designed for icon buttons that need to run up against the card edge (e.g., close buttons, overflow menus)
  - Added spacing between `header-actions` and `after-header-actions` slots
  - Adjust the inner forge-card height to always expand to the height of its parent

## 1.4.0

### Minor Changes

- fcdf883: Created a new structured card component to help with consistent card UIs
- 7ed2aa1: Created a new app layout component. This component wraps the forge-scaffold component and provides it a bit of responsive functionality

### Patch Changes

- caf23d3: fix(app-launcher): add default fallback icon when `iconName` missing

## 1.3.0

### Minor Changes

- d43be5d: The user profile component now handles the signed out state by rendering a sign in button if no fullName property is set

## 1.2.1

### Patch Changes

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

## 1.2.0

### Minor Changes

- 17d6833: Add new multi-select-header component with customizable selection display and action buttons
- edd5101: Updated user profile component to allow passing of image url to avatars
- b1ba977: added open state to user-profile
- cf198b7: Built the newly designed App Launcher component

## 1.1.0

### Minor Changes

- 3c79421: Created the new user profile component and dependency components

## 1.0.0

### Major Changes

- e922ea4: initial stable release

## 0.2.0

### Minor Changes

- b806223: Bump dependencies and support Forge 3.8.0
- 2820210: Added the close icon-button as well as a few layout adjustments
- c09b85e: Removed the ability to close the confirmation dialog by clicking on the backdrop by default
- 215ba6a: Added new confirmation dialog component
- 87f4059: Added new responsive toolbar component

### Patch Changes

- ad6c6f9: use `queryAssignedNodes()`
- 8859660: [busy-indicator] fixed an a11y issue when using slotted content
- f0454b4: feat(busy-indicator): added `headingLevel` property and fixed layout bugs
- 8f2ba06: Disable auto-fullscreen on internal dialog
- f0454b4: improve conditional rendering detection

## 0.1.1

### Patch Changes

- 1854abd: quantity-field: initial release preparation
- 273f28c: updated the layout and fixed minor bugs
- cfb1dad: consistency updates and release preparation

## 0.1.0

### Minor Changes

- e9d1ed5: Support `exports` field in package

## 0.0.1

### Patch Changes

- 7bb5888: Alpha release

## 0.0.1

### Patch Changes

- Alpha release
