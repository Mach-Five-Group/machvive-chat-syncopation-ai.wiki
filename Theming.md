# Theming

One copy of the palette, in
`src/wc/machvive-chat-syncopation-services/theme.js`. Every component interpolates
`THEME_CSS` at the top of its own stylesheet.

## Restyling

Custom properties inherit **through** shadow boundaries where ordinary styles do
not, so you restyle everything by setting tokens once. No `::part` surgery, no
`!important`.

```css
machvive-chat-syncopation {
  --mcs-accent: #7b2d8e;
  --mcs-accent-fg: #ffffff;
  --mcs-user-bg: #f3e8f7;
  --mcs-radius: 4px;
  --mcs-font: 'Inter', system-ui, sans-serif;
  --mcs-height: 40rem;
}
```

Or globally:

```css
:root {
  --mcs-accent: #7b2d8e;
}
```

## Tokens

| Token | Light | Dark | Used for |
| --- | --- | --- | --- |
| `--mcs-fg` | `#1a1a1a` | `#e8eaed` | Body text |
| `--mcs-muted` | `#6e6e6e` | `#9aa0a6` | Timestamps, notes, system turns |
| `--mcs-bg` | `#ffffff` | `#1f2125` | Component surface |
| `--mcs-surface` | `#f6f7f9` | `#282b30` | Headers, the CLI, inset areas |
| `--mcs-user-bg` | `#e8f0fe` | `#1e3a5f` | The user's bubbles |
| `--mcs-assistant-bg` | `#f3f4f6` | `#2b2f36` | Reply bubbles |
| `--mcs-border` | `#e2e4e8` | `#3c4046` | Rules and outlines |
| `--mcs-accent` | `#1565c0` | `#5b9bf8` | Send button, focus ring, CLI sigil |
| `--mcs-accent-fg` | `#ffffff` | `#0b1220` | Text *on* the accent |
| `--mcs-danger` | `#a4161a` | `#ff9d97` | Error turns, delete controls |
| `--mcs-radius` | `12px` | — | Corner rounding |
| `--mcs-font` | system UI stack | — | Body font |
| `--mcs-mono` | system mono stack | — | CLI and inspector |

Layout tokens: `--mcs-height` (container, `32rem`),
`--mcs-inspector-height` (`14rem`), `--mcs-history-height` (`14rem`).

## Dark mode

Theming is *scope*, and it inherits down the page. Set the scheme anywhere — the
nearest scoped ancestor wins, so one page can hold a dark surface and a light one:

```html
<body data-mcs-theme="light">
  <section data-mcs-theme="dark">
    <machvive-chat-syncopation></…>                    <!-- dark, from the section -->
    <machvive-chat-syncopation data-mcs-theme="light"></…>  <!-- light, overriding -->
  </section>
</body>
```

With no scope attribute anywhere, `prefers-color-scheme` decides. There is no
per-component theme logic — the component reads whatever token the nearest scope
set, and that is the whole mechanism.

### The cascade order is load-bearing

```css
:root { /* light tokens (the OS-light default) */ }

@media (prefers-color-scheme: dark) {
  :root:not([data-mcs-theme]) { /* dark tokens */ }
}

[data-mcs-theme="light"] { /* light tokens, again */ }
[data-mcs-theme="dark"]  { /* dark tokens, again */ }
```

Three things are doing work here, and a test asserts the ordering:

1. The `:not([data-mcs-theme])` guard inside the media query is what lets a scoped
   choice win over the OS.
2. The explicit `[data-mcs-theme]` scopes come **after** the media query. At equal
   specificity later wins, so declaring them earlier would make a scoped choice lose
   to the OS — silently, and only for some users.
3. `color-scheme` must stay declared on each scope, or the browser paints light
   scrollbars, select popups and checkboxes onto a dark panel.

## Four rules with shipped defects behind them

If you add a component or restyle one, these are not style preferences. Each one is
a bug that reached production in this family of packages.

### 1. Read tokens; never *set* a public token on `:host`

A component reads `var(--mcs-bg, <fallback>)` — the token inherits from the nearest
scope, the fallback covers a page with no scope at all. The one thing a component
must not do is set a public `--mcs-*` token on its own `:host`: `:host` outranks
the page's `:root` on specificity, so a literal there silently overrides the very
configuration drag-and-drop depends on. A test fails on any `:host { --mcs-*: … }`.

