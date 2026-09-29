# Web components

`ftl.ParsedElement` and `ftl.registry` are the authoring layer: declare a class, register it, and the registry upgrades matching elements once the document has parsed them.

## A component

```js
class Quote extends ftl.ParsedElement {
    static attributes = ['author'];   // configuration: read once, at the upgrade
    static slots = true;
    static template = `
        <blockquote>
            <p>{{{{ slots.default }}}}</p>
            <footer data-tpl-if="author">by {{ author }}</footer>
        </blockquote>
    `;

    render({ slots }) {
        const author = this.declared('author');
        this.template().withOverlay({ slots, author }).renderTo(this);
    }
}

ftl.registry.defineElement('my-quote', Quote).configure();
```
```html
<my-quote author="Ada">Simplicity is <b>prerequisite</b> for reliability.</my-quote>
```

Which of the two attribute lists to use is the first decision about any component: `observed` is for what changes while the page runs, `attributes` for what says how the element was built. [Concepts](02-Concepts#the-two-attribute-tiers) explains the distinction and its consequences.

## Statics

| Static | Purpose |
|---|---|
| `observed` | array of `'name'` or `'name:type'`. **Live** attributes: each forwards to a property after the render, and `reflectTo` writes it back |
| `attributes` | same shape. **Configuration**: read once at the upgrade, answered by `declared(name)` for the element's life, never applied to a property |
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
    C -- yes --> D["slots extracted,<br/>declared attributes read"]
    D --> E["await render({ slots })"]
    E --> E2["the base applies the observed values<br/>to the properties, in declaration order"]
    E2 --> F{"queue settled<br/>after DOMContentLoaded?"}
    F -- no --> F
    F -- yes --> G["document receives ftl:ready"]
```

1. The element connects: `connectedCallback` enqueues it on the registry's upgrade queue.
2. The queue waits until the parser is past the element (`Nodes.waitParsed`), so light-dom children and slots are complete.
3. `upgrade()` runs once: the slots are extracted, every declared attribute is read through its mapper, and `render({ slots })` is awaited. The render builds the dom; a value it needs while building is read with `declared(name)`.
4. The base then applies the **observed** values onto the properties, in declaration order, so every setter runs against a dom that exists. Configuration attributes, the `static attributes` list, are not applied to anything: they were read once and answer `declared(name)` for the element's life.
5. Only then do the properties go live: from that point an attribute write forwards to its property's setter through `attributeChangedCallback`, a hyphenated attribute such as `max-files` driving the camelCase property `maxFiles`. An attribute written *while* the render was still pending is already in the snapshot the base applies. Writing a property before the render is not supported, and a render that threw leaves the forward shut.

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

Custom types: `registry.defineMapper('offset', { unmarshal, marshal })` or the class's own `static mappers` (class wins). Every marshal maps a nullish value to `null`, which removes the attribute.

## Reflection

Writing an attribute from inside its own property setter would come straight back through the observer. `reflectTo` is the one way back:

```js
set value(v) {
    this.#value = v;
    this.reflectTo('value', v);   // attribute in sync, no echo
}
```

It marshals through the type the attribute was declared with, so a setter never encodes its own type: a `presence` attribute becomes `""` or is removed, a `csv` is joined, a `number` is stringified. A value the attribute already carries is not written at all, and the observer is muted for that one attribute while the write happens.

## Slots

With `static slots = true`, light-dom children are extracted into `slots` before rendering:

- children with `slot="name"` land in `slots.name` (`<template slot>` contributes its content, a `<script type="text/html">` contributes its text parsed as html: any other script type slots as the plain node it is).
- everything else lands in `slots.default`.
- slot nodes are removed from the host: `render()` decides where they go, usually through `{{{{ slots.default }}}}` (node interpolation).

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
| `defineComponent(name, value)` | store a component for `registry.component(name)`: loaders, clients, response mappers, the page's `revision` |
| `defineData(...data)` / `defineOverlay(...data)` | replace / append the registry data overlays |
| `defineMapper(k, v)` | register a custom attribute mapper type |
| `plugin(p)` | `p.configure(registry)`, which is how ful installs itself |
| `configure()` | define every parked element; later `defineElement` calls define immediately |
| `evaluator()` | a bound `ExpressionEvaluator` |

## Fragments, attributes, slots, nodes and rendering

Five namespaces on the `ftl` global, each one the dom operations the library itself runs on:

- `Fragments`: `fromHtml(...html)`, `toHtml(fragment)`, `isBlank(fragment)`, `from(...nodes)`, `fromChildNodes(el)`.
- `Attributes`: `forward(prefix, from, to)` (copy `prefix`-prefixed attributes, stripped; `prefix-class` merges classes), `set(el, attr, value)` (nullish removes), `defaultValue(el, k, v)` (writes only where the attribute is absent, and answers what it now holds), `uid(prefix)`.
- `LightSlots`: `from(el)`.
- `Nodes`: `isParsed(el)`, `waitParsed(el)`, `queryChildren(el, sel)`, `queryChildrenAll(el, sel)`.
- `Rendering`: `waitFor(el)`, `waitForChildren(el)`.

`Attributes.forward('input-', this, innerInput)` is the convention every ful field uses to let authors address the inner control: `<ful-input input-inputmode="numeric" input-maxlength="10">`. It reaches what the host does not name itself; an attribute the field declares, `placeholder` among them, is set on the host and the prefixed form of it does not survive (see [fields](09-Ful-fields)).
