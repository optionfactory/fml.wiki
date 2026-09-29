# Concepts

This page is the model behind everything else: how fml renders, how a component comes alive, what a field promises, how failures travel, and how the styles are layered. Read it once and the rest of the wiki is reference material.

## What fml is

fml is four small libraries that run in the browser as they are. There is no build step, no bundler requirement and no runtime dependency: you load a script tag or import an ES module, and the page works.

```mermaid
flowchart TD
    ftl["<b>ftl</b><br/>templates, expressions,<br/>components, registry"]
    httpc["<b>httpc</b><br/>request builder,<br/>interceptors, failures"]
    ful["<b>ful</b><br/>fields, forms, tables,<br/>disclosures, navigation"]
    ce["<b>client-errors</b><br/>uncaught errors → your endpoint"]
    ftl --> ful
    httpc --> ful
```

`ftl` and `httpc` are independent of each other and of `ful`. `ful` is built on both. `client-errors` stands alone: one script tag that needs nothing else.

Three decisions shape everything that follows.

**Components render into the light DOM.** There is no shadow root. Your css reaches inside a `ful-select`, the page's own stylesheet applies, and a field's inner `<input>` is a real node you can query. The cost is that fml has to manage slotting and style isolation itself; the benefit is that nothing is sealed away from you.