### 2. Form controls need an explicit `color`

Controls do not inherit `color` from `:host`. Without one, the UA supplies a
per-theme default — which is how every button in the sibling package rendered **white
text on a white background, at 1:1 contrast**, for everyone using dark mode. It
passed 145 tests. `CONTROL_CSS` exists for this and sets `color` and `background` on
`button, input, textarea, select`.

### 3. A component that themes its text must paint its own background

Analytics in the sibling package set a light `color` under a dark theme with no
`background`. Inside a light page its text rendered at **1.21:1** — light on light.
If a `:host` block sets `color`, it sets `background` too. A test enforces exactly
that pairing.

### 4. Every colour token needs a dark value

A token defined only in the light block inherits the light value under dark, which
is rule 3 arriving by a different road. A test compares the two token sets.

## Contrast is not something to eyeball

jsdom has no layout engine and no computed style, so the test suite is structurally
blind to contrast, overflow and stacking. Two real bugs shipped past a green suite
in the sibling package for this reason.

Measure it, in a real browser, across all six combinations (OS light/dark ×
`theme` unset/light/dark). That audit is what caught `--mv-faint: #888` sitting at
**3.54:1** on white — below the WCAG AA threshold of 4.5:1, and already released.

A minimal harness:

```javascript
import { chromium } from 'playwright';

// The cached Playwright Chromium is a version behind on some machines and fails
// to launch; use the installed Chrome.
const browser = await chromium.launch({ channel: 'chrome' });

for (const colorScheme of ['light', 'dark']) {
  for (const theme of [null, 'light', 'dark']) {
    const page = await browser.newPage({ colorScheme });
    await page.goto('http://localhost:4173/');
    if (theme) await page.evaluate((t) => {
      document.querySelector('machvive-chat-syncopation').setAttribute('data-mcs-theme', t);
    }, theme);

    const ratio = await page.evaluate(() => {
      const el = document.querySelector('machvive-chat-syncopation-canvas')
        .shadowRoot.querySelector('.bubble');
      const style = getComputedStyle(el);
      return contrast(style.color, style.backgroundColor);   // your WCAG helper
    });

    console.log(colorScheme, theme ?? 'auto', ratio.toFixed(2));
    await page.close();
  }
}
```

## Motion and the rest

`prefers-reduced-motion: reduce` disables the streaming caret animation and smooth
scrolling. If you add motion, honour it — a test fails on any `animation:` or
`transition:` in a component that has no `prefers-reduced-motion` block.

Focus uses `:focus-visible` with a 2px `--mcs-accent` outline and an offset, because
the UA default ring disappears against a dark surface.

## Motifs

A *theme* answers "bright or dark". A *motif* answers "what personality" — a named
bundle of the same `--mcs-*` tokens, with a light set and a dark set. Motif is its
own scope attribute, orthogonal to the scheme:

```html
<machvive-chat-syncopation data-mcs-motif="artdeco">                    <!-- light or dark follows the scheme -->
<machvive-chat-syncopation data-mcs-motif="artdeco" data-mcs-theme="dark">  <!-- forced dark -->
```

Built-ins: `corp`, `artdeco`. Register your own like a transport — no forking:

```js
services.registerTheme('brand', {
  light: { accent: '#123456', 'accent-fg': '#ffffff', radius: '8px' },
  dark:  { accent: '#6ea8ff', 'accent-fg': '#0b1220', radius: '8px' }
});
```

A motif may only set tokens the theme defines (a test rejects invented tokens), and
the scheme scope picks which set is in force. Motif scope rules live in the hoisted
theme stylesheet alongside the base ones, so a motif is just another scope. Each
motif also sets the scrollbar tokens (`scroll-track`, `scroll-thumb`,
`scroll-thumb-hover`) so the canvas scrollbar follows the motif. Registration
announces `theme:registered` on the bus.

Each motif palette needs the contrast audit above, per light/dark set — a motif is
not done when its colours look right, it is done when they measure right.

Next: [Data Agency](Data-Agency).
