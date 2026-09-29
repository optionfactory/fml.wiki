# ful: getting started

ful is the component library: form fields, selects, files, temporals, filters and tables, on top of ftl and httpc. It ships its own css, themed through `--ful-*` custom properties, and needs no other stylesheet and no icon fonts.

## Installing

The single-bundle flavor:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ful.css"
    integrity="{INTEGRITY}" crossorigin="anonymous">
<script src="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/fml.iife.min.js"
    integrity="{INTEGRITY}" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```

Or the individual scripts (`ftl` first, `httpc` second, `ful` last, since ful resolves them from the globals):

```html
<script src=".../dist/ftl.iife.min.js" ...></script>
<script src=".../dist/httpc.iife.min.js" ...></script>
<script src=".../dist/ful.iife.min.js" ...></script>
```

ES modules, through a bundler: `import * as ful from '@optionfactory/fml/ful'`, plus the css at `@optionfactory/fml/ful.css`.

ES modules with no build step: name the `.min.mjs` builds in an import map and import by name. [Getting started](01-Getting-started#es-modules-with-no-build-step) has the full shape, with subresource integrity, and [which flavour to pick](01-Getting-started#which-flavour-to-pick) measures what each costs.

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
            language: 'it',                    // optional: BCP-47 tag or primary subtag, case carrying nothing, default is the browser's language
            translations: { /* optional: reword built-ins or add keys */ },
        }))
        .configure();
</script>
```

`defineElement`/`defineModule` calls can chain after `plugin(...)` and before `configure()`, and everything upgrades together when `configure()` runs.

## A first form

```html
<ful-form action="/api/newsletter" method="POST">
    <ful-input name="email" required type="email" placeholder="you@example.com">
        Email
    </ful-input>
    <ful-checkbox name="privacy" required>
        I accept the privacy policy
    </ful-checkbox>
    <button type="submit">Subscribe</button>
</ful-form>
```

- fields are form-associated custom elements: they participate in the inner form, expose `value`, `required`, `readonly`, `disabled`, `setCustomValidity`.
- `ful-form` takes over the submission and runs it through an async pipeline with typed failures. See [forms](10-Ful-forms).
- `input-*` attributes are forwarded to the inner native control, on every input-based field (`ful-filter-boolean`'s control is a button, and forwards nothing).

## What you get

Twenty-nine elements, in five families:

| Area | Elements | Page |
|---|---|---|
| forms | `ful-form` | [forms](10-Ful-forms) |
| fields | `ful-input` (text, textarea, any input type), `ful-checkbox`, `ful-radio-group`, `ful-select`, `ful-input-file`, `ful-input-local-date`, `ful-input-local-time`, `ful-input-instant` | [inputs](11-Ful-inputs), [select](12-Ful-select), [files](13-Ful-files), [temporals](14-Ful-temporal-inputs) |
| tables | `ful-table`, `ful-pagination`, `ful-sorter`, `ful-filter-text`, `ful-filter-number`, `ful-filter-boolean`, `ful-filter-local-date`, `ful-filter-instant`, `ful-filter-in` | [tables](15-Ful-tables) |
| disclosures and navigation | `ful-tooltip`, `ful-dialog`, `ful-drawer`, `ful-menu`, `ful-toasts`, `ful-tabs`, `ful-accordion`, `ful-wizard` | [disclosures](16-Ful-disclosures) |
| displays and support | `ful-local-date`, `ful-instant`, `ful-dropdown` | [temporals](14-Ful-temporal-inputs), [select](12-Ful-select) |

Every attribute, slot and event of every one of them is in the generated [Element reference](24-Element-reference). The protocols they all share, being the disabled and readonly claims, validation, the `change` event, the structural tags and theming, are in [fields and shared protocols](09-Ful-fields). The reasoning behind them is in [Concepts](02-Concepts).

## A full example

![a form assembled from ful fields](images/form.png)

`examples/ful/kitchen-sink.html` in the repo shows every component in its normal, disabled, readonly, invalid and loading states. The other examples in `examples/ful/` (`select.html`, `table.html`, `files.html`, `temporals.html`, `disclosures.html`, `navigation.html`) each focus on one area, and `examples/ftl/l10n.html` shows the localization.
