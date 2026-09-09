# ful-form

`ful-form` is a central execution barrier for its fields: it wraps them in a native form, hijacks submission, routes it through an async pipeline, and maps typed failures back onto the fields.

## Structure

On upgrade the component:

- creates an inner `<form novalidate>` and moves all its children into it (`form-*` attributes on the host are forwarded, stripped: `form-autocomplete`, `form-class`, …)
- binds the form's submit: `preventDefault()` + `stopPropagation()`, routing to its own pipeline

## Attributes

| Attribute | Default | Description |
|---|---|---|
| `action` | — | endpoint url. Present: a `RemoteJsonFormLoader` submits json over http. Absent: a `LocalFormLoader` — the response is whatever the pipeline listener resolves to |
| `method` | `POST` | http method of the remote loader |
| `loader` | `loaders:form` | registry component key of the form loader |
| `request-mapper` | — | registry component key, `(values, form) => request`, applied before submission |
| `response-mapper` | — | registry component key, `(response, form) => mapped`, applied to successful responses |
| `clear-invalid-on-change` | — | on any bubbled `change`, clear the target field's custom validity |
| `scroll-on-error` | — | when errors land, move focus (and the viewport) to the topmost invalid field |

## values

The `values` property is the two-way bridge between flat named controls and nested javascript objects:

- **getter**: `Bindings.extractFrom(form)` — every named, non-disabled control in `form.elements`, assembled through dotted paths. Numeric segments build arrays: `company.departments.0.name` becomes `company.departments[0].name`. Empty strings scrub to `null`, checkboxes yield booleans, an unchecked radio group contributes `null` (the key stays), and `data-ful-bind-type="boolean"` casts `'true'`/`'false'` on any control.
- **setter**: `Bindings.mutateIn(form, values)` — the reverse. The deep object is flattened back to dotted keys, recursion stopping at paths that are themselves field names (so a component owning a whole object keeps it), and each value lands on its control: radios check by value, checkboxes by boolean, the rest by assignment.

```js
form.values;            // { user: { email: 'a@b.c' }, privacy: true }
form.values = payload;  // fill the form from a server payload
```

## The submission pipeline

```mermaid
flowchart TD
    S0["submit button, or Enter in a field"] --> S1["spinner on:<br/>spinners show, submit/reset disable"]
    S1 --> S2["loader = component(loader attribute)"]
    S2 --> S3["values = extract(form, submitter)"]
    S3 --> S4["request = loader.prepare(values)"]
    S4 --> E1{"submit event"}
    E1 -- "preventDefault()" --> R["spinner rolls back, stop"]
    E1 -- continue --> S5["errors = []"]
    S5 --> E2["submit:requested<br/>(async, at most one listener,<br/>its value becomes a local response)"]
    E2 --> S6["response = loader.submit(request)"]
    S6 --> S7["response = loader.transform(response)"]
    S7 --> E3["submit:success"]
    S6 -- "any throw" --> E4["submit:failure"]
    E4 --> ERR["Failure? errors = exception.problems"]
    E3 --> S8["spinner off"]
    E4 --> S8
    ERR --> S8
```

A submit (button, or Enter in a field — the fields submit their form) runs one exchange at a time: a submit while one is in flight is dropped before anything fires or travels, so a racing gesture or a programmatic call cannot double the write. Each submit runs:

