# fml

A frontend library with no build step and no dependencies: plain ES modules and script tags, everything the browser already gives you, plus the four pieces it does not.

- **ftl**: templating and web components. `data-tpl-*` attributes, a small expression language over a PEG grammar, and a registry that upgrades your elements once the page is parsed.
- **httpc**: an http client with a composable request builder, interceptors, and a `problems` error contract that maps error responses to typed failures.
- **ful**: 29 web components for forms and flows, built on ftl and httpc. Inputs, selects, files, temporals, filters, tables with pagination and sorting, plus disclosures (tooltips, dialogs, drawers, menus), toasts and navigation (tabs, accordion, wizard). Self-contained css, themed through custom properties, localized in en/it/es/fr.
- **client-errors**: a one-tag script that reports uncaught errors and unhandled rejections to your endpoint, cause chain included.

The four libraries ship as one package, `@optionfactory/fml`. A page loads them as a single IIFE (globals `ftl`, `httpc`, `ful`), as individual IIFEs, or as ES modules, either through a bundler's subpath exports or straight into the page through an import map. [Getting started](01-Getting-started#installing) shows each, and what each costs.

![a ful form: an input with affixes, a select, a switch, a submit button](images/form.png)

## Reading order

The wiki has three entry points, depending on what you are doing.

| you are | start at |
|---|---|
| putting fml elements on a page | [Getting started](01-Getting-started), then [ful getting started](08-Ful-getting-started) |
| writing elements, fields or loaders of your own | [Concepts](02-Concepts), then the [extension pages](21-Extending-elements) |
| looking up one attribute, event or slot | [Element reference](24-Element-reference) |

[Concepts](02-Concepts) is the page to read if you only read one: it states the rendering model, the component model, the field model, the failure model and the styling model in one place, along with the design decisions behind each and what they mean for code you write, and links to the reference page for each. The choices that constrain the whole library, such as dependencies, the browser floor and the security posture, are written down as [decision records](https://github.com/optionfactory/fml/tree/master/docs/decisions) in the repository.

## Table of contents

### The library

- [Getting started](01-Getting-started): install, first template, first component, browser support.
- [Concepts](02-Concepts): how the library works and why: rendering, components, fields, failures, styling.

### ftl: templating and components

- [Templates](03-Templates): the `data-tpl-*` command reference.
- [Expressions](04-Expressions): the expression language.
- [Web components](05-Web-components): the component reference: statics, the two attribute tiers, mappers, the lifecycle, reflection, slots, templates, the registry.
- [Localization](06-Localization): translations, plurals, locale-aware formatters, the built-in message keys.

### httpc: the http client

- [Http client](07-Httpc): the client and request builders, interceptors, the `problems` contract.

### ful: the component library

- [Getting started](08-Ful-getting-started): the plugin, a first form, the elements ful ships.
- [Fields and shared protocols](09-Ful-fields): the field model: form association, the disabled and readonly states, the value and `change`, Enter, validation, the structural tags.
- [Forms](10-Ful-forms): `ful-form`: the submission pipeline, `values`, error routing.
- [Inputs](11-Ful-inputs): `ful-input`, `ful-checkbox`, `ful-radio-group`.
- [Select](12-Ful-select): loaders, multiple selection, keyboard, remote data.
- [Files](13-Ful-files): `ful-input-file`.
- [Temporal inputs](14-Ful-temporal-inputs): local dates and times, instants, and the display elements.
- [Tables](15-Ful-tables): `ful-table`, pagination, sorting, `ful-filter-*`.
- [Disclosures](16-Ful-disclosures): tooltips, dialogs, drawers, menus, toasts.
- [Navigation](17-Ful-navigation): tabs, accordion, wizard.
- [Async sections](18-Async-sections): the protocol those four share for filling a section on demand.
- [Timing and storage](19-Timing-and-storage): debouncing, throttling, and versioned browser storage.
- [Theming](20-Theming): the `--ful-*` tokens, density, dark mode, icons, structural hooks.

### Extending

- [Elements](21-Extending-elements): your own `ParsedElement`, step by step: declaring, rendering, registering, the internals, waiting, render failures, a worked example.
- [Fields](22-Extending-fields): your own form field: which base, the `_build` pieces, value and validity, the checklist.
- [Loaders and components](23-Extending-loaders): replacing where a select, a table or a form gets its data.

### Reference

- [Element reference](24-Element-reference): every `ful-*` element's attributes, slots and events, generated from the source.
- [client-errors](25-Client-errors): the standalone error reporter: the payload it posts, and the endpoint that receives it.
- [Editor support](26-Editor-support): completion and error reporting in IntelliJ IDEA and VS Code for pages that load fml from a CDN.

### The project

- [Security and threat model](https://github.com/optionfactory/fml#security-and-threat-model): the trust boundary, in the README.
- [Decision records](https://github.com/optionfactory/fml/tree/master/docs/decisions): the choices that constrain the whole library, with the reasoning behind each.
- [Changelog](https://github.com/optionfactory/fml/blob/master/CHANGELOG.md): what changed, release by release.

## Conventions

- **The page author is trusted.** Templates, modules, translations and markup are part of the page's source, and raw html is an explicit opt-in through `{{{ }}}`. The threat model is spelled out in the [README](https://github.com/optionfactory/fml#security-and-threat-model).
- **Everything is observable.** Fields emit `change`, forms emit `submit`/`submit:success`/`submit:failure`, pagination emits `page:requested`, sorters emit `sort:requested`, disclosures emit `section:requested`. Field, form, table, pagination, sorter and section events bubble; `tabs:change`, `wizard:change`, a dialog's or a drawer's `close`, `dialog:dismiss`, `drawer:dismiss` and `activechange` do not, so they are listened to on the element that fires them.
- **Everything degrades to the platform.** `ful-*` fields are form-associated custom elements wrapping native controls, the disabled and readonly semantics are the native ones, the dom stays in the light tree, and the styles hook structural tags rather than classes.
