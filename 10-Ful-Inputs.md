# ful inputs

The text-like fields: `ful-input` (and its textarea flavor), `ful-checkbox`, `ful-radio-group`. For files see [files](12-Ful-Files), for dates and times [temporals](13-Ful-Temporal-inputs), for combos [select](11-Ful-Select).

All three share the [core protocols](08-Ful-Core-concepts): `disabled` claims, `readonly`, `required` → `aria-required`, `setCustomValidity`, `change` events with `{ value }` details, `input-*` forwarding; Enter submits the surrounding form on `ful-input` and its derivatives (checkbox and radio-group have no Enter behavior).

## ful-input

![an input with affixes on both sides](images/input.png)

A single-line input — any native type — or a textarea. Form-associated; inner control detached from outer forms.

### Attributes

| Attribute | Type | Default | Description |
|---|---|---|---|
| `type` | string | `text` | any native input type; the literal `textarea` renders a `<textarea>` |
| `value` | string | `null` | blank normalizes to `null` |
| `placeholder` | string | — | hint inside the control |
| `readonly` | presence | — | inner readOnly + host reflection |
| `required` | presence | — | `aria-required` on the inner control |
| `mask` | string | — | regex source; **matches are stripped** from the value on every keystroke, caret preserved among surviving characters (`mask="[^0-9]"` = digits only — matches are removed, so negate the class of what you keep) |
| `uppercase` | presence | — | value getter upper-cases |
| `trim` | presence | — | value getter trims |
| `v-type` | string | — | `number`: the value getter decodes to a number, an explicit opt in like the select's `k-type` — blank stays `null`, a value that does not decode is kept as it is; an undeclared `type` defaults to `number` (a declared one wins) |
| `input-*` | any | — | forwarded to the inner control |

```html
<ful-input name="vat" mask="[^0-9A-Z]" required>
    VAT number
    <template slot="info">as printed on the invoice</template>
</ful-input>
```

### Slots

`default` (the label), `info` (label-adjacent hint area), `before`/`after` (inside `ful-affix` cells — icons, buttons, `@` signs).

### Events

`change` — `{ value }` — the inner input's change, republished from the host.

## ful-checkbox

![a checkbox and a switch, both checked](images/checkbox.png)

A checkbox or a switch, its label beside the control stretched across the row and wired to it through aria (the whole row is the hit area).

| Attribute | Type | Default | Description |
|---|---|---|---|
| `value` | boolean | `false` | the checked state |
| `type` | string | `check` | `switch` renders a `role="switch"` toggle |
| `readonly` | presence | — | the `ful-choice` container goes `inert`: clicks do not toggle, the value still submits |
| `required` | presence | — | `aria-required` |
| `input-*` | any | — | forwarded to the inner input |

Slots: `default` (the label), `info`. `change` detail: `{ value: boolean }`, exactly one per toggle.

```html
<ful-checkbox name="marketing" type="switch">
    Send me the newsletter
</ful-checkbox>
```

## ful-radio-group

![a radio group with three options, one checked](images/radio-group.png)

A fieldset of radios authored as placeholder children — the text of each `ful-radio` is its label, its attributes land on the native input:

```html
<ful-radio-group name="size" value="m">
    Pick a size
    <ful-radio value="s">Small</ful-radio>
    <ful-radio value="m">Medium</ful-radio>
    <ful-radio value="l">Large</ful-radio>
    <template slot="header">sizes run one small</template>
</ful-radio-group>
```

| Attribute | Type | Default | Description |
|---|---|---|---|
| `value` | string / boolean | `null` | checks the matching radio (`null` unchecks all) |
| `type` | string | — | `boolean`: values decode to real booleans |
| `readonly` | presence | — | fieldset `inert` |
| `input-*` | any | — | forwarded to **every** generated input |

Slots: `default` (becomes the `<legend>`, hosts the `ful-radio` placeholders), `header`, `footer`.

An absent `name` is auto-generated (a unique id): groups never leak into each other, and the generated inner inputs carry a `-ignore` suffix plus `form=""` so only the host submits. `change` detail: `{ value }` — the checked radio's value (a boolean under `type="boolean"`), `null` when none.

## A note on labels

The `default` slot is the label, rendered as a real `<label>`/`<legend>` wired to the control — screen readers get the association for free, and clicking the text toggles/focuses the control.
