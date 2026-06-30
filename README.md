# Semantica

A **semantic-HTML-first CSS library**. Write plain, well-structured HTML and it
looks polished with *zero classes*. When you need a pattern HTML has no element
for, opt into a small, predictable set of components and utilities.

**[Explore the live showcase](https://sadeqisaidmohaddes-star.github.io/semantica/)**

- 🎯 **Classless core** — `<h1>`, `<table>`, `<form>`, `<nav>`, `<dialog>` and friends are styled directly.
- 🌗 **Dark mode** — automatic via `prefers-color-scheme`, or force it with `data-theme`.
- 🎨 **Fully themeable** — every value is a `--sui-*` custom property you can override.
- ♿ **Accessible by default** — visible focus rings, reduced-motion support, ARIA-driven components.
- 🧱 **Cascade layers** — `@layer reset, tokens, base, layout, components, utilities` keeps overrides predictable.
- 🪶 **Dependency-free** — one stylesheet (~68 KB minified, ~12 KB gzipped). No build step required to use it.

---

## Install

### Drop-in

```html
<link rel="stylesheet" href="dist/semantica.css" />
```

### npm

```bash
npm install semantica
```

```css
@import "semantica";          /* full build */
@import "semantica/min";      /* minified */
```

That's it. Now write semantic HTML:

```html
<header>
  <a href="/">My Site</a>
  <nav aria-label="Primary">
    <ul>
      <li><a href="/docs">Docs</a></li>
      <li><a href="/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main>
  <h1>It just works</h1>
  <p>No classes. This already looks good.</p>
</main>
```

Open [`index.html`](index.html) for a full live showcase.

---

## What's classless vs. opt-in

**Classless (styled automatically):** headings, paragraphs, lists, `blockquote`,
`code`/`pre`, `table`, all form controls, `nav`, `header`, `footer`, `main`,
`aside`, `figure`, `details`/`summary`, `dialog`, `progress`, `kbd`, `mark`, and more.

**Opt-in components (add a class):**

- **Core** — `.button` (+ `data-variant`), `.card`, `.badge`, `.callout`, ARIA `[role="tablist"]`, `.switch`, `.avatar`, `[data-tooltip]`, `.spinner`, `.skeleton`, `.button-group`.
- **Navigation** — `.pagination`, `.breadcrumb`, `.steps` (stepper), `.toolbar`.
- **Overlays** — `.menu` (Popover API dropdown), `.popover-card`, `.drawer` (off-canvas `<dialog>`).
- **Feedback** — `.toast` + `.toast-region`, `.banner`, `.empty`, `.progress-bar`, `.loading-bar`.
- **Data** — `table[data-striped|data-compact|data-bordered]`, `.table-wrap` (+ `data-sticky`), `.stat`, `.timeline`, `.chip` / `.chips`.
- **Forms** — `.field`, `.input-group`, `.search`, `.segmented`, `.rating`.
- **Media & content** — `.avatar-group`, `.accordion`, `.divider`, `.ratio`, `.codeblock`, `.prose`, `.hero`.

**Opt-in layout:** `.container`, `.stack`, `.cluster`, `.grid`, `.with-sidebar`, `.center`.

**Utilities:** spacing (`.mt-4`…), text (`.text-center`, `.truncate`, `.text-muted`),
display (`.flex`, `.hidden`), a11y (`.sr-only`, `.skip-link`).

---

## Components at a glance

```html
<!-- Buttons -->
<button>Primary</button>
<button data-variant="secondary">Secondary</button>
<button data-variant="outline" data-size="lg">Big outline</button>
<a class="button" href="/go">Link as button</a>

<!-- Card -->
<article class="card">
  <h3>Title</h3>
  <p>Body text.</p>
  <footer>Meta</footer>
</article>

<!-- Badge -->
<span class="badge" data-variant="success" data-dot>Online</span>

<!-- Callout -->
<aside class="callout" data-variant="warning">
  <strong>Careful.</strong> This needs review.
</aside>

<!-- Responsive grid (no media queries) -->
<div class="grid">
  <article class="card">…</article>
  <article class="card">…</article>
</div>
```

See the full **[component gallery](components.html)** for a live reference of every component below.

---

## More components

Most of these need **zero JavaScript** — they lean on the native Popover API,
`<dialog>`, `<details>`, and real form controls. The few that are inherently
imperative (opening a drawer, spawning a toast, copy-to-clipboard) are wired with
a few lines in [`components.html`](components.html).

### Navigation

```html
<!-- Pagination -->
<nav class="pagination" aria-label="Pagination">
  <ol>
    <li><a href="#" data-nav aria-disabled="true">‹ Prev</a></li>
    <li><a href="#" aria-current="page">1</a></li>
    <li><a href="#">2</a></li>
    <li><span data-ellipsis>…</span></li>
    <li><a href="#" data-nav>Next ›</a></li>
  </ol>
</nav>

<!-- Steps / stepper (also data-orient="vertical") -->
<ol class="steps">
  <li data-state="done">Account</li>
  <li data-state="current">Profile</li>
  <li data-state="todo">Billing</li>
</ol>

<!-- Toolbar -->
<div class="toolbar" role="toolbar" aria-label="Format">
  <div role="group"><button>B</button><button>I</button></div>
  <span role="separator"></span>
  <div role="group" data-align="end"><button>Publish</button></div>
</div>
```

### Overlays (native, no JS to open)

```html
<!-- Dropdown menu via the Popover API -->
<button popovertarget="m" aria-haspopup="menu">Options ▾</button>
<div class="menu" popover id="m" role="menu">
  <button role="menuitem">Profile</button>
  <button role="menuitem">Settings <span data-hint>⌘,</span></button>
  <hr />
  <button role="menuitem" data-variant="danger">Delete</button>
</div>

<!-- Off-canvas drawer (data-side="start|end|top|bottom") -->
<dialog class="drawer" data-side="end" id="filters">…</dialog>
<button onclick="filters.showModal()">Open</button>
```

### Feedback

```html
<!-- Toasts: one fixed region, append .toast nodes to it -->
<div class="toast-region" data-position="bottom-end" role="region" aria-live="polite"></div>
<div class="toast" data-variant="success">
  <span aria-hidden="true">✅</span>
  <div class="toast-body"><strong>Saved</strong> Your changes were stored.</div>
  <button aria-label="Dismiss">×</button>
</div>

<!-- Banner -->
<div class="banner" data-variant="warning" role="region">
  <span aria-hidden="true">⚠️</span>
  <div class="banner-body">Scheduled maintenance Sunday.</div>
  <button aria-label="Dismiss">×</button>
</div>

<!-- Progress (--value drives the fill; data-indeterminate for a sweep) -->
<div class="progress-bar" data-variant="success">
  <div class="progress-bar-label"><span>Storage</span><span>40%</span></div>
  <div role="progressbar" aria-valuenow="40" style="--value:40%"></div>
</div>
```

### Data display

```html
<!-- Table modifiers + responsive sticky-header wrapper -->
<div class="table-wrap" data-sticky>
  <table data-striped data-compact data-bordered>…</table>
</div>

<!-- Stat / KPI -->
<div class="stat">
  <span class="stat-label">Revenue</span>
  <span class="stat-value">$48.2k</span>
  <span class="stat-delta" data-trend="up">12.5%</span>
</div>

<!-- Timeline + chips -->
<ol class="timeline">
  <li data-state="success"><time>09:00</time> Deployed v1.2</li>
</ol>
<div class="chips">
  <span class="chip" data-variant="accent">Design <button aria-label="Remove"></button></span>
</div>
```

### Form components

```html
<!-- Field: label + control + help/error (toggle data-invalid) -->
<div class="field" data-required>
  <label for="e">Email</label>
  <input id="e" type="email" />
  <small data-help>We'll never share it.</small>
  <small data-error>Enter a valid email.</small>
</div>

<!-- Input group, segmented control, rating -->
<div class="input-group"><span class="addon">@</span><input aria-label="Handle" /></div>

<div class="segmented" role="radiogroup" aria-label="View">
  <label><input type="radio" name="v" checked /> List</label>
  <label><input type="radio" name="v" /> Grid</label>
</div>

<fieldset class="rating">
  <legend class="sr-only">Rate</legend>
  <!-- radios in 5→1 order, each followed by its <label> -->
</fieldset>
```

### Media & content

```html
<div class="avatar-group">
  <img class="avatar" src="…" alt="Ada" />
  <span class="avatar" data-count>+3</span>
</div>

<div class="accordion">          <!-- group of native <details> -->
  <details open><summary>Q1</summary><p>A1</p></details>
  <details><summary>Q2</summary><p>A2</p></details>
</div>

<div class="divider"><span>or</span></div>
<div class="ratio" data-ratio="1/1"><img src="…" alt="" /></div>
<article class="prose">…long-form HTML…</article>
<section class="hero" data-align="center">…</section>
```

---

## Theming

Override any token on `:root` (or any scoped element) to retheme everything:

```css
:root {
  --sui-accent: #7c3aed;          /* brand color */
  --sui-radius: 0.25rem;          /* tighter corners */
  --sui-font-sans: "Inter", system-ui, sans-serif;
  --sui-container: 64rem;         /* narrower layout */
}
```

### Dark mode

Dark mode is automatic from the OS. To control it explicitly:

```html
<html data-theme="dark">  <!-- force dark -->
<html data-theme="light"> <!-- force light, ignore OS -->
```

A minimal toggle:

```js
const root = document.documentElement;
root.dataset.theme = root.dataset.theme === "dark" ? "light" : "dark";
```

---

## Token reference

| Group       | Examples |
|-------------|----------|
| Color       | `--sui-bg`, `--sui-surface`, `--sui-text`, `--sui-text-muted`, `--sui-accent`, `--sui-border`, `--sui-success`, `--sui-warning`, `--sui-danger` |
| Type        | `--sui-font-sans`, `--sui-text-base`, `--sui-text-xl`, `--sui-leading-normal`, `--sui-weight-semibold` |
| Spacing     | `--sui-space-1` … `--sui-space-9` (4px step) |
| Sizing      | `--sui-container`, `--sui-container-sm`, `--sui-measure` |
| Radius      | `--sui-radius-sm`, `--sui-radius`, `--sui-radius-lg`, `--sui-radius-full` |
| Shadow      | `--sui-shadow-sm`, `--sui-shadow`, `--sui-shadow-md`, `--sui-shadow-lg` |
| Motion      | `--sui-transition`, `--sui-transition-slow` |

See [`src/tokens.css`](src/tokens.css) for the complete list.

---

## Project structure

```
semantica/
├── src/
│   ├── reset.css        # modern reset           (@layer reset)
│   ├── tokens.css       # design tokens          (@layer tokens)
│   ├── base.css         # classless elements     (@layer base)
│   ├── forms.css        # classless form controls(@layer base)
│   ├── layout.css       # landmarks + primitives (@layer layout)
│   ├── components.css   # core components         (@layer components)
│   ├── navigation.css   # pagination/steps/…      (@layer components)
│   ├── overlays.css     # menu/drawer/popover     (@layer components)
│   ├── feedback.css     # toast/banner/progress   (@layer components)
│   ├── data-display.css # tables/stat/timeline    (@layer components)
│   ├── form-components.css # field/segmented/…    (@layer components)
│   ├── media-content.css   # accordion/hero/…     (@layer components)
│   └── utilities.css    # escape hatches          (@layer utilities)
├── dist/
│   ├── semantica.css    # built bundle
│   └── semantica.min.css
├── scripts/build.mjs    # zero-dependency build
└── index.html           # live showcase
```

### Build from source

```bash
npm run build    # writes dist/semantica.css and dist/semantica.min.css
npm run serve    # preview index.html locally
```

The build concatenates the `src/` modules in cascade-layer order and emits a
minified copy. It has **no dependencies** — plain Node.js.

---

## Browser support

Modern evergreen browsers. Uses `@layer`, `color-mix()`, logical properties,
`:focus-visible`, `:user-invalid`, and `clamp()` — all baseline-available in
current Chrome, Firefox, Safari, and Edge.

## License

MIT
