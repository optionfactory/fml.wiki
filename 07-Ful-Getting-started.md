# ful: getting started

ful is the component library: form fields, selects, files, temporals, filters and tables, on top of ftl and httpc. It ships its own css, themed through `--ful-*` custom properties — no bootstrap, no icon fonts.

## Installing

The single-bundle flavor:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ful.css"
    integrity="{INTEGRITY}" crossorigin="anonymous">
<script src="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/fml.iife.min.js"
    integrity="{INTEGRITY}" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```

Or the individual scripts (`ftl` first, `httpc` second, `ful` last — ful resolves them from the globals):

```html
<script src=".../dist/ftl.iife.min.js" ...></script>
<script src=".../dist/httpc.iife.min.js" ...></script>
<script src=".../dist/ful.iife.min.js" ...></script>
```

ES modules: `import * as ful from '@optionfactory/fml/ful'` (plus the css, `@optionfactory/fml/ful.css`).

Optionally, error reporting:

```html
<script src="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/client-errors.iife.min.js"
    data-report-client-errors-uri="/api/client-errors"
    integrity="{INTEGRITY}" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```

## The plugin

ful installs itself through a plugin: it registers every element, the built-in loaders, the `http-client` component (csrf token, 401s redirected to `/`), the `l10n` module and the language overlay:

```html
<script>
    ftl.registry
        .plugin(new ful.Plugin({
            language: 'it',                    // optional: BCP-47 tag or primary subtag, default is the browser's language
            translations: { /* optional: reword built-ins or add keys */ },
        }))
        .configure();
</script>
```

`defineElement`/`defineModule` calls can chain after `plugin(...)` and before `configure()` — everything upgrades together when `configure()` runs.

## A first form

```html
<ful-form action="/api/newsletter" method="POST">
    <ful-input name="email" required type="email" input-placeholder="you@example.com">
        Email
    </ful-input>
    <ful-checkbox name="privacy" required>
        I accept the privacy policy
    </ful-checkbox>
    <button type="submit">Subscribe</button>
</ful-form>
```

- fields are form-associated custom elements: they participate in the inner form, expose `value`, `required`, `readonly`, `disabled`, `setCustomValidity`
- submission is hijacked and routed through an async pipeline with typed failures — see [forms](09-Ful-Forms)
- `input-*` attributes are forwarded to the inner native control, on every input-based field (`ful-filter-boolean`'s control is a button, and forwards nothing)

## What you get

| Area | Elements |
|---|---|
| fields | `ful-input` (text, textarea, any input type), `ful-checkbox`, `ful-radio-group`, `ful-select`, `ful-input-file`, `ful-input-local-date`, `ful-input-local-time`, `ful-input-instant` |
| tables | `ful-table`, `ful-pagination`, `ful-sorter`, `ful-filter-*` |
| displays | `ful-local-date`, `ful-instant` |
| support | `ful-spinner`, `ful-dropdown` |

Their contracts live in the dedicated pages: [inputs](10-Ful-Inputs), [select](11-Ful-Select), [files](12-Ful-Files), [temporals](13-Ful-Temporal-inputs), [tables](14-Ful-Tables). The protocols they all share — disabled claims, readonly, validation, the `change` event, the structural tags and theming — are in [core concepts](08-Ful-Core-concepts).

## A full example

![a form assembled from ful fields](images/form.png)

`examples/ful/kitchen-sink.html` in the repo shows every component in its normal, disabled, readonly, invalid and loading states, bootstrap-free. The other examples (`select.html`, `table.html`, `files.html`, `temporals.html`, `l10n.html`) each focus on one area.
