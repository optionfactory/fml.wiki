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

`loader`, `autoload`, `paging`, `page-size`, `src`, `method` and the `filters`, `caption`, `empty` and `footer` slots are listed under [`ful-table`](24-Element-reference#ful-table) in the element reference. The table reads a few more with `getAttribute` at the upgrade, which the reference does not list:

| Attribute | Default | Description |
|---|---|---|
| `response-mapper` |  | registry component key, `(response) => ({ data, size })`, applied to the remote loader's parsed json body |
| `table-*` |  | forwarded, stripped, onto the inner `<table>` (`table-class` merges) |

The `schema` slot is required: a `<template slot="schema">` holding one `<schema>`, described below. The content of the `filters` slot is wrapped in a generated `ful-form`.

`page-size`, `src` and `method` stay live after the upgrade. Writing `page-size`, as an attribute or as the `pageSize` property, reloads from the first page, since the page index means nothing under a new size. That is what a rows-per-page control is:

```js
picker.addEventListener('change', (e) => { table.pageSize = e.detail.value; });
```

The size may be a number or a string holding one, as a select's value is; a value that is not a number above zero is ignored, written or declared, so `page-size="0"` leaves the default of ten. A table that has not been asked to load yet, one with no `autoload` and no `reload()` behind it, only records the size instead of starting a load. Removing the attribute restores the default of ten. Everything else about the request, the sort and the filters included, survives the change.

Writing `src` or `method`, as attributes or as properties, builds the loader again through the same `loader` component and reloads from the first page, keeping the size, the sort and the filters. That is how one table follows a selection:

```js
customers.addEventListener('change', (e) => { shipments.src = `/api/customers/${e.detail.value}/shipments`; });
```

As with the size, a table that has not been asked to load yet only builds the new loader.

`reconfigure({ src, method })` writes both at once and loads once, answering the load's promise. A name left out keeps its value and `null` removes the attribute. Unlike a write, it loads a table that has not loaded yet.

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
- `<column>` attributes land on the matching `<th>`/`<td>`, except `title` (header text, or a `<title>` child element for templated headers), `sorter` (the sort key) and `order` (`asc`/`desc`: the **first** column declaring both `order` and `sorter` gives the initial sort; `order` without `sorter` draws the arrow and sorts nothing).
- a column with `sorter` or `order` gets its title wrapped in a `ful-sorter`.
- the column's children are the **cell template**.

The cell template is a full ftl template: the row object is the context (`{{ id }}` reads `row.id`), `rows` the page's data, and `inHeaders`/`inRows` discriminate header from cell when a column needs both.

## Loaders

The rows come from the component `loader` names, `loaders:table` by default. Its one method, `load(pageRequest, sortRequest, filterRequest)`, and the `{ data, size }` it answers are under [the table loader](23-Extending-loaders#the-table-loader), with a worked example.

The built-in remote loader issues exactly:

```
GET /api/users?page=0&size=10&sort=id,asc&filters={"byName":["CONTAINS","IGNORE_CASE","ada"]}
```

`sort` and `filters` are omitted entirely when unset; `filters` is a json object keyed by each control's `name`, with falsy values dropped. A `response-mapper` turns whatever the endpoint answers into `{ data, size }`; without one the body must already have that shape. An answer whose `size` is not a number, which is what a body of another shape read without a mapper gives, is a failed load: the error row says what the table needs, `load:failure` fires and nothing is asked again.

In-memory: no `src`, then `await table.withLoader(async l => l.update(rows))` and `await table.reload()`: `update` only replaces the loader's rows, and the table shows them at its next load. The loader slices and sorts, by the column's `sorter` key with missing values last in either direction; filtering is yours, or the server's over `src`. Its answers fit every `results`: they carry `size`, `last` and `next`.

## Results: counted pages, slices and windows

`results`, read once at the upgrade, says what the loader answers. It is independent of `paging`, so each of the three works with the pager, `paging="infinite"` and `paging="virtual"`.

| `results` | the answer | what the table knows |
|---|---|---|
| `page`, the default and what anything else reads as | `{ data, size }`, `size` being the total number of rows | how many rows and pages there are, and any page can be asked for |
| `slice` | `{ data, last }`, `last` saying whether no page follows | the pages reached and whether one follows; any page reached can be asked for again |
| `window` | `{ data, last, next }`, `next` being the cursor of the following page while `last` is false | as a slice; each page after the first is asked for with the cursor the page before it gave |

A slice spares the endpoint the count, which is often the most expensive query of a long table. A window also keeps the pages in place while rows are inserted or deleted: a page starts after the row the one before it ended at, so no row shows twice and none is skipped, which pages asked by index cannot promise. Spring Data serves the three as a `Page`, a `Slice` and a `Window`.

```html
<ful-table results="window" paging="infinite" src="/api/vessels" autoload page-size="25">…</ful-table>
```

The remote loader sends `cursor` beside `page` and `size` for a window's pages after the first: `GET /api/vessels?page=1&size=25&cursor=eyJr…&sort=name,asc`. An endpoint answering by cursor ignores `page`.

Without a count:

- the pager offers the pages reached and the next one, and its line says which page shows without a total (`pagination.showing-uncounted`), until an answer says it is the last;
- the status bar of `paging="infinite"` says how many rows show (`table.loaded-uncounted`), and of how many once the last page has come;
- `paging="virtual"` stands its space in for the rows reached and one more page, so the scrollbar grows as the rows scroll and is dragged as far as they have reached; the table carries `aria-rowcount="-1"`, the ARIA value for a count not known, and the status bar says which rows are in view without a total (`table.range-uncounted`);
- an answer without rows for a page after the first is past the end, as when rows were deleted since: the page before it is shown instead.

A window reaches a page through the cursor the table keeps for it, so a page can only be asked for once the one before it has been: `load()` with a page that has no cursor yet loads the first page. A sort, a filter submit or a size change starts over from the first page, as the cursors name rows of the previous order.

With the optionfactory `data-jpa-web` library (30.6 or later for windows), the server side of each kind is one repository method and the json it is written as:

| `results` | repository | written by |
|---|---|---|
| `page` | `findAll(filters, pageable)` | `PageMixin`, `{ size, data }` |
| `slice` | `findSlice(filters, pageable)` | `SliceMixin`, `{ data, last }` |
| `window` | `findWindow(filters, sort, limit, position)` | `WindowSerializer`, `{ data, last, next }`, with `ScrollPositionArgumentResolver` reading `cursor` back |

```java
@GetMapping("/api/vessels")
public Window<Vessel> vessels(FilterRequest filters, Pageable pageable, ScrollPosition position) {
    return vessels.findWindow(filters, pageable.getSort(), Limit.of(pageable.getPageSize()), position);
}
```

The `Pageable` reads `size` and `sort` as the table sends them, and the `page` it also reads is ignored. A request without `cursor` resolves to the first window. A cursor the server rejects, such as one sent with another sort, answers `400`, which the table shows as a failed load.

An answer that does not carry what `results` needs fails the load, with an error saying what the table needs: a `size` that is not a number for `page`, a `last` that is not a boolean for `slice` and `window`, a missing `next` while `last` is false for `window`. A `response-mapper` turns another shape into these.

## Methods

| Method | Description |
|---|---|
| `load(pageRequest, sortRequest, filterRequest)` | a full explicit load |
| `reload()` | repeat the last request; before any load has loaded, submit the filter form instead (see [Filters](#filters)) |
| `reconfigure({ src, method })` | write both, rebuild the loader and load once, from page 0 when either changed |
| `resetWithFilter(filterRequest)` | page 0, keep size and sort |
| `withLoader(async loader => ...)` | live access to the loader instance |

Loading states are built in: a localized "start searching" row until the first load, a spinner, an error row (the problems' reasons, one per line, when the loader throws a `Failure`) and a "no data" row. A load failure renders and **rethrows**, so client-errors hears about it.

## Events

| Event | Fired | Detail |
|---|---|---|
| `load:success` | a load settled: the rows are in place, the elements in them have rendered and `aria-busy` is gone | `{ pageRequest, sortRequest, filterRequest, response }` |
| `load:failure` | a load rejected, after the error row is shown and before the rethrow | `{ pageRequest, sortRequest, filterRequest, exception }` |

Both bubble and neither is cancelable. A load a newer one superseded fires
nothing: it owns neither the table nor the outcome, which is the same rule that
leaves its `aria-busy` alone.

Listen to these rather than watching `aria-busy`. The attribute says a load is
running and nothing more, so an empty result, a failure and a superseded request
all look the same once it goes: a page hiding an empty table by counting rows
after the attribute clears will hide the error row too, the table having emptied
the body to show it. The event says which of the three happened, and the detail
carries the response, so the row count comes without reading the dom.

```js
table.addEventListener('load:success', (e) => {
    card.toggleAttribute('hidden', e.detail.response.data.length === 0);
});
```

## The empty state

A load that comes back with no rows raises a panel in place of them, the same height as the loading and error panels so the table does not collapse and grow back between states. It carries a `ful-icon` and one localized line, `table.no-data`.

That line is the same sentence on every table in the application. Where a table wants its own, the `empty` slot replaces it:

```html
<ful-table src="/api/customers/42/shipments" autoload>
    <template slot="schema"><schema>...</schema></template>
    <ful-icon slot="empty" name="inbox" aria-hidden="true"></ful-icon>
    <p slot="empty">No shipments for this customer yet.</p>
    <p slot="empty">They will appear here once the first booking is confirmed.</p>
</ful-table>
```

Several elements may carry `slot="empty"` and they land together, as above: a wrapper around them is not needed and costs the icon its size, `ful-empty` sizing the one that is its own child. The content is rendered **per load**, in the rows' own scope, so its expressions read `schema`, `pageRequest`, `filterRequest` and `pageResponse`: an empty state can tell nothing-there from a filter that matched nothing, which a static panel cannot. It may hold anything, a button that clears the filters included. `ful-empty` centres and mutes it, so the markup above needs no css of its own.

```html
<p slot="empty">{{ filterRequest.byName ? `Nothing matches "{filterRequest.byName[2]}"` : 'No pages yet' }}</p>
```

The panel is one of four states and only ever one shows: the initial panel before the first load, the spinner, this one, and the error. A load that fails empties the rows but shows the failure, not an absence of results.

## Pagination and sorting

`ful-pagination` and `ful-sorter` are ordinary elements the table composes, usable alone by listening to their events:

- `ful-pagination`: `total`, `current`, `pages` (max rendered page buttons, default 5). Emits **`page:requested`**, with `{ value: <0-based page> }`, from page buttons, prev/next and the reload button.
  The page being shown carries `aria-current="page"` and is filled with `--ful-active-bg`. It stays enabled: clicking it asks for nothing rather than being a dead control.
- `ful-sorter`: `sorter` (key), `order` (`asc`/`desc`/unset, reflected, mirrored to the header cell's `aria-sort`). Click/Enter/Space cycles `asc → desc → unset` and emits **`sort:requested`**, with `{ value: { sorter, order } }`. Ascending is drawn as an up arrow and descending as a down arrow; an unsorted column shows the up arrow dimmed, ascending being what its first click asks for.

Inside a table: paging keeps sort and filters; sorting keeps page and filters (and clears the other sorters); a filter submit resets to page 0 keeping the sort. These are the usual grid semantics. The filters a page, a sort or a size change carries are those of the last load asked for, even one still running or one that failed, so they are the ones the filter form shows. A `ful-table` nested in a cell or the footer of another one pages and sorts alone: its pager and its sorters do not drive the outer table.

Used alone, neither moves itself: a click only asks. The `page:requested` listener shows the page and then calls `pagination.update({ current, total })`, the zero-based page shown and the number of pages, in one repaint (the `current` and `total` properties set one each); the `sort:requested` listener sorts and then sets the sorter's `order` to `detail.value.order`. `update({ more: true })` says that pages may follow the ones counted: the line then says which page shows without a total, as the table's own pager does for a slice or a window.

## Infinite paging

A table that fills a panel can drop the pager and load as the rows scroll: `paging="infinite"`, read once at the upgrade.

```html
<section style="display: flex; flex-direction: column; height: 70vh">
    <ful-table class="ful-fill" paging="infinite" src="/api/vessels" autoload page-size="25">…</ful-table>
</section>
```

The first load shows one page, as a paged table does. From then on, whenever a row of the last half page comes into view, the table asks the loader for the following page with the same size, sort and filters and appends its rows. A screen taller than one page fills itself, an append following another until the rows overflow. Appending stops once the answers say no page follows, the rows shown reaching the `size` of a counted page or a slice or a window answering `last`, or an answer carries no rows. The loader is the same one a paged table uses: `load(pageRequest, sortRequest, filterRequest)` answering as `results` asks (see [Results](#results-counted-pages-slices-and-windows)), so an endpoint does not change.

`ful-fill` is what makes this useful: the rows then scroll inside the table and the next page arrives as they reach the bottom of the panel. Without it the page scrolls the rows, and the next page arrives as they reach the bottom of the viewport.

In place of the pager, a status bar under the rows says how many rows of how many are shown (`table.loaded`), or only how many while the rows are not counted (`table.loaded-uncounted`), and carries a reload button.

Everything that loads starts over from the first page, with the rows scrolled back to the top: `reload()` and the reload button, a sort, a filter submit, a size change, a `src` or `method` write. `reload()` repeats the first page, not the pages appended to it, so a row edited at the bottom of a long scroll is shown again from the top.

An append is not a load the table waits on:

- it runs without `aria-busy`, so the rows already shown are not dimmed; a spinner in the status bar stands in;
- it dispatches `load:success` and `load:failure` like a load, `detail.pageRequest` naming the appended page, so a listener reacting to new rows hears about the appended ones too;
- a failed append keeps the rows and shows the error in the status bar with a retry button (`table.retry`), which asks for the same page again; nothing awaits it, so nothing rejects;
- a load started while an append runs supersedes it: the append's answer adds nothing.

The rows are all kept in the page: nothing is removed as they scroll out of view.

The pages are asked by index, so rows inserted or deleted on the server between two appends shift the next page: a row may show twice, or be skipped. A reload shows the current state again. Under `results="window"` each page starts after the row the one before it ended at, so neither happens.

## Virtual paging

`paging="virtual"` loads as the rows scroll, like `infinite`, but keeps only three pages in the page: the one in view and one on either side of it. The rows of the other pages are dropped, and an empty space of the height they would take stands in for them, so the scrollbar is sized on the whole result and can be dragged anywhere in it. Without a count, under `results="slice"` or `results="window"`, the space stands in for the rows reached and one more page: the scrollbar grows as the rows scroll, until the last page comes.

```html
<section style="display: flex; flex-direction: column; height: 70vh">
    <ful-table class="ful-fill" paging="virtual" src="/api/vessels" autoload page-size="25">…</ful-table>
</section>
```

The rows must scroll inside the table, which is what `ful-fill` gives. A table whose rows the page scrolls cannot size its spaces against the viewport: it appends as `paging="infinite"` does and says so in the console.

A table that loads while it is not laid out, in a tab that is not shown yet for instance, shows its first page and measures nothing: it measures its rows, and asks for the pages its panel has room for, when it is laid out. The same happens when its panel grows taller.

How the window moves:

- the page next to the window is asked for as soon as the scroll reaches it, so a scroll at reading speed never shows the empty space;
- a scroll landing farther, a drag of the scrollbar for instance, waits for the scroll to rest and then asks for the page it landed on and its neighbours, skipping the pages in between;
- the page holding the focus stays in the page while it is within two pages of the window, so a control being typed into is not dropped under the user;
- a page asked for without `aria-busy`, with the spinner in the status bar, dispatches `load:success` or `load:failure` per page, as an append does. A failed page keeps the rows and offers a retry, and the scroll asks for nothing more until it is used.

The space standing in for a page is sized on the height of the first rows a load shows. Rows of another height, a page of longer texts wrapping onto two lines for instance, make the estimate wrong: the table then keeps the row in view where it is as pages are added or dropped above it, correcting the scroll by whatever the browser's own scroll anchoring did not keep. Where the browser anchors table rows, Chromium for one, nothing is left to correct; Firefox does not anchor them, Safari before scroll anchoring shipped has none, and a container declaring `overflow-anchor: none` opts out.

The column widths are measured on the first rows a load shows and then locked, in proportion to the table, until the next load: pages coming and going do not widen or narrow the columns under the user. A longer text in a later page wraps inside its column, breaking a word if it must. The one exception is a page holding something that cannot wrap and is wider than its column, a badge in a column the first rows left narrow for instance: the widths are then measured and locked again on the rows in the page, so that nothing sticks out of the table and the rows never scroll sideways for it.

`reload()` and the reload button ask again for the pages in the page and show them where they are, without moving the scroll or the columns: a row edited in the middle of a long scroll is shown again in place. When the result has shrunk below the window, the table starts over from the first page. A sort, a filter submit, a size change, a `src` or a `method` write start over from the first page, measuring rows and columns again.

The status bar says which rows are in view and of how many (`table.range`). The table carries `aria-rowcount`, counting every row with the header, and each row its `aria-rowindex`, so a screen reader announces where a row sits in the whole result rather than in the page.

## Filters

![a filled text filter with its operator and sensitivity buttons](images/filter.png)

`ful-filter-*` are form fields like any other: give them a `name`, put them in the table's `filters` slot (any other named control works there too, plain inputs and multiple selects included), and their value joins the request. Their `change` fires as usual; the **filter request** is what the slot form submits. The first load goes through that submit too: `autoload`, or a `reload()` before any load has loaded (and so a `src` or `method` write that reloads), submits the filter form, so pre-filled controls participate at once and a `submit` listener rewriting `detail.request` shapes the first load as it does the later ones. The filter form fires `submit` and `submit:success` for it, and a filter submit that is cancelled or fails loads nothing.

To load again with the filters as they are now, after code has set one or cleared them all, submit the `ful-form` the table wraps its slot in: it loads the first page with the current values, exactly as the search button does.

```js
table.querySelector(':scope > ful-form').submit();
```

Once a load has loaded, `reload()` repeats the last request, filters included, so it does not see a value written since; `resetWithFilter(values)` loads the first page with values you pass rather than the form's. Reaching for the native `<form>` inside `ful-form` and calling `requestSubmit()` on it also works today, but depends on markup the element renders; `submit()` is the documented call.

| Element | Widget | Operators | Default | Value tuple |
|---|---|---|---|---|
| `ful-filter-text` | text | `EQ NEQ LT GT LTE GTE BETWEEN CONTAINS STARTS_WITH ENDS_WITH` | `CONTAINS` | `[op, sensitivity, operand(s)]` |
| `ful-filter-number` | number | `EQ NEQ LT GT LTE GTE BETWEEN` | `EQ` | `[op, operand(s)]` |
| `ful-filter-local-date` | date | compare set | `EQ` | `[op, 'YYYY-MM-DD'(s)]` |
| `ful-filter-instant` | datetime-local | compare set | `LTE` | `[op, ISO-UTC(s)]` |
| `ful-filter-boolean` | button menu | `EQ NEQ` | `EQ` | `[op, 'true'|'false']` |
| `ful-filter-in` | select, `multiple` optional | fixed, optional | | `[key(s)]` or `[op, key(s)]` |

The operator is a menu on the field (glyph + localized name, keyboard-navigable popover); `BETWEEN` reveals a second operand, which takes the same `placeholder`, `autocomplete`, `keep`/`reject` and `input-` attributes as the first (`input-id` excepted); an unfilled filter yields `null` and contributes nothing, as does a half-filled range or a boolean set to "Any". Sensitivity (`IGNORE_CASE`/`CASE_SENSITIVE`) is a second menu on the text filter.

A compare filter (text, number, local date, instant) whose operator is not a choice takes the singular spelling: `operator="GTE"` fixes it for the element's life, no menu and no button render, and every tuple carries it, which is what makes `ful-filter-text operator="CONTAINS" sensitivity="IGNORE_CASE"` a bare search box. The plurals stay the menus' whitelists, a single entry among them still pinning the tuple while showing its glyph, which says what the field does; the singular beside its plural warns, the singular winning, and an unknown name warns and pins the filter's default. `ful-filter-boolean` has no singular: a single entry in its `operators` pins it.

![an operator menu open on a text filter](images/filter-menu.png)

```html
<ful-filter-text name="byName" value='["STARTS_WITH","IGNORE_CASE","ada"]'>Name</ful-filter-text>
```

### Whitelisting and pinning

`operators="CONTAINS,EQ"` narrows the menu to a comma-separated subset of the filter's vocabulary (unknown names drop; an empty result keeps the full set). A single entry **pins** it: the button keeps its glyph, documents the choice, and every emitted tuple carries the pinned operator regardless of assignments. This mirrors the optionfactory data-jpa filter annotations (`TextCompare`, `NumberCompare`, `BooleanCompare`, `operators()`, `caseSensitivity()`), which these tuples match one-to-one. `sensitivities="CASE_SENSITIVE"` does the same on the text filter. Both are live: re-assigning rebuilds the menu, and narrowing it past the operator in force replaces that operator with the first one listed. An assigned tuple naming an operator outside the list, or none, shows the first allowed one. `ful-filter-in` renders no operator menu, so neither attribute means anything on it; its `operator` attribute is a different thing, below.

### Set membership

`ful-filter-in` is the one filter that does not map onto a single annotation. `InEnum` and `InList` take the same bare array of values and no operator at all, differing only in what the server converts them to, enum constants for the first and the attribute's java type for the second, so one element answers for both and the client never has to know which the endpoint declared.

It is a `ful-select` underneath, so its vocabulary comes from wherever a select's does, slotted `<option>` elements or a loader, with the same `src`, `method`, `mode`, `preload`, `revision`, `k-expr`, `l-expr`, `d-expr`, `m-expr`, `response-mapper`, `k-type`, `loader` and `item-list` attributes. See [select](12-Ful-select) for all of them.

```html
<ful-filter-in name="byKind" src="/api/kinds" value="DRAFT,SENT">Kind</ful-filter-in>
```

It picks one key unless `multiple` is declared, exactly as a `ful-select` does. The value is an array either way, a set of one still being a set, so a single filter answers `["DRAFT"]` and never a bare key. The `value` is a comma-separated list of keys in markup and an array of keys as a property, and an empty selection answers `null` rather than `[]`, since the remote loader drops a falsy filter from the request while an empty array would travel and match nothing. A null among the values reads as "or is null" on the server, where the annotation whitelists it; there is no control on the client for putting one there.

#### Picking a value for a field that is not a set

Some fields want a vocabulary picker but a comparison, an id chosen from a list of carriers where the server declares a `NumberCompare`. The `operator` attribute sends a fixed operator in front of the keys:

```html
<ful-filter-in name="byCarrierId" operator="EQ" src="/api/carriers">Vettore</ful-filter-in>
```

The value becomes `["EQ", "7"]` instead of `["7"]`, and assigning either shape back works, so what the getter answers is assignable. No menu appears: the operator is the author naming what the endpoint declared, not a choice offered to whoever is filtering, which is what separates the singular `operator` from the plural `operators` that narrows a menu on the compare filters. `criterion` reports it, so a chip shows it like any other. With `multiple` the operator still leads, `["EQ", "a", "b"]`, which most endpoints will not understand; the library does not stop you, since an endpoint taking `["IN", "a", "b"]` is perfectly reasonable.

### What a filter is filtering on

Every filter answers a `criterion`: `null` while it contributes nothing, which is the same question the table asks when it drops falsy filters (and `null` before the filter has rendered), and otherwise `{ label, operator, operands }`. A filter's `value` does work before the render: it answers the tuple the rendered filter would, from the tuple written or the `value` attribute, and a tuple written then is applied at the render.

| Key | Value |
|---|---|
| `label` | the text of the filter's own `<label>`, `null` when it has none |
| `operator` | the token in force (`'CONTAINS'`, `'EQ'`), `null` where there is none, which is `ful-filter-in` unless it declares one |
| `operands` | the words the reader chose, not the keys the wire carries |

`ful-filter-boolean` gives `'Yes'`, not `'true'`; `ful-filter-in` gives the chosen labels, not the chosen keys; an instant filter gives what is in its control rather than the ISO string it sends. This is for the summary drawn beside the table: a page painting a chip per active filter otherwise has to read the operands back out of the controls, which cannot work for the set filter, whose input is empty by design while the selection shows as badges.

```js
//the box holding the filters, not the ful-form around it: a form renders a real
//<form> between itself and its children
const paint = () => {
    const chips = [...box.querySelectorAll('[name]')].map((f) => f.criterion).filter((c) => c);
    …
};
//when the table applies them, not when they change: a filter submits on Enter,
//and until it is submitted the table is still showing the rows it had
form.addEventListener('submit:success', paint);
```

Paint on `submit:success` rather than on `change` wherever the chips sit beside a
table. A filter is an input, so Enter submits it, and the table reloads on that
event and no other. Chips painted on `change` show a filter the table has not
applied yet.

The autoload submits the filter form too, so the same listener paints the chips of
the first load. The form is generated at the upgrade, which is also when the
autoload starts, so a listener meant to hear that first submit sits on an ancestor
in place beforehand, the document for instance, and checks the target, since every
form in the page bubbles there:

```js
document.addEventListener('submit:success', (e) => {
    if (e.target === table.querySelector(':scope > ful-form')) {
        paint();
    }
});
```


Anything else in the slot, a submit button or a plain input, has no `criterion` and drops out of the same pass. The shape is structured rather than a finished sentence because which operators are worth showing, and how to join operands, are the page's decisions: a `CONTAINS` usually reads better left out. It is a `criterion` and not a description because a field already carries an accessible description, through `describedBy`.

## Theming

The pagination icons, the initial search icon, the empty-state icon and the reload icon of the infinite status bar are `ful-icon` masks named by static config on the classes (`Table.config.searchIcon`, `Table.config.emptyIcon`, `Table.config.reloadIcon`, `Pagination.config`); the sorter arrows are `::before` masks on `ful-sorter` itself: the up arrow by default, which is both the unsorted state (dimmed through `:not([order])`) and `order="asc"`, and the down arrow under `[order="desc"]`. A page drawing its own overrides `mask-image` on those two selectors. The four state panels sit in a `tbody` named by `data-ref`: the initial and the empty panel are `ful-empty`, the loading one a `ful-spinner`, the error one a `div[role=alert]`, and the current page button is `button[aria-current="page"]`. Under `paging="infinite"` the status bar is a `ful-table-status`, holding the count (`[data-ref=count]`), the append spinner, the append failure (`[role=alert]`, with its retry button) and the reload button (`[data-ref=reload]`). Under `paging="virtual"` the spaces standing in for the rows not in the page are the `tbody[data-ref=before]` and `tbody[data-ref=after]` around the rows, and the locked column widths a `colgroup[data-ref=widths]`, under which the table is `table-layout: fixed`. Colors, borders and density follow the shared `--ful-*` custom properties.

A table that should fill a panel instead of growing with its rows carries the `ful-fill` class: it takes the height its container gives it, as a flex item or through a height of its own, scrolls its rows inside that height in both directions, and keeps its filters above and its pagination below in view. The header then sticks to the top of the scrolled rows.

```html
<section style="display: flex; flex-direction: column; height: 60vh">
    <ful-table class="ful-fill" src="/api/tasks" autoload>…</ful-table>
</section>
```

The vertical scrollbar of a filling table starts under the header, since the header does not scroll. The table publishes the height of its header on `ful-table-wrapper` as `--ful-table-header-height`, kept current as the header changes height, and the stylesheet insets the scrollbar track by it. Insetting a track means drawing the bar, which is done with the `--ful-scrollbar-*` tokens. Firefox has no way to inset a track: there the bar runs beside the header, in the same colours. A page setting `scrollbar-color` or `scrollbar-width` on `ful-table-wrapper` gets the browser's own bar back, beside the header, in every browser. A `scrollbar-color` set on a box around the table does not reach it: the colour is inherited, and the table sets its own back to `auto`.

It is a class and not the default because a scrolling wrapper becomes what the sticky header sticks to: on a table left to grow, the header follows the page as it scrolls, and a wrapper of its own would stop that. Like every ful rule it sits in a layer, so a page rule of yours giving `ful-table` a `display` of its own outside a layer overrides it.

The header cells are sticky: in a scrolling container they stay at its top while the rows scroll under them, and on a page that scrolls they stay at the top of the viewport. They are painted with `--ful-bg` so the rows do not show through; a table on a surface of another colour sets the background of `ful-table-wrapper thead th` to match. A page with a fixed header of its own offsets them with `inset-block-start` on the same selector.
