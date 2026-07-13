How the app's look is swapped and why a reskin is a file swap, not a regression pass.

The one-line rule: themes are complete, contract-validated answer files scoped under `[data-theme]`; components consume semantic tokens exclusively and know nothing of any theme; geometry lives in `structure.css` and no theme may touch it.

## The pieces

| File | Role |
|---|---|
| `src/styles/structure.css` | Geometry law: spacing scale, border weights, tap targets, type sizes, safe-area tokens, z-layers. Not themable. |
| `src/styles/themes/odin-dark.css` | The default theme. Tier 1 raw primitives (`--raw-*`, the only place color literals live) plus tier 2, the semantic contract. |
| `src/styles/contract.ts` | The contract: the exact list of tokens every theme must define. Also the list of theme names. |
| `src/styles/base.css` | Element wiring: box-sizing, body background/font pulled from tokens. |
| `src/components/AppShell.vue` | Owns the viewport: safe areas, 100dvh, fixed header / scrolling middle / docked action bar. Screens never touch viewport units. |
| `src/composables/useTheme.ts` | Runtime swap: sets `data-theme` on `<html>` and persists the choice via Capacitor Preferences. |

## How enforcement works

A theming convention nobody checks is a convention someone breaks under deadline, so every rule here has a machine attached.

**`npm run check:themes`** parses each theme file and fails on anything missing, extra, or declared outside the theme's own `[data-theme]` block (a token under `body`, `:root`, or a media query would leak past the file-swap contract, so scoping is checked, not assumed). It runs inside `npm run test` too, so CI catches a drifted theme even if you forget the script exists. Removing a token from a theme without updating the contract (or vice versa) is a red build, on purpose: the contract and the theme move in the same commit.

**Stylelint** blocks raw look-and-feel literals in component styles. Hex colors, `rgb()`/`hsl()`/friends, named colors, px values in spacing properties (`margin`, `padding`, `gap`, `inset`, offsets) and in `font-size`/`font`, viewport units (`vh`, `svh`, `lvh`, `dvh`, `vw`), and `env()` all fail lint inside any component `<style>` block, including Vue scoped styles. Use `var(--token)`. The carve-outs are exactly as narrow as the architecture demands: `src/styles/themes/` may use raw color literals (the only place they live), `structure.css` alone may use `env()` and `vw` (safe areas and the display-type clamps), and `AppShell.vue` alone may use `dvh`. The wall and its carve-outs are themselves pinned by tests (`src/styles/stylelint-wall.test.ts`), so a config change that silently turns the wall off is a red build, not a design review surprise. Runs in `npm run lint` and pre-commit via lint-staged.

> **Note:** if stylelint rejects your px value, that is the phone-size policy working. Spacing comes from the `--space-N` scale. If no token fits, the answer is extending the scale in `structure.css` deliberately, not inlining the literal.

## Adding a theme

A new skin never requires touching a component.

1. Copy `src/styles/themes/odin-dark.css` to `themes/<your-name>.css` and change the `[data-theme='...']` selector to match the filename.

   Redefine the tier 1 primitives, then answer every tier 2 token. Textures and glow recipes are tokens too; a skin is a vibe, not just a palette.

2. Add the name to `THEMES` in `src/styles/contract.ts` and import the css file in `src/main.ts`.

   `check:themes` enumerates the themes folder against `THEMES`, so forgetting the list is a failing test, not a silent gap.

3. Judge it live on `/gallery`.

   The gallery renders every token (colors, type tiers, spacing, borders, textures, glows, safe areas) with a theme dropdown; the color board renders straight from the contract list, so a new token shows up without touching the gallery. Swap, look, keep or delete. A winner ships as-is because the contract already guaranteed it answers everything.

## Fonts and offline

Fonts are npm-bundled (`@fontsource` latin subsets for JetBrains Mono and Bebas Neue) and imported in `main.ts`, so the app renders correctly in airplane mode. Never add a runtime `@import` of Google Fonts; it fails offline mid-workout, which is exactly when this app is open.
