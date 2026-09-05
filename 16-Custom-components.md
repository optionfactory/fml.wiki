# Building ful components

ful is not a closed set: `ful.Input`, `ftl.ParsedElement` and the structural tags are the kit the built-ins are made of, and your components can join them on the same registry. Two recipes, by ambition.

## Recipe A: extend ful.Input

When your field is "an input, but with a twist", extend `ful.Input` — label, slots, protocols, Enter-submits, masking plumbing all arrive. This is exactly how `ful-input-file`, `ful-input-local-date` and the filters are built (input.mjs is the reference implementation).

```js
class InputMonth extends ful.Input {
    static observed = ['value', 'readonly:presence', 'required:presence', 'placeholder', 'min', 'max'];

    render(c) {
        // 1. let the base render its template and wire the inner control
        super.render({ ...c, skipObservedSetup: true });
        // 2. apply your own attributes (including the inherited ones you declared)
        this.min = c.observed.min;
        this.max = c.observed.max;
        this.disabled = c.disabled;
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

`skipObservedSetup` is the seam: the base class skips its own attribute application, the subclass owns the list — that is the whole subclassing contract. The `type` attribute passes straight to the inner control (`<ful-input type="url">` needs no subclass at all); subclass when you add attributes, normalize values, or wrap a different inner control.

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

A form field needs the full convention set (the checklist below); the skeleton, distilled from `ful.Input`:

```js
class Rating extends ftl.ParsedElement {
    static observed = ['value:number', 'readonly:presence', 'required:presence'];
    static slots = true;
    static template = `… <ful-control-group>…your controls…</ful-control-group> <ful-field-error></ful-field-error>`;
    static formAssociated = true;
    constructor() {
        super();
        this.internals = this.attachInternals();
        this.internals.role = 'presentation';
    }
    async render({ slots, observed, disabled }) {
        const fragment = this.template().withOverlay({ slots }).render();
        this.#control = fragment.querySelector('…');
        // your wiring: listeners, forwarding, aria
        this.replaceChildren(fragment);
        this.disabled = disabled; this.readonly = observed.readonly; /* … */
    }
    // value, change, validity — see the checklist
}
```

## The conventions checklist

Every ful field keeps these promises; run down the list when building yours:

| Convention | How |
|---|---|
| form participation | `static formAssociated = true`, `attachInternals()`, `internals.role = 'presentation'`; the inner control carries `form=""` so the host is the only form citizen |
| label | the `default` slot rendered as a real `<label>` (or `<legend>`) wired through `ariaLabelledByElements` |
| slots | `default`, `info`, `before`/`after` (raw), `ibefore`/`iafter` (inside `ful-affix`) |
| addressing | `Attributes.forward('input-', this, innerControl)` — authors tune the inner control without knowing it |
| `value` | a plain property; `null` for empty; forms extract it, `values =` assignments reach it |
| `change` | stop the inner control's native change, dispatch `new CustomEvent('change', { bubbles: true, detail: { value } })` from the host |
| validation | `required` → `aria-required` on the inner control; `setCustomValidity(msg)` → `internals.setValidity({ customError: true }, ' ')` plus the message into `ful-field-error`; falsy clears both |
| `disabled` | the claim protocol: the attribute is the author's alone; the setter mirrors it onto the host and the inner control, fieldset ancestry is the platform's |
| `readonly` | inner `readOnly` (or `inert` for a group), host attribute reflected through `reflect()` |
| reset | `formResetCallback()` restores the markup `value` |
| focus | `focus(options)` forwards to the inner control |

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
