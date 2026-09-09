# Disclosures, toasts and navigation

The overlay and flow components: tooltips, dialogs and drawers on the native popover and dialog platforms, transient toasts, and the navigation family — tabs, accordion, wizard. They follow the [core conventions](08-Ful-Core-concepts): chrome that matches the rendered structure, `--ful-*` theming, localized strings, and subclasses that keep the look.

## Async sections

Every content surface here can deliver itself: entering a tab panel, entering a wizard section, opening a dialog or a drawer fires the `section:requested` family **on the component** (bubbling, so a page-level catch-all also works). The event's target is the component: its local name tells the family, and `e.target === e.currentTarget` tells a host's own sections from a nested component's.

- `section:requested` — the generic type, always
- `section:requested:#1` — the zero-based index type, panels and sections (`#` marking the positional door, never confusable with a name)
- `section:requested:dettagli` — the name type, when a wizard section carries `data-step` (dialogs and drawers have one body and no names: the generic type alone)

```js
ful.AsyncEvents.asyncOn(wizard, 'section:requested:dettagli', async (e) => {
    if (!e.detail.first) {
        return;                                       // first entry only: refresh() re-fires
    }
    const html = await httpc.get(`/steps/${e.detail.name}`).fetchHtml();
    e.detail.section.prepend(...html.body.childNodes); // the delivery is yours
});
```

- `detail` is `{ name, section, index, first }`; answer a section through **one door** — generic, index or name — a listener registered twice loads it twice
- the component awaits the union of the answers: a loading ring covers the wait (a frame late, so answers that never pend never flash), a failed delivery paints the section's problems and — where a caller exists — rejects (`wizard.move()` does, tab and disclosure opens have none and let the chrome report), and a delivery superseded by a newer activation of the same section owns nothing
- nobody listening is a plain activation at zero cost: server-rendered sections never know the door exists, and an unanswered activation does not even spend `detail.first` — a listener attached later still sees the section's first answered entry
- `refresh()` re-fires explicitly (`detail.first` false from then on): wizard and tabs by name, index or section, dialog and drawer argument-less; its failures paint the problems and swallow — `move()` and `update()` stay the rejecting doors

## ful-tooltip

An info affordance inline with a label — most often through a field's `info` slot, where it rides the label's line:

```html
<ful-input name="vat">
    VAT number
    <ful-tooltip slot="info">the Italian VAT identifier: eleven digits, IT-prefixed.</ful-tooltip>
</ful-input>
```

- a themed icon button toggles a native popover carrying the slotted explanation: the platform gives light dismiss and Escape, the wiring announces state through `aria-expanded`
- `placement` picks the side — `bottom` (default), `top`, `left`, `right` — the note anchoring to its trigger through css anchor positioning
- styling hooks: the `ful-note` style-only tag (or its `.ful-note` class) for the bubble, the `ful-tip` class on any trigger — or nothing at all, the chrome also matching the button that precedes a note

## ful-dialog

A centered modal carrying a question: header, body, footer.

```html
<ful-dialog id="confirm" header="Publish the ledger?">
    Once published, the entries are immutable.
    <template slot="buttons">
        <button type="button" data-result="published">Publish</button>
        <button type="button" data-result="cancelled">Cancel</button>
    </template>
</ful-dialog>
```

