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

### ES modules

The npm package is `@optionfactory/fml`, with one subpath per library:

```js
import { Template, registry, ParsedElement } from '@optionfactory/fml/ftl';
import { HttpClient } from '@optionfactory/fml/httpc';
import * as ful from '@optionfactory/fml/ful';
```

Styles ship as `@optionfactory/fml/fml.css` (everything) or `@optionfactory/fml/ful.css` (ful alone). ful's components need their stylesheet; see [ful getting started](08-Ful-getting-started).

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

One feature carries a fallback, and one degrades.

**The anchored popovers**, being the tooltip's note, the select's dropdown and the filter and boolean-value menus, are placed by CSS anchor positioning where the platform has it:

| engine | version | released |
|---|---|---|
| Chrome / Edge | 129 | September 2024 |
| Safari | 26 | September 2025 |
| Firefox | 147 | January 2026 |

Firefox's support is partial against the full specification, but it covers the subset fml uses: `anchor-name`, `position-anchor` and `position-area`, the last Baseline since January 2026.

**Below those versions there is no visible degradation.** The library places the popovers beside their invoker itself, drawing the same geometry the anchor css would: menus below their invoker and start-aligned, notes on the side their `placement` picks and centred on it, the select's dropdown stretched to its invoker's width. Each is clamped into the viewport and follows its invoker on scroll and resize while open.

The fallback is chosen once by asking `CSS.supports` for the exact properties the stylesheet uses, so where the platform carries them it never runs at all and the stylesheet does the work alone. A test forces it on, so all three engines cover the hand placement on every run.

**The label and description wiring** is the one that degrades. It uses ARIA element reflection, Baseline since April 2025, and an older browser keeps the visible layout intact while assistive technology silently loses the label and description associations.

On iOS every browser runs the system WebKit, so the floor reads in iOS versions. iOS 17.5 (May 2024) or newer is the hard floor, which every iPhone from the XS and XR onward can reach. The anchored-popover tier is iOS 26 (September 2025), iPhone 11 onward; below it the hand placement keeps the popovers where the css would have put them.

The test suite runs on current Chromium, Firefox and WebKit on every `npm run verify`.

## Where to go next

- [Concepts](02-Concepts) for the model behind all of it. Read this one first if you intend to build on the library rather than just use it.
- [Templates](03-Templates) and [Expressions](04-Expressions) for the ftl core.
- [Web components](05-Web-components) for the element reference.
- [Http client](07-Httpc) for httpc on its own.
- [ful getting started](08-Ful-getting-started) for the component library.
