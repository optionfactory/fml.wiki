# Web components

`ftl.ParsedElement` and `ftl.registry` are the authoring layer: declare a class, register it, and the registry upgrades matching elements once the document has parsed them.

## A component

```js
class Quote extends ftl.ParsedElement {
    static observed = ['author'];        // observed attributes, with optional :type
    static attributes = ['data-source']; // mapped, but not observed
    static template = `
        <blockquote>
            <p>{{{{ slots.default }}}}</p>
            <footer data-tpl-if="observed.author">— {{ observed.author }}</footer>
        </blockquote>
    `;
    static slots = true;

    async render({ slots, observed }) {
        this.template().withOverlay({ slots, observed }).renderTo(this);
    }
}

ftl.registry.defineElement('my-quote', Quote).configure();
```
```html
<my-quote author="Ada">Simplicity is <b>prerequisite</b> for reliability.</my-quote>
```

## Statics

| Static | Purpose |
|---|---|
| `observed` | array of `'name'` or `'name:type'` — attributes that become properties and sync back |
| `attributes` | same shape, mapped but not observed |
| `template` | the default template html string |
| `templates` | `{ [name]: html }` named templates (merged with `template` as `default`) |
| `slots` | `true` to extract light-dom slots before rendering |
| `mappers` | `{ [type]: { unmarshal, marshal } }` custom attribute types |
| `config` | static value exposed to templates as `config` |

## Lifecycle

```mermaid
flowchart TD
    A["element connects"] --> B["enqueued on the upgrade queue"]
    B --> C{"parser past the element?"}
    C -- "no (waits)" --> C
    C -- yes --> D["slots extracted,<br/>observed attributes unmarshaled"]
    D --> E["await render({ slots, observed })"]
    E --> F{"queue settled<br/>after DOMContentLoaded?"}
    F -- no --> F
    F -- yes --> G["document receives ftl:ready"]
```

1. The element connects: `connectedCallback` enqueues it on the registry's upgrade queue.
2. The queue waits until the parser is past the element (`Nodes.waitParsed`), so light-dom children and slots are complete.
3. `upgrade()` runs once: slots are extracted, observed attributes are unmarshaled, and `render({ slots, observed })` is awaited.
4. Attribute writes are routed by the render: before it completes they land in the `observed` snapshot the render applies, after it they forward to the same-named property setter through `attributeChangedCallback` (the live door). Writing properties before the render is not supported.

When the whole queue has settled after `DOMContentLoaded`, `document` receives **`ftl:ready`**. A failing component does not hold readiness back; `Rendering.waitFor(el)` / `Rendering.waitForChildren(el)` await a specific subtree instead.

## Attribute mappers

The `:type` suffix chooses how attribute strings become property values (and back):

| Type | unmarshal | marshal |
|---|---|---|
| `string` (default) | the string | `String(value)` |
| `number` | `Number(str)` (`null` stays `null`) | `String(value)` |
| `presence` | attribute present → `true`/`false` | `''` when true, removed when false |
| `bool` | `str === 'true'` | `'true'`/`'false'` |
| `json` | `JSON.parse(str)` | `JSON.stringify(value)` |
| `csv` | split `,`, trim, drop empties (`null` → `[]`) | `value.join(',')` |
| `csvm` | csv **only if** the element has `multiple`, scalar otherwise | mirrors unmarshal |

Custom types: `registry.defineMapper('offset', { unmarshal, marshal })` or the class's own `static mappers` (class wins). Every marshal maps a nullish value to `null` — the attribute is removed.

## Reflection

Writing an attribute from inside its own property setter loops; `reflect` scopes the write so the change is not fed back:

```js
set value(v) {
    this.#value = v;
    this.reflectTo('value', v);   // attribute in sync, no echo
}
```

`reflect(fn)` does the same for arbitrary code.

## Slots

With `static slots = true`, light-dom children are extracted into `slots` before rendering:

- children with `slot="name"` land in `slots.name` (`<template slot>` contributes its content, `<script type="text/html">` and `<script type="text/ftl">` contribute their text parsed as html: any other script type slots as the plain node it is)
- everything else lands in `slots.default`
- slot nodes are removed from the host: `render()` decides where they go, usually through `{{{{ slots.default }}}}` (node interpolation)

## Templates in components

`this.template(name?)` returns the class's compiled template pre-bound to the registry's modules and data, with `config` overlaid. Compose freely:

```js
async render(c) {
    this.template().withOverlay(c).renderTo(this);
    this.template('row').withOverlay(row).appendTo(this.#list);
}
```

## The registry

| Method | Effect |
|---|---|
| `defineElement(tag, klass)` | register an element (parked until `configure()`, immediate after) |
| `defineModule(name, value)` | merge an expression module (`falsy` name merges `value` itself) |
| `defineModules(modules)` | replace all modules |
| `defineComponent(name, value)` | store a component for `registry.component(name)` — loaders, clients |
| `defineData(...data)` / `defineOverlay(...data)` | replace / append the registry data overlays |
| `defineMapper(k, v)` | register a custom attribute mapper type |
| `plugin(p)` | `p.configure(registry)` — how ful installs itself |
| `configure()` | define every parked element; later `defineElement` calls define immediately |
| `context()` / `evaluator()` | `{ modules, data }` / a bound `ExpressionEvaluator` |

## DOM helpers

All exposed on the `ftl` global:

- `Fragments` — `fromHtml(...html)`, `toHtml(fragment)`, `isBlank(fragment)`, `from(...nodes)`, `fromChildNodes(el)`
- `Attributes` — `forward(prefix, from, to)` (copy `prefix`-prefixed attributes, stripped; `prefix-class` merges classes), `toggle(el, attr, value)`, `set(el, attr, value)` (nullish removes), `defaultValue(el, k, v)`, `flip(el, attr)`, `uid(prefix)`
- `LightSlots` — `from(el)`
- `Nodes` — `isParsed(el)`, `waitParsed(el)`, `queryChildren(el, sel)`, `queryChildrenAll(el, sel)`
- `Rendering` — `waitFor(el)`, `waitForChildren(el)`

`Attributes.forward('input-', this, innerInput)` is the convention every ful field uses to let authors address the inner control: `<ful-input input-placeholder="MM/DD" input-inputmode="numeric">`.