- `ask()` (and `open()`) are promise doors resolving with the `data-result` of the button that closed the dialog — `null` on Escape; without a `buttons` slot a localized acknowledge button shows
- any element carrying `dialog-target="confirm"` opens it, clones included; the `close` event answers with the same result
- a dialog leaving the document while open answers its waiters with `null` instead of hanging them
- opening fires `section:requested` on the body ([async sections](#async-sections)): answer it and the content arrives under the loading ring, every open asking again with `detail.first` false after the first

## ful-drawer

The same dialog platform as a side panel: a header with title and close button, and a body that opens in a loading state.

```js
const content = await drawer.update('The counterpart', async () => {
    const response = await http.request('GET', '/counterparts/42').fetchJson();
    return renderCounterpart(response);          // any node
});
// update resolves with the content section, ready for wiring
```

- `update(title, callback)` claims the opening: overlapping updates race nothing — a superseded delivery paints nothing, a superseded rejection travels to its caller but owns no drawer; rejections render their problems' reasons in the alert section
- a declarative open (`dialog-target`, or `open()`) fires `section:requested` on the content section ([async sections](#async-sections)); `update()` owns its own open-answer-deliver cycle and fires nothing
- `placement` picks the side (`end` default, `start` its mirror); the slide follows the writing direction
- `dialog-target` opens it like a dialog; a `close` event answers the close button and Escape
- the drawer's width is `--ful-drawer-width` (the dialog's `--ful-dialog-width`), the scrim `--ful-backdrop-color`

## ful-toasts

One transient feedback region per page. `show()` stacks a toast that retires on its own timer or its dismiss button:

```js
document.querySelector('ful-toasts').show('Saved.', { severity: 'success' });
// from anywhere, without a reference:
document.dispatchEvent(new CustomEvent('show-toast', { detail: { message: 'Saved.', severity: 'success' } }));
```

- `severity` picks the theme and the announcement: `info` (default), `success`, `warning`, `error` — the error one announced as an `alert`, the others as polite status
- a `Failure` message shows its problems' reasons; `timeout` (attribute, per-toast option, five seconds default) sets the timer; the region announces itself through a localized label
- the `show-toast` door is wired once per document and forwarded to every live region — a second region shows each toast once, a removed one stops answering
- the toast item is the `ful-toast` style-only tag; whoever hosts toasts is the region; the width is `--ful-toasts-max-width`

## ful-tabs

The tab pattern over declared structure: `<tab>` elements in the `tabs` slot pairing with the slotless panels in order.

```html
<ful-tabs active="0">
    <template slot="tabs"><tab>Shipping</tab><tab>Invoices</tab></template>
    <section>…</section>
    <section>…</section>
</ful-tabs>
```

- real buttons with roving tabindex and automatic activation: arrows wrap, `Home`/`End` jump; the visible panel joins the tab order right after its tab, hidden ones stay out
- the `active` claim (attribute, property, click, key) picks the panel — reflected, clamped, each move answering with a `change` event (`detail.active`, `detail.previous`); an author-named panel keeps its id, the tab adopting it
- entering a panel fires `section:requested` on it ([async sections](#async-sections)): the generic type and its `#index`, panels being nameless — `refresh(index | panel)` re-fires
- the chrome anchors on the `ful-tablist` style-only tag: subclasses and foreign markup built from it keep the look

## ful-accordion

Chrome over the native `details`/`summary` platform — semantics, keyboard and toggling included, the summary's chevron rotating on open.

```html
<ful-accordion exclusive>
    <details><summary>What is covered</summary><p>…</p></details>
    <details><summary>What is not</summary><p>…</p></details>
</ful-accordion>
```

- the `exclusive` claim (attribute or property, live) names the group the platform's own way: opening one panel closes the others
- the card rings when its summary holds the focus; the group is the `ful-accordion-group` style-only tag

## ful-wizard

A progress of steps over one-of-N sections — the shape the applications run, where each step's buttons submit its form and the response says where to go.

```html
<ful-wizard>
    <template slot="steps"><step>Verify</step><step>Edit</step><step>Confirm</step></template>
    <section data-step="verify">…</section>
    <section data-step="edit">…</section>
    <section data-step="confirm">…</section>
</ful-wizard>
```

- the current step is the `aria-current="step"` claim, carried in lockstep by the step and its section: which section shows follows the claim alone, done steps carrying the accent, future ones staying muted but legible; a section already carrying the claim keeps it (server-rendered state wins)
- `next()` / `prev()` walk clamped at the ends, `move(name)` answers a `data-step`; each landing moves the focus to the section that just became current — the control that moved it left the document with its own — and answers with a `change` event (`detail.index`, `detail.step`)
- entering a step fires `section:requested` on its section ([async sections](#async-sections)): generic, `#index` and its `data-step` name; the moves resolve when the entered section is painted and reject when its delivery fails, so `submit:success → await move(response.next)` sequences honestly
- the progress chrome shows the current step alone by default — a counter or any dressing is the page's own, an attribute its css reads being the simplest hook — and `progress` picks another shape over the same claims: `timeline` (the full done/current/future timeline), `dots`, `none`; the moves, the focus and the `change` events are identical in every shape
- the progress announces itself through the localized `wizard.progress`; the chrome anchors on the `ful-steps` style-only tag

### The form-driven step

The pattern the wizards in the wild run: each step hosts a `ful-form`, failures pin to their own step, successes move where the response says.

```js
for (const form of wizard.querySelectorAll('ful-form')) {
    form.addEventListener('submit:success', (e) => wizard.move(e.detail.response.next));
}
```

- a rejected submit pins its `FIELD_ERROR`s to the step's fields and nothing moves — the wizard's job on failure is to do nothing, which is the default
- a `Back` button inside a `ful-form` must be `type="button"`, or it submits; one form per section keeps everything scoped
- Enter submits the step's form through the field base's requestSubmit — Continue-by-Enter works per step for free