1. **spinner on** — every `ful-spinner` descendant un-hides; submit/reset buttons disable (spins nest: a caller's own `spinner(true)` may wrap a submit, and the outermost restores)
2. **loader** — `registry.component(loader).create(form)`: `RemoteJsonFormLoader` with `action`, else `LocalFormLoader`
3. **extract** — `values = Bindings.extractFrom(form, submitter)`
4. **prepare** — `request = await loader.prepare(values, form)`: the `request-mapper` runs here
5. **`submit`** (cancelable) — detail `{ submitter, values, request }`. `preventDefault()` aborts the pipeline and rolls the spinner back: this is the client-side gate
6. **clear** — `errors = []`
7. **`submit:requested`** (async) — fired through `AsyncEvents.fireAsync(el, evt, { mode: 'pipeline' })`: at most one async listener, awaited here. Its resolved value **is the response** of a local form; it may also replace `e.detail.request`
8. **transmit** — remote: `http-client` posts `request` as json; local: the listener's value
9. **transform** — `response = await loader.transform(response, form)`: the `response-mapper` runs here
10. **`submit:success`** — detail `{ submitter, values, request, response }`
11. on any failure: **`submit:failure`** — detail `{ submitter, values, request, exception }`; a `Failure` (httpc) additionally routes `exception.problems` into `errors`. `submit()` itself resolves — the outcome is the events'
12. **spinner off** — always

| Event | Detail | Cancelable |
|---|---|---|
| `submit` | `{ submitter, values, request }` | yes — cancels submission |
| `submit:requested` | `{ submitter, values, request }` | no (async, pipeline) |
| `submit:success` | `{ submitter, values, request, response }` | no |
| `submit:failure` | `{ submitter, values, request, exception }` | no |

All bubble. The canonical remote pattern is `submit:success` → redirect/reload; the canonical local pattern is a `submit:requested` async listener that does the work and returns the outcome.

### States during submission

The two protocols meet here:

- **disabled** — while the pipeline runs, every submit/reset button inside the form is disabled (nested submissions nest: only the outermost restores). A field carrying its own `disabled` claim, or living in a disabled `<fieldset>`, is simply **absent from `values`** — extraction walks `form.elements` and skips anything matching `:disabled`, with one exemption: the submitter itself, already disabled by the spinner, still contributes (its `name`/`value` ride along, as native submission would carry them).
- **readonly** — readonly fields submit normally: their value extracts like anyone else's; only interaction is frozen. A half-edited readonly field cannot go stale on you.

## Error mapping

![a form with field errors under their controls and a global error banner](images/errors.png)

Assigning `problems` (any array of `{ type, context, reason }`) to `form.errors` routes them:

- **field errors** — problems whose `type` is `FIELD_ERROR` or `INVALID_FORMAT`. The `context` (`users[0].name` brackets normalized to `users.0.name`) is walked from the full path down, dropping trailing segments, and `setCustomValidity(reason, remainder)` is applied to the **most specific** prefix that names an element: deep paths still catch onto container components that own whole objects, without doubling onto the container what an exact field already shows, and the remainder (`''` on an exact match, the inner path on a composite catch) lets such a component route the problem to the inner control it names. A field error whose context names no element joins the banner instead of vanishing.
- **global errors** — everything else: reasons joined by newline into every `ful-errors` banner, unhidden.

A fresh assignment first clears all custom validity and hides the banners. With `scroll-on-error`, all `:invalid` fields are sorted by viewport position and the topmost is focused.

```js
form.errors = [
    { type: 'FIELD_ERROR', context: 'user.email', reason: 'already taken' },
    { type: 'GENERIC', context: null, reason: 'try later' },
];
```

The natural source is a `submit:failure` with an httpc `Failure`: `e.detail.exception.problems` has exactly this shape — a `RemoteJsonFormLoader` form wired to an endpoint speaking `application/failures+json` needs no mapping code at all.

## Methods and properties

| Member | Description |
|---|---|
| `values` | get/set, see above |
| `errors` | setter, routes problems (no getter) |
| `submit(submitter?)` | run the pipeline programmatically |
| `reset()` | the inner form's native reset (fields restore their markup `value`) |
| `spinner(bool)` | toggle spinners and submit buttons |

## Custom loaders

```js
ftl.registry.defineComponent('loaders:form-mine', {
    create: (form) => ({
        prepare: async (values, form) => ({ ...values, ts: Date.now() }),
        submit: async (request, form) => myApi(request),
        transform: async (response, form) => response.data,
    }),
});
```
```html
<ful-form loader="loaders:form-mine">...</ful-form>
```
