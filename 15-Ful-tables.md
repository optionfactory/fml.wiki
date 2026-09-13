# ful tables

`ful-table` renders paginated, sortable, filterable data from a loader, remote or in-memory, with `ful-pagination` and `ful-sorter` integrated and a `ful-form`-wrapped filter slot. No javascript is required to assemble it.

![a loaded table with sorting and pagination](images/table.png)

```html
<ful-table src="/api/users" autoload page-size="10">
    <div slot="filters">
        <ful-filter-text name="byName">Name</ful-filter-text>
        <ful-filter-boolean name="byActive">Active</ful-filter-boolean>
        <button type="submit">Search</button>
    </div>
    <template slot="schema">
        <schema>
            <column title="ID" sorter="id" order="asc">{{ id }}</column>
            <column title="Email">{{ email }}</column>
            <column title="Created">{{ createdAt }}</column>
        </schema>
    </template>
</ful-table>
```

## Attributes

| Attribute | Default | Description |
|---|---|---|
| `src` |  | endpoint url; absent → an in-memory loader fed through `withLoader` |
| `method` | `GET` | http method of the remote loader |
| `page-size` | `10` | items per page; stays live, see below |
| `autoload` |  | fire the first load at render (un-awaited: it never blocks `ftl:ready`) |
| `loader` | `loaders:table` | registry component key of the loader |
| `table-*` |  | forwarded, stripped, onto the inner `<table>` (`table-class` merges) |

`page-size` is the one attribute that stays live after the upgrade: writing it, as an attribute or as the `pageSize` property, reloads from the first page, since the page index means nothing under a new size. That is what a rows-per-page control is:

```js
picker.addEventListener('change', (e) => { table.pageSize = e.detail.value; });
```

A table that has not been asked to load yet, one with no `autoload` and no `reload()` behind it, only records the size instead of starting a load. Removing the attribute restores the default of ten. Everything else about the request, the sort and the filters included, survives the change.

Slots: `schema` (required: a `<template slot="schema">` holding one `<schema>`), `filters` (any content, wrapped in a generated `ful-form`), `caption`, `footer`.

## The schema

```html
<template slot="schema">
    <schema class="tight">
        <column title="ID" sorter="id" order="asc">{{ id }}</column>
        <column sorter="email">
            <title>{{ #l10n:t('app.email') }}</title>
            <a data-tpl-href="`mailto:{email}`">{{ email }}</a>
        </column>
    </schema>
</template>
```

- `<schema>` attributes land on both the header and the row `<tr>`.
- `<column>` attributes land on the matching `<th>`/`<td>`, except `title` (header text, or a `<title>` child element for templated headers), `sorter` (the sort key) and `order` (`asc`/`desc`, the **first** column declaring one wins as the initial sort).
- a column with `sorter` or `order` gets its title wrapped in a `ful-sorter`.
- the column's children are the **cell template**.

The cell template is a full ftl template: the row object is the context (`{{ id }}` reads `row.id`), `rows` the page's data, and `inHeaders`/`inRows` discriminate header from cell when a column needs both.

## Loaders

A loader answers `load(pageRequest, sortRequest, filterRequest)`:

```js
// pageRequest:  { page: 0, size: 10 }                     (0-based)
// sortRequest:  { sorter: 'id', order: 'asc' } | null
// filterRequest:{ byName: ['CONTAINS','IGNORE_CASE','ada'] }  ({} when no filters)
// resolves to:  { data: rows[], size: 123 }                (size = total elements)
```

The built-in remote loader issues exactly:

```
GET /api/users?page=0&size=10&sort=id,asc&filters={"byName":["CONTAINS","IGNORE_CASE","ada"]}
```

`sort` and `filters` are omitted entirely when unset; `filters` is a json object keyed by each control's `name`, with falsy values dropped. A custom loader takes over the attribute:

```js
ftl.registry.defineComponent('loaders:users', {
    create: () => ({
        async load(page, sort, filters) { return { data, size }; },
    }),
});
```

In-memory: no `src`, then `await table.withLoader(async l => l.update(rows))`. Slicing is the loader's; sorting and filtering are yours, or the server's over `src`.

