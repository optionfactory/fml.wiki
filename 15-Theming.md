# Theming

`ful.css` is the whole design system: one stylesheet, no bootstrap, no icon fonts, no javascript. Every visual decision hangs off `--ful-*` custom properties; the structural styling hooks are the style-only tags (`ful-control-group`, `ful-affix`, `ful-control`, `ful-icon`, `ful-choice`, `ful-badge`, …) the templates render.

Until an element upgrades it stays invisible rather than flashing unstyled — `*:has(> ful-control-group):not(:defined) { visibility: hidden }` — so no-content flash fighting is done for you.

## The tokens

Base palette, defined on `:root`:

| Token | Default | Drives |
|---|---|---|
| `--ful-color` / `--ful-bg` | `light-dark(#212529, #dee2e6)` / `light-dark(#fff, #212529)` | text and surfaces |
| `--ful-border-width` / `--ful-border-radius` | `1px` / `0.375rem` | every border and corner |
| `--ful-border-color` | `light-dark(#dee2e6, #495057)` | resting borders |
| `--ful-disabled-bg` | `light-dark(#e9ecef, #343a40)` | disabled surfaces, scrollbar track |
| `--ful-selected-bg` | `light-dark(#f8f9fa, #343a40)` | selected rows, chips (`ful-badge`), selected dropdown items — checked radio cards carry their own `--ful-radio-group-label-checked-bg` |
| `--ful-active-color` / `--ful-active-bg` | `white` / `#007376` | the accent: active options, buttons, pagination |
| `--ful-focus-border-color` / `--ful-focus-box-shadow` | derived from `--ful-active-bg` via `color-mix` | the focus ring |
| `--ful-invalid-color` / `--ful-invalid-border-color` / `--ful-invalid-box-shadow` | `#dc3545` + derived | the invalid ring and error text |
| `--ful-error-*` / `--ful-warning-*` | red / amber triads | `ful-errors` banner, `ful-field-warning` |
| `--ful-scrollbar-*` | width `12px`, track `--ful-disabled-bg`, thumb `--ful-active-bg` | dropdown scrollbar |
| `--ful-controls-bg/-border-width/-border-radius/-border-color` | alias the base tokens | the control chrome |
| `--ful-controls-height` | `calc(1.5em + 0.75rem + 2px)` | **density**: every control's height |

`--ful-border-width`, `--ful-border-radius` and the scrollbar widths are registered with `@property` (typed, inherited, with initial values), so they behave as real inherited custom properties everywhere.

Derived values are the point of the arrangement: the focus ring is `color-mix(in srgb, var(--ful-active-bg) …)` and the invalid ring mixes `--ful-invalid-color` — **retune the accent, and every ring, glow and active surface follows**. No color is hardcoded where a token could carry it (a few literals survive in inline svg strokes and the spinner backdrop).

## Customizing

Override on `:root` for the page, or on any subtree to theme a region:

```css
:root {
    --ful-active-bg: #6741d9;                 /* your accent: rings, actives, thumb follow */
    --ful-invalid-color: #b3261e;
    --ful-border-radius: 0;                   /* squarer */
    --ful-controls-height: 2.75rem;           /* denser or roomier, uniformly */
}

.sidebar {                    /* a dark pocket without a second theme */
    --ful-bg: #1c1f26;
    --ful-color: #e6e8ec;
    --ful-border-color: #333945;
}
```

Dark mode is `light-dark()`: the palette flips when the page declares `color-scheme: dark` (`<html style="color-scheme: dark">` or `light dark` for auto). If your brand defines explicit pairs instead, overriding the `light-dark()` tokens with plain values is fine too.

### Per-component namespaces

Components alias or extend the base tokens under their own prefixes — retune just one widget without touching the system:

| Prefix | Component |
|---|---|
| `--ful-dropdown-*` | the select dropdown: colors, border, scrollbar, radius |
| `--ful-spinner-icon-*` | the spinner: size, border width, color, animation |
| `--ful-radio-group-label-*` | radio card borders and the checked card's background |

The filter operator/sensitivity buttons keep a fixed `min-width` (4rem / 2.5rem) so filter rows never jiggle when the operator changes; `--ful-filter-operator` is the css *anchor name* their popovers attach to, not a themable token.

## Icons

Icons are `ful-icon` elements — an empty inline box (`1em`, `vertical-align: -0.125em`) painted with `background-color: currentcolor` behind an svg `mask-image`, so they inherit text color for free and scale with the font:

```html
<ful-icon name="search" aria-hidden="true"></ful-icon>
```

Built-in shapes (from bootstrap-icons 1.11.3, MIT): `search`, `chevron-left`, `chevron-right`, `arrow-clockwise`, `x-lg`, `arrow-up`, `arrow-down`, `inbox`, `star`.

Adding your own is one css rule per shape:

```css
ful-icon[name='bell'] {
    mask-image: url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' width='16' height='16' fill='black' viewBox='0 0 16 16'><path d='…'/></svg>");
}
```

Where components pick icons it is static config, assignable before `configure()`:

```js
ful.Pagination.config = { ...ful.Pagination.config, reloadIcon: 'arrow-repeat' };
ful.Table.config = { ...ful.Table.config, searchIcon: 'magnifier' };
```

## Structural hooks

Components render structure, classes are yours to add. The hooks that carry styling:

- `ful-control-group` — the control's row; it rings on `:has(:focus-visible)`, dims when disabled, reddens when `:invalid` (see [core concepts](08-Ful-Core-concepts))
- `ful-affix` — a cell inside the row (icons, `@`, buttons)
- labels: the field's real `<label>`/`<legend>` is styled directly, `required` adds the `*` marker through `::before`
- internal parts also carry `data-ref` attributes (`[data-ref=dropzone]`, `[data-ref=value1]`, …) — handy for targeted overrides, though they are the components' internals, not a promised api: prefer the tokens and the tags

When [building your own components](16-Custom-components), reuse `ful-control-group` and `ful-affix` in your template: the chrome, focus and disabled styling arrive for free, and your control stays themeable by the same tokens.
