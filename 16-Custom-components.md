# Building ful components

ful is not a closed set: `ful.Field`, `ful.Input`, `ftl.ParsedElement` and the structural tags are the kit the built-ins are made of, and your components can join them on the same registry. Two recipes, by ambition.

## Recipe A: extend ful.Input

When your field is "an input, but with a twist", extend `ful.Input` — label, slots, protocols, Enter-submits, masking plumbing all arrive. This is exactly how `ful-input-file` and the filters are built; the temporals take the other path, plain `super.render(conf)`, letting the base apply the shared attributes while they layer `min`/`max`/`step` on top (input.mjs is the reference implementation).

```js
class InputMonth extends ful.Input {
    static observed = ['value', 'readonly:presence', 'required:presence', 'placeholder', 'min', 'max'];

    _type() {
        return 'month';               // the inner control's type
    }

    render(c) {
        // 1. let the base render its template and wire the inner control
        super.render({ ...c, skipObservedSetup: true });
        // 2. apply your own attributes (including the inherited ones you declared)
        this.min = c.observed.min;
        this.max = c.observed.max;
        this.disabled = c.observed.disabled;
        this.readonly = c.observed.readonly;
        this.required = c.observed.required;
        this.value = c.observed.value;
    }
}

ftl.registry
    .plugin(new ful.Plugin())
    .defineElement('ful-input-month', InputMonth)
    .configure();
```

`skipObservedSetup` is the seam: the base class skips its own attribute application, the subclass owns the list. Going without it (temporals-style) leaves the shared attributes to the base — both are supported, pick by how much of the list you replace. The `type` attribute passes straight to the inner control (`<ful-input type="url">` needs no subclass at all); subclass when you add attributes, normalize values, or wrap a different inner control.

For a value normalizing field, override the `value` getter/setter pair — everything (form extraction, `change` details, `values` mutation) goes through it.

## Recipe B: from scratch

A `ftl.ParsedElement` following the ful conventions — this one is a display component:

```js
class CheckoutSummary extends ftl.ParsedElement {
    static slots = true;
    static template = `
        <label>{{{{ slots.default }}}}</label>
        <ful-control-group>
            <ful-control><output>{{ #l10n:t('checkout.items', { 'count': 3 }) }}</output></ful-control>
            <ful-affix>{{ #l10n:number(42.5, { 'style': 'currency', 'currency': 'EUR' }) }}</ful-affix>
        </ful-control-group>
    `;
    async render(c) {
        this.template().withOverlay(c).renderTo(this);
    }
}
```

A form field extends `ful.Field` instead: the base carries the whole form plumbing — form association, the validity protocol over the `ful-field-error` live region, focus delegation, the label/aria chrome, Enter submission, and the `disabled`/`readonly`/`required` claim protocols — and the field owns its template and its value semantics:

```js
class Rating extends ful.Field {
    static observed = ['value:number', 'readonly:presence', 'required:presence'];
    static slots = true;
    static template = `… <ful-control-group>…your controls…</ful-control-group> <ful-field-error></ful-field-error>`;
    #control;
    async render({ slots, observed }) {
        const fragment = this.template().withOverlay({ slots }).render();
        this.#control = fragment.querySelector('…');
        // hand the control and the error region to the base, then the label:
        // the click, aria-name and aria-description wiring is the base's
        this._adopt(this.#control, fragment.querySelector('ful-field-error'));
        this._wireLabel(fragment.querySelector('label'));
        // your wiring: listeners, `Attributes.forward('input-', this, this.#control)`
        this.replaceChildren(fragment);
        this.disabled = observed.disabled;
        this.value = observed.value;
    }
    // value semantics and the change event are yours; everything else is inherited
}
```

A field whose label click does more than focus (like `ful-checkbox`, which toggles) wires the aria pair alone through `_wireA11y(label)` and keeps its own listener. `readonly` reaches the control's native `readOnly` through the base; a field whose chrome must freeze too (popovers, buttons, label clicks) overrides both accessors and inerts its container. Building on plain `ftl.ParsedElement` is still possible — you would re-implement the checklist below by hand, which is what `Field` is for.

## The conventions checklist

Every ful field keeps these promises; extending `ful.Field` meets most of them for free, the checklist stays the contract however you meet it:

| Convention | How |
|---|---|
| form participation | `ful.Field` attaches the internals and sets the role; the inner control carries `form=""` so the host is the only form citizen |
| label | the `default` slot rendered as a real `<label>` (or `<legend>`) wired through `ariaLabelledByElements` — `_wireLabel` on `Field` |
| slots | `default`, `info`, `before`/`after` (inside `ful-affix`) |
| addressing | `Attributes.forward('input-', this, innerControl)` — authors tune the inner control without knowing it |
| `value` | a plain property; `null` for empty; forms extract it, `values =` assignments reach it |
| `change` | stop the inner control's native change, announce through `_notifyChange()` on `Field` (bubbling, not cancelable, `{ value }` in the detail; a field announcing something other than its own `value`, as the select's labeled selection, passes it explicitly) |
| validation | `required` → `aria-required` on the inner control; `setCustomValidity(msg, context?)` → `internals.setValidity({ customError: true }, ' ')` plus the message into `ful-field-error`; falsy clears both — all inherited from `Field`. A composite field owning a whole subtree may override it: the error mapping hands it the remaining path below its name (`''` when exact) to route the problem internally |
| `disabled` | the claim protocol: the attribute is the author's alone; the setter mirrors it onto the host and the inner control, fieldset ancestry is the platform's — inherited from `Field`, the subclass setter calls `super` then mirrors |
| `readonly` | inner `readOnly` (or `inert` for a group), host attribute reflected through `reflect()` — the base default or an inert override |
| reset | `formResetCallback()` restores the markup `value` |
| gesture guards | chrome (badges, dropzones, menus, labels) is not a form control: its handlers ask `_interactive()` on `Field`, which checks the effective disabled state (`matches(':disabled')`, fieldset ancestry included) and the readonly claim |
| focus | `focus(options)` forwards to the inner control — inherited from `Field` |

The details of each protocol are in [core concepts](08-Ful-Core-concepts); the `ParsedElement` machinery (observed attributes, mappers, templates, lifecycle) in [web components](04-Web-Components).

## Styling your component

Reuse the structural tags in your template — `ful-control-group`, `ful-affix`, `ful-field-error`, `ful-icon` — and your component is themed, focused, disabled and dark-moded by the shared tokens with zero css of yours. When you do write css: build on the `--ful-*` tokens (never literal colors), namespace your own custom properties under `--ful-<yourcomponent>-*`, and mark internal parts with `data-ref` attributes. The full system is in [theming](15-Theming).

## Registering

Define your elements on the same registry as the plugin, before `configure()` — one queue, one `ftl:ready`:

```js
ftl.registry
    .plugin(new ful.Plugin({ language: 'it' }))
    .defineElement('ful-input-month', InputMonth)
    .defineElement('rating', Rating)
    .configure();
```

Your component's messages join the same way, through the plugin's `translations` overlay — see [localization](05-Localization).