## Methods

| Method | Description |
|---|---|
| `load(pageRequest, sortRequest, filterRequest)` | a full explicit load |
| `reload()` | repeat the last request |
| `resetWithFilter(filterRequest)` | page 0, keep size and sort |
| `withLoader(async loader => ...)` | live access to the loader instance |

Loading states are built in: a localized "start searching" row until the first load, a spinner, an error row (the problems' reasons, one per line, when the loader throws a `Failure`) and a "no data" row. A load failure renders and **rethrows**, so client-errors hears about it.

## Pagination and sorting

`ful-pagination` and `ful-sorter` are ordinary elements the table composes, usable alone by listening to their events:

- `ful-pagination`: `total`, `current`, `pages` (max rendered page buttons, default 5). Emits **`page:requested`** (cancelable), with `{ value: <0-based page> }`, from page buttons, prev/next and the reload button.
- `ful-sorter`: `sorter` (key), `order` (`asc`/`desc`/unset, reflected, mirrored to the header cell's `aria-sort`). Click/Enter/Space cycles `asc → desc → unset` and emits **`sort:requested`** (cancelable), with `{ value: { sorter, order } }`.

Inside a table: paging keeps sort and filters; sorting keeps page and filters (and clears the other sorters); a filter submit resets to page 0 keeping the sort. These are the usual grid semantics.

## Filters

![a filled text filter with its operator and sensitivity buttons](images/filter.png)

`ful-filter-*` are form fields like any other: give them a `name`, put them in the table's `filters` slot (any other named control works there too, plain inputs and multiple selects included), and their value joins the request. Their `change` fires as usual; the **filter request** is the slot form's `values` at submit (or at first load, since pre-filled controls participate immediately).

| Element | Widget | Operators | Default | Value tuple |
|---|---|---|---|---|
| `ful-filter-text` | text | `EQ NEQ LT GT LTE GTE BETWEEN CONTAINS STARTS_WITH ENDS_WITH` | `CONTAINS` | `[op, sensitivity, operand(s)]` |
| `ful-filter-number` | number | `EQ NEQ LT GT LTE GTE BETWEEN` | `EQ` | `[op, operand(s)]` |
| `ful-filter-local-date` | date | compare set | `EQ` | `[op, 'YYYY-MM-DD'(s)]` |
| `ful-filter-instant` | datetime-local | compare set | `LTE` | `[op, ISO-UTC(s)]` |
| `ful-filter-boolean` | button menu | `EQ NEQ` | `EQ` | `[op, 'true'|'false']` |

The operator is a menu on the field (glyph + localized name, keyboard-navigable popover); `BETWEEN` reveals a second operand; an unfilled filter yields `undefined` and contributes nothing, as does a half-filled range or a boolean set to "Any". Sensitivity (`IGNORE_CASE`/`CASE_SENSITIVE`) is a second menu on the text filter.

![an operator menu open on a text filter](images/filter-menu.png)

```html
<ful-filter-text name="byName" value='["STARTS_WITH","IGNORE_CASE","ada"]'>Name</ful-filter-text>
```

### Whitelisting and pinning

`operators="CONTAINS,EQ"` narrows the menu to a comma-separated subset of the filter's vocabulary (unknown names drop; an empty result keeps the full set). A single entry **pins** it: the button keeps its glyph, documents the choice, and every emitted tuple carries the pinned operator regardless of assignments. This mirrors the optionfactory data-jpa filter annotations (`TextCompare`, `NumberCompare`, `BooleanCompare`, `operators()`, `caseSensitivity()`), which these tuples match one-to-one. `sensitivities="CASE_SENSITIVE"` does the same on the text filter. Both are live: re-assigning rebuilds the menu.

A `multiple` `ful-select` in a filter slot emits the bare value array the `InEnum`/`InList` annotations expect, with no operator wrapping.

## Theming

The pagination icons and the initial search icon are `ful-icon` masks named by static config on the classes (`Table.config`, `Pagination.config`); the sorter arrows are `::before` masks on `ful-sorter` itself. Colors, borders and density follow the shared `--ful-*` custom properties.
