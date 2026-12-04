# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

CS-Styles (`@oleh-ob/cs-styles`) is a CSS framework for semantic HTML: it targets HTML5 elements and ARIA attributes directly, using classes only where semantics can't cover it (layout objects, theming, some components). Written in SCSS, built with Dart Sass + PostCSS + lightningcss.

Goal: make markup and library usage as simple as possible. Plain semantic HTML should look right with no classes or config; every class, `data-*` attribute, `$enable-*` flag, setting or custom property the consumer has to know is a cost. Prefer fewer knobs, one way to do a thing, and less SCSS for the same output.

The compiled and minified output (`dist/cs-styles.css`, `dist/cs-styles.min.css`) must be as small as possible without losing functionality: no dead or duplicated rules, no declarations the browser or an earlier layer already provides, no selector lists multiplied by `@extend` or long `:is()` repeats when a shorter form gives the same result. Check the size of `dist/` after output-affecting changes.

## Working guidelines

These bias toward caution over speed; for trivial tasks, use judgment.

**Think before coding.** State assumptions explicitly; if uncertain, ask. If a request has several interpretations, present them instead of picking silently. If a simpler approach exists, say so and push back when warranted. If something is unclear, stop, name what's confusing and ask.

**Simplicity first.** Minimum SCSS that solves the problem, nothing speculative: no features beyond what was asked, no mixin/function/placeholder for single-use code, no `$enable-*` flag, setting or token that wasn't requested. If 200 lines could be 50, rewrite it.

**Surgical changes.** Touch only what the task needs: don't "improve" adjacent code, comments or formatting, don't refactor what isn't broken, match the existing style. Remove variables, mixins, placeholders and `@use`s that *your* change made unused; mention pre-existing dead code instead of deleting it unless asked. Every changed line should trace to the request.

**Goal-driven execution.** Turn the task into a verifiable goal and loop until it holds. A refactor means zero diff from `npm run check:diff`; an intended output change means a diff containing exactly that change, with `dist/` size checked. For multi-step tasks, state a brief plan with a check per step (`1. [step] → verify: [check]`).

## Architecture

Entry point is `scss/cs-styles.scss`. The structure is ITCSS: each directory under `scss/` is one layer, with an `_index.scss` that `@use`s its members. `scss/_index.scss` loads every CSS-emitting directory into its cascade layer via `meta.load-css` (order declared in `_layers.scss`: `tokens, generic, elements, objects, components`):

- `settings/` — config flags and design tokens (all `!default`), including the color palette `$theme-colors`; no CSS output
- `tools/` — functions, mixins, icon mixins; no CSS output
- `tokens/` — `--cs-*` custom properties on `:root`: base tokens, theme colors, shadows (`raised`, `overlay`), icons
- `generic/` — reset, app-root isolation
- `elements/` — bare HTML elements and ARIA attributes: document, typography, aria, table, hr
- `objects/` — undecorated layout: container, layout
- `components/` — buttons, forms, inputs, menus, card, header, logo, scheme toggle, etc.

Don't wrap partials in `@layer` themselves: `@extend` from inside a layer leaks the selector out of it. For the same reason keep `%placeholder`s in the layer of their users, not in `tools/`. A new partial goes into the directory of its layer and its `_index.scss`; the partial emits its own CSS, the `_index.scss` only `@use`s it.

Verify refactors with `npm run build && npm run check:diff` (diff of `dist/cs-styles.css` against `.baseline/cs-styles.css`, gitignored; refresh the baseline after intended output changes).

Design tokens flow one way: `settings/_index.scss` (all `!default`) → consumed by the other directories → overridable by consumers via the `with (...)` config block at `@use` time in `cs-styles.scss`. A new visual value shared across modules (or a core design value) goes into `settings/` as a token rather than being hardcoded. A value used by a single module stays local to that module: don't create a new variable in `settings/` or a `--cs-*` property on `:root` in `tokens/_base.scss` for it. `_base.scss` holds only shared or core values.

Classless first: style through elements, ARIA roles/attributes and structural selectors. Add a class only when there is no other alternative (a layout object, theming, a component no element or role can express). Before introducing a class, check whether an element, `role`, `aria-*` or context selector already covers it.

Write `role`/`aria-*` selectors only through `sel(key)` from `tools/_selectors.scss` (stylelint rejects raw ones): the map pairs each with the class of the class build (`scss/cl-styles.scss`, `$markup: class` → `dist/cl-styles.css`). A new ARIA selector is a new map row with its class, or `null` when the class build needs no rule.

State goes on ARIA attributes, not `data-*`: prefer an `aria-*` whenever the role supports it (`[aria-pressed="true"]` for toggle buttons, `aria-checked`/`aria-selected` for menu items). `data-*` only where ARIA has no equivalent: `data-hovered`/`data-focused` for headless UI libs, `data-theme`, `data-theme-toggle`, `data-theme-switcher`, `data-btn` (button variants).

Theming: `--cs-*` CSS custom properties are the public runtime API for colors/tokens; `data-theme="dark"` is the public switch mechanism. Colors are one hand-written map `$theme-colors: (light: (...), dark: (...))` in `settings/_index.scss`, every key emitted as `--cs-<role>`. Roles carry M3 names with one purpose each (see `THEME-DESIGN.md`): `primary`/`on-primary`, `surface`/`on-surface`, `on-surface-variant`, `outline`, `outline-variant`, `surface-container`, `error`, `warning`, `success`. Build components from these roles; a new role is a deliberate palette change, not a per-component addition. Built-in icons (`settings/_icons.scss`) hold only the ones the library uses; the rest live in the opt-in `settings/_icons-extra.scss`.

## Conventions (enforced by stylelint.config.mjs)

Reference `docs\scss-conventions.md` for detailed conventions.
