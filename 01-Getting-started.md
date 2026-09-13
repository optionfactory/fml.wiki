# Getting started

fml is loaded as plain scripts or ES modules: there is no build step, no bundler, no compiler. Pick the flavor you need.

## Installing

### Single IIFE (all three libraries)

One tag, three globals: `ftl`, `httpc`, `ful`.

```html
<script
    src="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/fml.iife.min.js"
    integrity="{INTEGRITY}"
    crossorigin="anonymous"
    referrerpolicy="no-referrer"></script>
```

### Individual IIFEs

Load `ftl` and `httpc` before `ful` (ful resolves them from the globals):

```html
<script src="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ftl.iife.min.js"
    integrity="{INTEGRITY}" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
<script src="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/httpc.iife.min.js"
    integrity="{INTEGRITY}" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
<script src="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ful.iife.min.js"
    integrity="{INTEGRITY}" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```

Pin `{VERSION}` to a released version (or a major tag like `@9`) and fill `{INTEGRITY}` with the resource's hash.

### ES modules, through a bundler

The npm package is `@optionfactory/fml`, with one subpath per library:

```js
import { Template, registry, ParsedElement } from '@optionfactory/fml/ftl';
import { HttpClient } from '@optionfactory/fml/httpc';
import * as ful from '@optionfactory/fml/ful';
```

Styles ship as `@optionfactory/fml/fml.css` (everything) or `@optionfactory/fml/ful.css` (ful alone). ful's components need their stylesheet; see [ful getting started](08-Ful-getting-started).

These subpaths resolve to the **unminified** builds, which is what a bundler wants, since it minifies the result itself.

### ES modules, with no build step

A page can load the modules directly. Name them once in an import map, and your own script imports by name rather than by url:

```html
<link rel="modulepreload" href="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/fml.min.mjs">
<link rel="modulepreload" href="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ftl.min.mjs">
<link rel="modulepreload" href="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/httpc.min.mjs">
<link rel="modulepreload" href="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ful.min.mjs">

<script type="importmap">
{
    "imports": {
        "fml": "https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/fml.min.mjs",
        "fml/ftl": "https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ftl.min.mjs",
        "fml/httpc": "https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/httpc.min.mjs",
        "fml/ful": "https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ful.min.mjs"
    },
    "integrity": {
        "https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/fml.min.mjs": "{INTEGRITY}",
        "https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ftl.min.mjs": "{INTEGRITY}",
        "https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/httpc.min.mjs": "{INTEGRITY}",
        "https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ful.min.mjs": "{INTEGRITY}"
    }
}
</script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/ful.css"
    integrity="{INTEGRITY}" crossorigin="anonymous">

<script type="module">
    import { registry, ParsedElement } from 'fml';
    import { Plugin } from 'fml/ful';

    class Callout extends ParsedElement {
        static attributes = ['tone'];
        static template = `<p class="callout"><b>{{ tone }}</b>: {{{{ slots.default }}}}</p>`;
        static slots = true;
        render({ slots }) {
            this.replaceChildren(this.template().withOverlay({ slots, tone: this.declared('tone') }).render());
        }
    }

    registry
        .plugin(new Plugin({ language: 'en' }))
        .defineElement('x-callout', Callout)
        .configure();
</script>
```

