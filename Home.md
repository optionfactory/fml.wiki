# fml

A minimalist frontend library: no build step, no dependencies, plain ES modules and script tags. Everything the browser gives you, plus the four pieces it does not.

- **ftl** — templating and web components: `data-tpl-*` attributes, a small expression language over a PEG grammar, and a registry that upgrades your elements once the page is parsed.
- **httpc** — an http client: a composable request builder, interceptors, and a `problems` error contract that maps error responses to typed failures.
- **ful** — web components for forms and flows, built on ftl and httpc: inputs, selects, files, temporals, filters, tables with pagination and sorting, plus the disclosure family (tooltips, dialogs, drawers), toasts and navigation (tabs, accordion, wizard). Self-contained css, themed through custom properties, localized in en/it/es/fr.
- **client-errors** — a one-tag script that reports uncaught errors and unhandled rejections to your endpoint.

Since version 9 the three libraries ship as one package, `@optionfactory/fml`, and can be loaded as a single IIFE (globals `ftl`, `httpc`, `ful`), as individual IIFEs, or as ES module subpath exports.

![a ful form: an input with affixes, a select, a switch, a submit button](images/form.png)

## Table of contents

### ftl

- [Getting started](01-Getting-started) — install, first template, first component.
- [Templates](02-Templates) — the `data-tpl-*` command reference.
- [Expressions](03-Expressions) — the expression language.
- [Web components](04-Web-Components) — `ParsedElement`, the registry, lifecycle, attribute mappers.
- [Localization](05-Localization) — translations, plurals, locale-aware formatters.

### httpc

- [Http client](06-Httpc) — the client and request builders, interceptors, the `problems` contract.

### ful

- [Getting started](07-Ful-Getting-started) — install, the plugin, a first form.
- [Core concepts](08-Ful-Core-concepts) — shared field protocols, structural tags, theming, utilities.
- [Forms](09-Ful-Forms) — `ful-form`: submission pipeline, values, error routing.
- [Inputs](10-Ful-Inputs) — `ful-input`, `ful-checkbox`, `ful-radio-group`.
- [Select](11-Ful-Select) — `ful-select`: loaders, multiple selection, keyboard, remote data.
- [Files](12-Ful-Files) — `ful-input-file`.
- [Temporal inputs](13-Ful-Temporal-inputs) — local date/time, instants, and the display elements.
- [Tables](14-Ful-Tables) — `ful-table`, pagination, sorting, `ful-filter-*`.
- [Theming](15-Theming) — the design system: `--ful-*` tokens, density, dark mode, icons.
- [Building ful components](16-Custom-components) — extending `ful.Input`, the field conventions, styling.
- [Disclosures and navigation](17-Disclosures-and-navigation) — `ful-tooltip`, `ful-dialog`, `ful-drawer`, `ful-toasts`, `ful-tabs`, `ful-accordion`, `ful-wizard`.

## Conventions

- The library trusts the page author: templates, modules, translations and markup are part of the page's source, and raw html is an explicit opt-in. The security model is spelled out in the [README](https://github.com/optionfactory/fml#security-and-threat-model).
- Everything is observable: fields emit `change`, forms emit `submit`/`submit:success`/`submit:failure`, pagination emits `page-requested`, sorters emit `sort-requested`. Custom events bubble.
- Everything degrades to the platform: `ful-*` fields are form-associated custom elements wrapping native controls, the disabled/readonly semantics are the native ones, and the styles hook structural tags rather than classes.
