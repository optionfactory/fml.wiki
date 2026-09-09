# ful-select

A combobox-style select: a searchable single field or a chip-based multiple, fed by slotted options or a remote loader, keyboard-complete, and form-associated like every ful field.

![a single select with a picked value](images/select.png)

```html
<ful-select name="country" required>
    Country
    <select slot="options">
        <option value="it">Italy</option>
        <option value="fr">France</option>
        <option value="de">Germany</option>
    </select>
</ful-select>
```

## Options: the loader system

Where options come from is the `loader` attribute (registry component key, default `loaders:select`). The built-in loader picks its strategy from the element's attributes:

| Setup | Strategy |
|---|---|
| `<select slot="options">` slotted | **in-memory**: the options *are* the data — `[value, label]` per row |
| `src` (+ `method`, default `POST`) | **remote**: fetched once through the `http-client` component, kept in memory |
| `src` + `mode="chunked"` | **partial remote**: queried per search (`load(needle)`), keys resolved individually (`exact`) |

Remote-specific attributes:

| Attribute | Description |
|---|---|
| `preload` | fetch at render instead of first open |
| `revision` | cache the fetch in `VersionedLocalStorage` keyed `method@url`, evicted when the revision changes |
| `k-expr` / `l-expr` / `m-expr` | expressions picking key / label / metadata (arrays of extra fields) out of each row; `d-expr` picks the rows array out of the response (default: the response itself) |
| `response-mapper` | registry component, `(response) => entries` — the no-expression alternative |

An entry is `[key, label, ...metadata]`. `k-expr`/`l-expr` evaluate against each row (`d-expr`'s result), so `k-expr="id" l-expr="description"` reads a json array of objects directly — but the expression mapping engages only when **both** `k-expr` and `l-expr` are present; with either missing, `response-mapper` (or the identity) takes over.

### Typed keys: `k-type`

`k-type="number"` or `"boolean"` coerces keys at every boundary (attribute, assignment, loader answers, dropdown picks) — the value, the `change` detail and the submitted payload all carry real numbers/booleans. Undecodable keys are kept as they are; the default is strings.

### Custom loaders

```js
ftl.registry.defineComponent('loaders:countries', {
    create: (el, { options }) => ({
        async prefetch() {},                    // optional, awaited at render
        async load(needle) { return entries; }, // entries: [key, label, ...metadata]
        async exact(...keys) { return entries; },
    }),
});
```

Live access from javascript: `await select.withLoader(async loader => loader.load('ita'))`. The built-in in-memory loader also exposes `update(data)` and the remote one `reconfigureUrl(url)`.

## Selection

### Single

`value` is the key (or `null`); the field mirrors the label at rest, selected-on-focus so typing replaces it whole. Clicking anywhere on the field toggles the dropdown; opening from rest offers every option — the displayed label is never the search needle.

### Multiple

![a multiple select carrying two chips](images/select-multiple.png)

`multiple` switches to chips: the value is an array of keys (comma-separated in the attribute), each selected key a `ful-badge` before the input, removable in place. `itemlist` additionally renders the selection as a `ful-item-list` under the field. An empty multiple select submits `[]`.

A `<template slot="items">` reshapes each item-list entry over the `entries` overlay the stock chip renders from: each entry is a `{ key, label, metadata }` object, the same vocabulary the `change` detail speaks, and the remove button keeps its wiring.

```html
<template slot="items">
    <ful-item data-tpl-each="entries" data-tpl-var="entry" data-tpl-data-key="entry.key">
        <div><em>{{ entry.label }}</em><button type="button" data-tpl-aria-label="#l10n:t('select.remove')"><ful-icon name="x-lg" aria-hidden="true"></ful-icon></button></div>
    </ful-item>
</template>
```

`entry` reads back the resolved selection as `{ key, label, metadata }` (an array of them when multiple): the same vocabulary the `change` detail and the items overlay speak.

```html
<ful-select multiple name="tags" value="a,b">
    Tags
    <select slot="options">...</select>
</ful-select>
```

## Keyboard

![the select's dropdown open, highlight on the selection](images/select-open.png)

| Key | Behavior |
|---|---|
| click on field | toggle; opening clears the label and searches |
| `ArrowDown`/`ArrowUp` | open and move the highlight (move when open) |
| `Alt+ArrowDown` / `Alt+ArrowUp` | open / close without moving |
| `Home` / `End` | first / last option |
| `PageUp` / `PageDown` | page through, one visible page at a time |
| `Enter` | open: accept the highlighted option; closed: submit the form |
| `Escape` | close and restore the current selection's label (aborts a pending search) |
| `Tab` | close without picking |
| typing | the needle, throttled 400 ms into `load(needle)` |
| `Backspace` (caret at 0) | remove the last chip (multiple) / clear the selection (single) |
| `ArrowLeft` (caret at 0) | focus the last chip; arrows walk the chips, `Enter`/`Space`/`Backspace`/`Delete` remove the focused one, `Escape` returns to the field |

The highlighted option is announced through `aria-activedescendant`; opening highlights the current selection; empty results announce a localized "No results" with no empty listbox exposed.

## Attributes and slots

| Attribute | Type | Default | Description |
|---|---|---|---|
| `value` | string / csv / array | `null` | keys; with `multiple`, csv of keys |
| `multiple` | presence | — | multiple selection |
| `itemlist` | presence | — | render the `ful-item-list` |
| `k-type` | `string`\|`number`\|`boolean` | `string` | key coercion |
| `loader` | string | `loaders:select` | registry loader key |
| `src` / `method` / `mode` / `preload` / `revision` | — | — | remote loader setup |
| `k-expr` / `l-expr` / `m-expr` / `d-expr` / `response-mapper` | — | — | response mapping |
| `readonly` / `required` | presence | — | core protocols |
| `input-*` | any | — | forwarded to the combobox input |

Slots: `default` (label), `info`, `before`/`after` (inside `ful-affix`), `options` (the data), `dropdown` (a custom option template).

### The dropdown template

The `dropdown` slot replaces the built-in option row. It renders per entry with `self` bound to `{ index, key, label, metadata }`:

```html
<template slot="dropdown">
    <li data-tpl-each="self" data-tpl-value="index" role="option">
        <ful-icon name="star"></ful-icon> {{ label }}
    </li>
</template>
```

## Events

`change` — bubbles, `{ value }` — on pick or removal. `value` is `{ key, label, metadata }` for a single (or `null`), an array of the same for a multiple. The submitted value (form extraction) is the bare key / key array.
