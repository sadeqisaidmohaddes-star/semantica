# CLAUDE.md — Semantica

Semantic-HTML-first CSS library. Plain, well-structured HTML looks polished with
**zero classes**; opt-in classes cover only patterns HTML has no element for.
Pure CSS, no runtime, no dependencies.

> This repo root **is** the Semantica project. Sibling subfolders
> (`video-compressor/`, `techstack-advisor/`, `clean-code-checker/`,
> `cost-time-estimator/`, `vuln-scanner/`) are **separate projects** with their
> own setups — don't pull them into Semantica's build or docs.

## Goals

1. **Classless by default** — correct semantic HTML renders well untouched.
2. **Opt-in, not opt-out** — components/utilities are added deliberately, never forced.
3. **Themeable from one place** — every value is a `--sui-*` custom property.
4. **Accessible & native-first** — real elements + ARIA; prefer Popover API, `<dialog>`, `<details>` over JS.
5. **Zero-dependency, zero build to consume** — ship one `.css` file.

## Structure

```
src/                 # source, one file per concern (edit here)
  reset.css          # @layer reset   — modern reset
  tokens.css         # @layer tokens  — --sui-* vars + light/dark themes
  base.css           # @layer base    — classless element styling
  forms.css          # @layer base    — classless form controls
  layout.css         # @layer layout  — landmarks + .container/.grid/.stack/...
  components.css      # @layer components — core: button/card/badge/callout/tabs/...
  navigation.css     # @layer components — pagination/breadcrumb/steps/toolbar
  overlays.css       # @layer components — menu(popover)/popover-card/drawer(dialog)
  feedback.css       # @layer components — toast/banner/empty/progress-bar/loading-bar
  data-display.css   # @layer components — table modifiers/stat/timeline/chip
  form-components.css # @layer components — field/input-group/search/segmented/rating
  media-content.css  # @layer components — avatar-group/accordion/divider/ratio/codeblock/prose/hero
  utilities.css      # @layer utilities — escape hatches
dist/                # BUILD OUTPUT — never hand-edit
  semantica.css      # bundle    (~110 KB)
  semantica.min.css  # minified  (~67 KB)
scripts/build.mjs    # zero-dep concat + minify; FILES[] sets order
index.html           # landing/overview showcase
components.html       # full component gallery (every component, live)
```

Cascade order is fixed by `dist`'s first line:
`@layer reset, tokens, base, layout, components, utilities;` — later layers win,
so utilities and components override base regardless of source order.

## Sections (component groups)

- **Core** (`components.css`) — `.button`(+`data-variant`/`-size`), `.card`, `.badge`, `.callout`, `[role=tablist]`, `.switch`, `.avatar`, `[data-tooltip]`, `.spinner`, `.skeleton`, `.button-group`.
- **Navigation** — `.pagination`, `.breadcrumb`, `.steps` (`data-orient`), `.toolbar`.
- **Overlays** — `.menu` (Popover API), `.popover-card`, `.drawer` (`<dialog>`, `data-side`).
- **Feedback** — `.toast`+`.toast-region`, `.banner`, `.empty`, `.progress-bar`, `.loading-bar`.
- **Data** — `table[data-striped|data-compact|data-bordered]`, `.table-wrap`(`data-sticky`), `.stat`, `.timeline`, `.chip`/`.chips`.
- **Forms** — `.field`, `.input-group`, `.search`, `.segmented`, `.rating`.
- **Media/content** — `.avatar-group`, `.accordion`, `.divider`, `.ratio`, `.codeblock`, `.prose`, `.hero`.

Full live reference: `components.html`. API snippets: `README.md`.

## Conventions (match these or the lib drifts)

- One kebab-case root class per component (`.stat`). Variants/sizes/states are **`data-*` attributes**, not extra classes (`.badge[data-variant="success"]`, `button[data-size="lg"]`).
- **Logical properties only**: `inline-size`/`block-size`, `margin-block`/`-inline`, `inset-*`, `border-inline-start`. No `width`/`left`/physical margins.
- Color/space/type/etc. **only** via `--sui-*` tokens (see `tokens.css`). No hardcoded hex (dark mode is token-driven); `#fff` knobs are the one exception.
- Soft tints: `color-mix(in srgb, var(--sui-X) 12%, transparent)`. Transitions: `var(--sui-transition)`.
- Components wrap in `@layer components { … }`; nothing else may restyle bare elements globally.
- Native-first for interactivity (Popover API / `<dialog>` / `<details>`); only `index.html`/`components.html` carry the few JS bits (drawer open, toast spawn, copy).
- Accessibility is non-negotiable: real controls + correct ARIA.

## Build & dev

```bash
npm run build    # src/ -> dist/  (run after ANY src change)
npm run serve    # static server for index.html / components.html
```

`build.mjs` just concatenates `FILES[]` in order and minifies — **add a new
`src/*.css` to that array or it won't ship.** No bundler, no PostCSS.

### Adding a component

1. Pick/extend the matching `src/*.css` (or add a file + register it in `build.mjs` `FILES`).
2. Follow the conventions above; reuse existing tokens.
3. Add a live example to `components.html`.
4. `npm run build`, then eyeball both pages in light + dark.

## Roadmap

- [ ] Gzipped-size budget check in `build.mjs` (warn past threshold).
- [ ] Autoprefix / Lightning CSS pass for wider browser support (`color-mix`, `@layer`, anchor positioning fallbacks).
- [ ] Per-layer partial builds (e.g. `semantica.classless.css` without components).
- [ ] Theme presets beyond accent (radius/density/font scale) + a 2-line theme switcher recipe.
- [ ] Publish to npm; add a CDN usage snippet.
- [ ] Token reference page generated from `tokens.css`.
- [ ] A few CSS regression checks (the lib is untested today — visual eyeball only).

Browser baseline: evergreen Chrome/Firefox/Safari/Edge (`@layer`, `color-mix`,
logical props, `:focus-visible`, Popover API). Anchor positioning is progressive
enhancement with fallbacks.
