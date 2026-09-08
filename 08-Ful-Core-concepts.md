# ful: core concepts

The conventions every `ful-*` element follows. Knowing these five protocols, any element's behavior follows from its attribute table.

## The disabled claim protocol

`disabled` follows native semantics, exactly:

```mermaid
flowchart LR
    A["disabled attribute on the field<br/>(the author's claim)"] --> C{"effective state<br/>matches :disabled ?"}
    B["disabled fieldset ancestry<br/>(the platform's word)"] --> C
    C -- "claim or ancestry" --> D["control disabled, dimmed styling,<br/>absent from form.values"]
    E[".disabled property"] -.->|reflects the claim only| A
```

- the attribute on the field is the author's **claim** — nothing but the author ever writes it
- the effective state is the platform-composed one: claim **or** a disabled `<fieldset>` ancestry, readable as `el.matches(':disabled')`
- the `disabled` **property** reflects the claim only, like a native input's: a field disabled solely by its ancestry reads `.disabled === false` (changed in 8.0.2 — ask `matches(':disabled')` for the effective state)

The scenarios, as with a native control:

| Scenario | Result |
|---|---|
| claim set, no disabled ancestry | disabled: matches `:disabled`, dimmed, absent from `form.values` |
| disabled `<fieldset>` ancestry, at any time | disabled through the ancestry, follows the fieldset back to enabled |
| claim set before or while the fieldset is disabled, then the fieldset is re-enabled | still disabled: the claim survives, regardless of order |
| claim released while the ancestry is still disabled | still matches `:disabled` through the ancestry |
| inside the first `<legend>` of a `<fieldset disabled>` | not disabled: the platform exempts the legend's children |

`readonly` is the same shape (inner control readOnly, host attribute reflected) with one addition: readonly groups (`ful-radio-group`, readonly filters, `ful-input-file`) go `inert`, so their popovers cannot open and their toggles do not fire — but the value still submits.

## Form association

Every field is a form-associated custom element wrapping a native control. The **inner** control carries `form=""` — it is detached from any outer form — so the host is the single form citizen: it appears in `form.elements`, answers `form.values` extraction, and submits its `name`. Fields inside a `ful-form` are picked up automatically; fields in a plain form work too.

`Attributes.forward('input-', host, innerControl)` is the addressing convention: any `input-*` attribute on the host lands, prefix stripped, on the inner control:

```html
<ful-input input-placeholder="MM/DD" input-inputmode="numeric" input-maxlength="10">
```

## Validation

- `required` maps to `aria-required` on the inner control (native `required` would double-validate)
- `setCustomValidity(msg)` on any field: a truthy message sets the custom error and renders it into the field's `ful-field-error`; falsy clears both. ful forms call it for you from the server's `problems` (see [forms](09-Ful-Forms#error-mapping))
- `ful-form` sets `novalidate` on the inner form: the native tooltips are suppressed, validation is yours and the server's

Announcements follow WCAG 4.1.3 by default: `ful-field-error` is a polite live region. A form with `scroll-on-error` turns the live region `off` while it moves focus, so each error is announced exactly once through the focused field.

## The change event

Every field stops the inner control's native `change` and republishes it from the host: it **bubbles**, it is not cancelable, and its detail is `{ value }` — the same value the form extracts:

```js
form.addEventListener('change', e => console.log(e.target, e.detail.value));
```

## Structural tags

Not custom elements — style-only hooks the templates render and your css can target:

| Tag | Role |
|---|---|
| `ful-control-group` | the row wrapping a control and its affixes |
| `ful-affix` | an affix cell (icons, buttons, operator menus) |
| `ful-control` | a plain layout wrapper |
| `ful-icon` | an inline svg-mask icon (`<ful-icon name="search">`) |
| `ful-badge` | a removable value chip (multiple selects) |
| `ful-item-list` / `ful-item` | the list of chosen files/entries under a field |
| `ful-field-error` / `ful-field-warning(s)` | per-field error/warning targets |
| `ful-errors` | the global form error banner |
| `ful-choice` | the checkbox/switch wrapper |
| `ful-spinner` | the busy indicator — a style-only tag, not an element: the glyph is its own pseudo-element, the label its children |
| `ful-note` | the tooltip's anchored popover bubble |
| `ful-toast` | a toast item; whoever hosts toasts is the region |
| `ful-tablist` / `ful-accordion-group` / `ful-steps` | the tabs, accordion and wizard anchors |
| `ful-table-wrapper` / `ful-pagination-bar` / `ful-radio-list` | the table, pagination and radio-group anchors |

## Theming

`ful.css` is self-contained: no bootstrap, no icon fonts, no javascript. Every element is themed through the `--ful-*` custom properties (density included: `--ful-controls-height` sizes every control uniformly), and the structural styling hooks are the style-only tags below. Focus and invalid rings derive from the accents through `color-mix`, and the palette is dark-mode aware through `light-dark()`. The full token inventory, the customization and the icon system: [theming](15-Theming).

## Utilities

On the `ful` global:

- **`Timing`** — `sleep(ms)`; `debounce(ms, fn, options?)` and `throttle(ms, fn, options?)` both return `[fn, abort]`. Throttle options: `THROTTLE_NO_LEADING`, `THROTTLE_NO_TRAILING`; debounce `DEBOUNCE_IMMEDIATE` fires the leading edge only. Both keep working after `abort()`.
- **`AsyncEvents`** — `fireAsync(el, evt, { mode })` awaits async listeners (`broadcast` all, `pipeline` at most one — its resolved value flows on, `delegate` exactly one); `asyncOn(el, type, fn)` registers one; `mixInto(...classes)` installs all three as methods.
- **`Bindings`** — the extraction/mutation engine behind `form.values` (`extractFrom`, `mutateIn`, `mutate`, `flatten`, `errors`).
- **`LocalStorage` / `SessionStorage`** — `save(k, v)`/`load(k)`/`remove(k)`/`pop(k)`; **`VersionedLocalStorage` / `VersionedSessionStorage`** — `save(key, revision, data)`/`load(key, revision)`, evicting on revision mismatch.

## Built-in message keys

The `l10n` overlay the plugin bakes, overridable through `translations`:

| Key | Used by |
|---|---|
| `pagination.showing`, `pagination.previous`, `pagination.next`, `pagination.reload`, `pagination.navigation` | `ful-pagination` |
| `table.initial`, `table.error`, `table.nodata` | `ful-table` states |
| `dropdown.empty`, `select.remove` | `ful-select` |
| `files.dropzonelabel`, `files.remove`, `files.unacceptablefiletype`, `files.maxfilesizeexceeded`, `files.maxtotalsizeexceeded`, `files.maxfilesexceeded` | `ful-input-file` |
| `filters.op.*` (one per operator), `filters.sensitivity.*`, `filters.boolean.*` | `ful-filter-*` |
| `info.tooltip`, `dialog.acknowledge`, `drawer.close` | `ful-tooltip`, `ful-dialog`, `ful-drawer` |
| `toast.region`, `toast.dismiss` | `ful-toasts` |
| `wizard.progress` | `ful-wizard` |

See [Localization](05-Localization) for the message syntax and the override mechanism.