The `modulepreload` links start the four fetches at once rather than waiting for the entry to be parsed. They are optional, and [which flavour to pick](#which-flavour-to-pick) has what they cost.

Three things are worth knowing about this shape.

**Point the map at the `.min.mjs` builds.** The bare specifiers of the package resolve to the unminified ones, which is right for a bundler and wrong for a browser: unminified is about twice the bytes over the wire.

**Every module in the graph needs an integrity entry, not just the entry point.** `fml.min.mjs` imports its three siblings, and the `integrity` key is what covers those: a module fetched without its own `integrity` attribute takes the metadata the map holds for its url. A hash that does not match blocks that module, and everything that imported it.

**The `integrity` key is newer than the rest of the library's floor**: Chrome and Edge 127, Firefox 138, Safari and iOS 18. Import maps themselves are far older and are fine (Chrome 89, Firefox 108, Safari 16.4). Below the integrity versions the key is ignored and the modules load **unverified**, so treat it as defence in depth rather than a guarantee, exactly as you would `integrity` on a plain script tag in a browser that ignored it.

### Which flavour to pick

The flavours differ in **when the elements upgrade**, because a classic script in `<head>` blocks the parser and a module script does not.

A blocking script defines the elements before the body is parsed, so each one upgrades as the parser reaches it. A module script is deferred by the platform, so nothing is defined until parsing finishes and every element upgrades in one batch. There is no non-deferred form of `type="module"`, and `<script defer>` on a classic script behaves like the module.

Measured on an ordinary page, 25 fields, gzip, median of five runs:

| | first paint | form usable | over the wire |
|---|---|---|---|
| **cable** blocking iife | 152ms | 149ms | 45KB |
| module, minified, preloaded | 108ms | 148ms | 46KB |
| module, minified | 88ms | 149ms | 46KB |
| module, unminified | 88ms | 231ms | 96KB |
| **4g** blocking iife | 248ms | 245ms | 45KB |
| module, minified, preloaded | 216ms | 240ms | 46KB |
| module, minified | 204ms | 299ms | 46KB |
| module, unminified | 204ms | 318ms | 96KB |
| **slow 4g** blocking iife | 580ms | 569ms | 45KB |
| module, minified, preloaded | 468ms | 585ms | 46KB |
| module, minified | 412ms | 591ms | 46KB |
| module, unminified | 412ms | 847ms | 96KB |

The trade is **a blank page and then everything, against the page immediately and a form that fills in slightly later.** The blocking script gets the form working first and pays for it with first paint: nothing at all appears, header and prose included, until the library has downloaded and run.

So pick by what the page mostly is. A page that is mostly form gains from the blocking script. A page with content around the form gains from modules. On a fast connection it is a wash either way.

**`modulepreload` is worth adding, with a caveat.** Without it the browser fetches the entry, parses it, discovers its three imports and only then fetches those, which is a round trip that buys nothing:

```html
<link rel="modulepreload" href=".../dist/fml.min.mjs">
<link rel="modulepreload" href=".../dist/ftl.min.mjs">
<link rel="modulepreload" href=".../dist/httpc.min.mjs">
<link rel="modulepreload" href=".../dist/ful.min.mjs">
```

It collapses that waterfall and on 4G it is what puts the module ahead of the blocking script outright. It helps much less where the connection is bandwidth-bound rather than latency-bound, and it costs first paint everywhere, since the preloads compete for bandwidth with the html and css the page needs in order to paint at all. An import map's `integrity` entries cover preloaded modules too, so adding the links does not weaken the verification.

The one choice that is simply worse is loading the **unminified** modules in a browser, which costs 250ms to a usable form on slow 4G for nothing.

One consequence of the deferred shape is worth expecting: ful hides a field until it has rendered, so with a module entry the form area stays blank until the batch lands rather than filling in progressively. A page that would rather show its fields unstyled than show a gap can turn that off with one rule, since everything ful ships is in a cascade layer. See [Theming](20-Theming#what-is-guarded-and-what-is-not).

## A first template

Templates are html with `data-tpl-*` attributes; expressions in `{{ }}` are evaluated against a data object.

```html
<template id="greeting">
    <h1>{{ title }}</h1>
    <p data-tpl-if="morning">Good morning</p>
    <p data-tpl-if="!morning">Good evening</p>
</template>
<div id="target"></div>

<script>
    const template = ftl.Template.fromSelector('#greeting');
    template.withOverlay({ title: 'Hello world', morning: true }).renderToSelector('#target');
</script>
```

`withOverlay(...)` pushes data on the template's data stack; `renderToSelector` renders into the first match. The full command reference lives in [Templates](03-Templates), the expression language in [Expressions](04-Expressions).

## A first component

Components extend `ftl.ParsedElement` and are registered on the `ftl.registry`. The registry waits for the document to parse, upgrades every element, then fires `ftl:ready` on `document`:

```html
<my-instant>2030-12-10T11:12:13.456</my-instant>

<script>
    class Instant extends ftl.ParsedElement {
        #format = new Intl.DateTimeFormat('it-IT', {
            year: 'numeric', month: '2-digit', day: '2-digit',
            hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: false,
        });
        async render() {
            this.innerText = this.#format.format(new Date(this.innerText.trim()));
        }
    }

    ftl.registry
        .defineElement('my-instant', Instant)
        .configure();
</script>

<script>
    document.addEventListener('ftl:ready', () => console.log('every element upgraded'));
</script>
```

`render()` receives `{ slots }` and is the single authoring hook; statics declare the element's attributes, templates and slots. [Concepts](02-Concepts) explains the model, [Web components](05-Web-components) is the reference, and [Extending elements](21-Extending-elements) is the practical guide.

## Expressions call modules

Expression functions live in modules registered on the registry and are called as `#module:function(...)`:

```js
ftl.registry
    .defineModule('text', { concat: (separator, ...txt) => txt.join(separator) })
    .configure();
```

```html
<p>{{ #text:concat(' ', 'Hello', 'world') }}</p>
```

There is no `eval` anywhere: expressions are parsed by a grammar and interpreted. `Localization` registers itself the same way, which is where `#l10n:t('key', {count: 3})` comes from. See [Localization](06-Localization).

## Browser support

fml targets evergreen browsers from spring 2024. The hard floor is Chrome/Edge 123 (March 2024), Firefox 125 (April 2024) and Safari 17.5 (May 2024), set by the newest platform features the library leans on everywhere: `light-dark()`, the Popover API, `Promise.withResolvers`, `:has()` and native CSS nesting. Below the floor, script or styling fail outright.

One feature carries a fallback, and two degrade.

**The anchored popovers**, being the tooltip's note, the select's dropdown and the filter and boolean-value menus, are placed by CSS anchor positioning where the platform has it:

| engine | version | released |
|---|---|---|
| Chrome / Edge | 129 | September 2024 |
| Safari | 26 | September 2025 |
| Firefox | 147 | January 2026 |

Firefox's support is partial against the full specification, but it covers the subset fml uses: `anchor-name`, `position-anchor` and `position-area`, the last Baseline since January 2026.

**Below those versions there is no visible degradation.** The library places the popovers beside their invoker itself, drawing the same geometry the anchor css would: menus below their invoker and start-aligned, notes on the side their `placement` picks and centred on it, the select's dropdown stretched to its invoker's width. Each is clamped into the viewport and follows its invoker on scroll and resize while open.

The fallback is chosen once by asking `CSS.supports` for the exact properties the stylesheet uses, so where the platform carries them it never runs at all and the stylesheet does the work alone. A test forces it on, so all three engines cover the hand placement on every run.

**The flash guard** keeps a field invisible until it has rendered, through a custom state matched with `:state()`, Baseline since May 2024: Chrome and Edge 125, Firefox 126, Safari and iOS 17.4. Safari is already below the hard floor, so only Chrome 123 and 124 and Firefox 125 are affected. There the selector is not understood, the rule is dropped, and a field is visible for the moment between its markup being parsed and its render finishing. Nothing else changes.

**The label and description wiring** is the one that degrades invisibly. It uses ARIA element reflection, Baseline since April 2025, and an older browser keeps the visible layout intact while assistive technology silently loses the label and description associations.

On iOS every browser runs the system WebKit, so the floor reads in iOS versions. iOS 17.5 (May 2024) or newer is the hard floor, which every iPhone from the XS and XR onward can reach. The anchored-popover tier is iOS 26 (September 2025), iPhone 11 onward; below it the hand placement keeps the popovers where the css would have put them.

The test suite runs on current Chromium, Firefox and WebKit on every `npm run verify`.

## Where to go next

- [Concepts](02-Concepts) for the model behind all of it. Read this one first if you intend to build on the library rather than just use it.
- [Templates](03-Templates) and [Expressions](04-Expressions) for the ftl core.
- [Web components](05-Web-components) for the element reference.
- [Http client](07-Httpc) for httpc on its own.
- [ful getting started](08-Ful-getting-started) for the component library.