**The page author is trusted.** Templates, expressions, translations and markup are program source, not user input. Expressions are as powerful as a script tag, by design. Data arriving from a server is passed to them *as data* and never spliced into them as text. The full statement is in the [README's threat model](https://github.com/optionfactory/fml#security-and-threat-model).

**Elements upgrade once, after the parser has seen their markup.** A component's children are its input, so it cannot render before they exist. The registry queues elements and upgrades them when the document is ready, which is why there is a `ftl:ready` event and a `Rendering.waitFor` rather than a constructor that renders.

## The rendering model

A `Template` is two things held together: a compiled `DocumentFragment` and the **scope** it renders in. Both are immutable. Adding data or changing the scope returns a new `Template`, so one piece of compiled markup can be rendered against any number of scopes.

```mermaid
flowchart LR
    html["markup string<br/>or &lt;template&gt;"] -->|"Template.fromHtml"| tpl["Template<br/>(fragment + scope)"]
    tpl -->|"withOverlay(data)"| tpl2["Template'<br/>(same fragment, wider scope)"]
    tpl2 -->|"render()"| frag["DocumentFragment"]
    tpl2 -->|"renderTo(el)"| dom["el's children replaced"]
```

Rendering walks the fragment once and does two kinds of work.

**Interpolations** replace text and attribute values:

| form | meaning |
|---|---|
| `{{ expr }}` | the value as a **text node**, so markup in it renders as literal text |
| `{{{ expr }}}` | the value as **html**, through `innerHTML`: an explicit opt-in |
| `{{{{ expr }}}}` | the value as a **`Node`**, throwing on a string, so it cannot inject markup |
| `data-tpl-<attr>="expr"` | sets `<attr>` to the value; a boolean toggles the attribute |

**Commands** are `data-tpl-*` attributes that restructure the tree: `if`/`when` gate, `with`/`each` open a new scope, `class-append`/`attr-append` add to what is there, `remove` drops a node or its tag, `verbatim` stops the walk. They run in a fixed order, so each command sees the node as the previous ones left it. The order is the semantics, and it is documented in [Templates](03-Templates).

### The scope

A scope is one value, an `ExpressionEvaluator`, holding two things:

- the **modules** a call like `#l10n:t('key')` resolves against.
- the **data stack** a bare identifier like `user.name` resolves against, innermost first.

`withOverlay(data)` pushes a layer and returns a new evaluator; nothing is mutated, so a `data-tpl-each` can widen the scope for one subtree without affecting the rest of the render. A bare identifier that no layer carries is `undefined`, so a bare `window`, `document` or `fetch` is not the global: a name is looked up on the stack alone. That is how names resolve, not a sandbox; member access still reaches the page, as the trust boundary above says.

## The component model

A component is a class extending `ParsedElement`. What it *is* is stated declaratively in statics; what it *does* at render time is one method.

### The declaration

| static | meaning |
|---|---|
| `observed` | attributes that stay live: each forwards to a property after the render |
| `attributes` | attributes read **once**, at the upgrade: configuration |
| `template` / `templates` | the markup, as a string or a map of named strings |
| `slots` | `true` if the element reads its light-dom children as slots |
| `mappers` | extra attribute types, beyond the built-in ones |
| `config` | constants the class's templates read as `config.*` |

Both attribute lists take a `name:type` syntax, where the type names a mapper:

| type | attribute → property | property → attribute |
|---|---|---|
| `string` *(default)* | the string, or `null` | the string, or removed |
| `number` | `Number(v)`, or `null` | the digits, or removed |
| `presence` | `true` when present | `""`, or removed |
| `bool` | `v === 'true'` | `"true"` / `"false"` |
| `json` | `JSON.parse(v)` | `JSON.stringify(v)` |
| `csv` | split on commas, trimmed | joined with commas |

Declarations compose along the inheritance chain, base first, so a subclass inherits what its parent observes and can refine a type or move a name's position without repeating the list.

### The two attribute tiers

This is the distinction that explains most of a component's surface.

**Observed** attributes are live. After the render, writing the attribute sets the property and writing the property reflects the attribute. `value`, `disabled` and `current` are observed: they change while the page runs.

**Configuration** attributes are read once, when the element upgrades, and never again. `src`, `method`, `loader`, `placement` and `k-type` are configuration: they say how the element is built, not what it currently holds. Writing one after the upgrade does nothing, deliberately: the element is not going to rebuild itself.

Everything declared is read through one accessor, `declared(name)`, which answers the configuration value for the element's life and the observed value while the render is still running.

### The lifecycle

```mermaid
sequenceDiagram
    participant P as parser
    participant E as element
    participant R as registry
    P->>E: connectedCallback
    E->>R: enqueue
    Note over R: waits for the document
    R->>E: upgrade()
    E->>E: read the declared attributes
    E->>E: render({ slots })
    Note over E: builds the dom the setters drive
    E->>E: apply the observed values to the properties
    Note over E: in declaration order
    E->>E: properties go live
    R-->>P: ftl:ready (once the queue drains)
```

Three consequences:

- **`render` receives the slots alone.** It builds the dom. The base then applies the observed attributes onto the properties, in declaration order, so every setter runs against a dom that exists. A render needing a declared value while it builds asks `declared(name)`.
- **Properties become writable only after the render.** Writing a property before the upgrade is not supported; writing an *attribute* before it is, and lands in the snapshot the base applies.
- **A render that throws leaves the element half-built and shut.** The properties never go live, so a later attribute write cannot reach setters that assume pieces the failed render never created.

### Knowing when the parser is past an element

`connectedCallback` fires as soon as the opening tag is seen, which is too early: the element's children are its input, and they do not exist yet. So the queue has to know when the **closing** tag has been parsed, and the platform offers no event for that.

The test it uses instead follows from how the parser works. Nodes are appended in document order, so an element is complete once it, or any of its ancestors, has a next sibling: something after it exists, therefore the parser has already moved past its closing tag.

```
<section>
    <div>
        <my-el></my-el>   ← complete once anything follows it, its div, or its section
    </div>
</section>
```

The test is **one-directional**, which is the part worth understanding. A `true` is reliable. A `false` only means "not known yet", because an element that is genuinely the last node in the document never gains a following sibling at all. That is why the wait carries `DOMContentLoaded` as a deadline rather than trusting the test alone.

In practice it settles immediately for almost everything. Formatted markup puts a whitespace text node between an element and its parent's closing tag, and that node is itself a following sibling, so the element is complete the moment its own markup ends. Whitespace-free markup has no such node, and those elements fall through to the deadline and upgrade when the document does. Nothing breaks either way; the difference is whether an element upgrades during the parse or at the end of it.

An element inserted into an already-parsed page usually passes the test on the spot, since something already follows one of its ancestors, so dynamic insertion costs nothing extra.

### The upgrade queue

`connectedCallback` does not render. It puts the element on the registry's queue, and the queue does the rest.

It has to be a queue rather than a list, because a component's render can connect further components: a table renders rows holding fields, and those fields call `connectedCallback` while the table is still rendering. They enqueue into a queue that is already being drained.

So draining is a fixed point rather than a pass. Take everything currently queued, wait for all of it, then look again, and stop only when nothing is left.

```mermaid
flowchart LR
    A["take what is queued"] --> B["await all of it"]
    B --> C{"anything new?"}
    C -- yes --> A
    C -- "no" --> D["settled"]
```

Two things follow. **`ftl:ready` is that fixed point being reached** after `DOMContentLoaded`, not merely the first batch finishing. And **a component that fails does not hold readiness back**: its rejection belongs to whoever awaited that element, while the page still becomes ready.

### Reflection

A property writes its attribute back through `reflectTo(name, value)`, which marshals through the declared mapper, skips the write when the attribute already carries that value, and mutes the observer for that one attribute. A setter never has to know how its own type serializes.

### The registry

One registry per page, `ftl.registry`, holds the component definitions, the expression modules, the named components (loaders, http clients, mappers) and the upgrade queue.

```js
ftl.registry
    .plugin(new ful.Plugin({ language: 'en' }))
    .defineElement('my-widget', MyWidget)
    .defineModule('fmt', { money: (v) => `€${v.toFixed(2)}` })
    .configure();
```

Definitions made before `configure()` are deferred, so import order never matters. After it, they take effect immediately. An element resolves its templates and its components through **the registry that defined it**, so a `new Registry()` can host its own elements. The waits below cover `ftl.registry` alone: `Rendering.waitFor` does not see another registry's upgrades, which that registry answers through its own `whenUpgraded(el)` and `ready()`. Each registry dispatches its own `ftl:ready` on the document.

Three ways to wait:

| you want | use |
|---|---|
| the whole page rendered | `ftl:ready`, or `await ftl.registry.ready()` |
| an element and its descendants rendered | `await ftl.Rendering.waitFor(el)` |
| an element's children rendered | `await ftl.Rendering.waitForChildren(el)` |

`ready()` never rejects: it means the queue drained. `Rendering.waitFor` rejects with whatever the upgrade threw.

## The field model

Every `ful-*` field is a **form-associated custom element** wrapping a native control.

```mermaid
flowchart TD
    form["&lt;form&gt;"] -->|"form.elements"| host
    subgraph host["&lt;ful-input name='email'&gt;: the form citizen"]
        direction TB
        label["&lt;label&gt;"]
        subgraph group["ful-control-group"]
            inner["&lt;input form=''&gt;<br/>detached from the form"]
        end
        err["ful-field-error<br/>the live region"]
        label ~~~ group ~~~ err
    end
    host -->|"name + value"| values["extracted values"]
```

The inner control carries `form=""`, which detaches it from any surrounding form. That is what makes the **host** the single form citizen: it appears in `form.elements`, it carries the `name`, and it is what extraction reads. Without it every field would submit twice.

### What a field implements

A concrete field implements one method, `_build(conf)`, which creates its dom and **returns the pieces the base drives**:

| piece | what the base does with it |
|---|---|
| `fragment` | mounted on the host |
| `control` | the focus target; the claims and the aria reach it |
| `error` | the field's live region |
| `label` | names the control, natively with `for`/`id` where it can and with `aria-labelledby` where it cannot |
| `described` | moves the error's description elsewhere, for a field with no single control |
| `claims` | a wrapper the claims act on instead of the control |
| `announces` | the element whose role accepts `aria-readonly` / `aria-required`; `null` for none |
| `freeze` | for a field with no usable native `readOnly`: the base refuses gestures inside it |
| `also` | further controls that mirror `disabled` and `readOnly` |

The base does the wiring, the mounting and the application of the declared state. Nothing in the base is there to be called from a subclass's build: the subclass returns data and the base acts on it.

### The claims

`disabled`, `readonly` and `required` are **claims**: the attribute on the host is the author's, and nothing else writes it.

```mermaid
flowchart LR
    claim["disabled attribute<br/>(the author's claim)"] --> eff(["claim <b>or</b> ancestry"])
    anc["disabled &lt;fieldset&gt; ancestry<br/>(the platform's)"] --> eff
    eff --> dis["matches :disabled, dimmed,<br/>left out of the values"]
    claim -.->|"reflected by"| prop[".disabled property<br/>the claim alone"]
```

The effective state is the platform's composition of claim **or** ancestry, readable as `el.matches(':disabled')`. The property reflects the claim alone, exactly like a native input.

`readonly` reaches the control's native `readOnly` where there is one. Where there is not, as on a checkbox, a radio group, a file field or a filter menu, the field names a `freeze` piece and the base refuses gestures inside it while the claim holds. The control stays focusable and readable, which is the whole point: a readonly field must still be reachable by a screen reader.

### Value, change and validity

- **`value`** is a plain property. `null` means empty, never `undefined`. Form extraction and `values =` assignment both go through it.
- **`change`** is republished from the host: bubbling, not cancelable, with `{ value }` in the detail. The inner control's own `change` is stopped, so a listener never sees it twice. `el.value === evt.detail.value` holds for every field.
- **`setCustomValidity(msg)`** sets the custom error, marks `aria-invalid`, and renders the message into the field's `ful-field-error`; a falsy message clears both.

## The failure model

Failures carry structure, not just a message.

```mermaid
flowchart TD
    srv["server responds 4xx/5xx"] -->|"failures+json / problem+json"| f["HttpClientError<br/>problems: [{ type, context, reason, details }]"]
    f --> form["ful-form catches it"]
    form -->|"context names a field"| field["setCustomValidity on that field"]
    form -->|"context names nothing"| banner["ful-errors banner"]
```

A `problem`'s `context` is a field name, which is what lets a form route each message to the input it belongs to rather than dumping everything in a banner. On the transport side the vocabulary is narrow and deliberate: `CONNECTION_PROBLEM` means the transport refused to deliver, `UNEXPECTED_PROBLEM` means code in the request chain threw, `UNMARSHALING_PROBLEM` means the response body could not be read as the requested type, `GENERIC_PROBLEM` carries a served status whose body did not match the contract.

Render failures are their own shape: a `RenderError` carries one frame per nesting level, each naming the directive, its expression and the node's open tag, chained through `cause` from the outermost nesting down to the expression that failed. A chain keeps its three innermost frames, the ones that name the failure site, and sets `truncated` when it dropped the outer ones, so the message of a deeply nested render stays at three frames. The node's full markup is available on `.html` when you ask for it and is not in the message; the open tag in the message still carries the node's attributes, including any value an earlier directive set on it.

## The styling model

`ful.css` is self-contained: no css framework, no icon font, no javascript.

Everything it ships is inside a cascade layer, and the order is declared first in the file:

```css
@layer ful.theme, ful.components, ful.hidden;
```

The consequence is the whole override contract: **any rule your page writes outside a layer beats all of ful's, whatever it selects.** A bare `ful-badge { padding: 0 }` wins over the library's `ful-control > ful-badge` although its selector is less specific. A page that layers its own styles decides instead by declaring its layer after ful's.

Styles hook **structural tags** such as `ful-control-group`, `ful-affix` and `ful-field-error`, rather than class names, so a component that renders the same structure is themed for free. They also hook one custom state: the base marks an element `rendered` when its render completes, and the stylesheet keeps an element invisible until then, so nothing flashes unstyled and nothing appears empty. Colours, spacing and density come from `--ful-*` custom properties, with `light-dark()` handling the dark scheme.

## Design choices and what they mean for you

| choice | why | what it means |
|---|---|---|
| light DOM, no shadow root | styling, form participation and accessibility all work without piercing anything | your css reaches everything; fml manages slotting itself |
| upgrade after parsing | a component's children are its input | nothing renders synchronously on construction; wait with `ftl:ready` or `Rendering.waitFor` |
| two attribute tiers | most attributes describe how a thing is built, not what it holds | writing a configuration attribute after the upgrade does nothing, on purpose |
| the host is the form citizen | a field must submit exactly once | inner controls carry `form=""`; address them with `input-*` |
| claims are the author's alone | to match native `disabled` semantics exactly | the property reflects your claim; ask `matches(':disabled')` for the effective state |
| `null` is the empty value | one answer to "nothing here", across every field | never test for `undefined` |
| problems carry a `context` | server errors belong next to the field that caused them | your endpoint's error shape decides how good your form's errors look |
| everything ships in a cascade layer | a consumer must be able to override without matching ful's selectors | your unlayered rules always win |
| expressions are not a sandbox | they are program text, like a script tag | never build an expression out of untrusted data |

## Where to go next

- [Templates](03-Templates) and [Expressions](04-Expressions): the rendering surface in full.
- [Web components](05-Web-components): `ParsedElement`, the registry, the lifecycle in detail.
- [ful fields](09-Ful-fields): the protocols every field shares.
- [Http client](07-Httpc): the request builder, the interceptors, the `problems` contract.
- [Theming](20-Theming): the tokens, the structural hooks, the icons.
- [Extending elements](21-Extending-elements) and [Extending fields](22-Extending-fields): building your own.
