# ful temporal inputs

The date/time family wraps the native `date`, `time` and `datetime-local` widgets, normalizing their string protocols, and adds two read-only display elements. All inputs are `ful-input`s at heart: same slots, `change` events, `readonly`/`required`, `input-*` forwarding, Enter submits.

![temporal inputs: local date, instant, local time, with affixes and states](images/temporals.png)

## The value protocols

| Element | attribute / property value | widget |
|---|---|---|
| `ful-input-local-date` | `YYYY-MM-DD` | `date` |
| `ful-input-local-time` | `HH:MM` / `HH:MM:SS` | `time` |
| `ful-input-instant` | **UTC ISO-8601** in and out (`2030-12-10T11:12:13.456Z`) | `datetime-local` |

The instant input's value is a UTC ISO-8601 string in and out, while the widget shows the local wall-clock equivalent; assignment and reading do the conversion. Feed it `new Date().toISOString()`-shaped strings, read the same back: no timezone arithmetic on your side.

## ful-input-local-date

| Attribute | Type | Default | Description |
|---|---|---|---|
| `value` | `YYYY-MM-DD` | `null` | |
| `min` / `max` | iso date, `now`, offset |  | see below |
| `step` | number |  | proxied to the widget |
| `readonly` / `required` / `placeholder` | presence / string |  | core protocols |

### Offsets

`min`/`max` accept an absolute `YYYY-MM-DD`, the literal `now`, or `sign + amount + unit` offsets from today:

| Example | Meaning |
|---|---|
| `min="2024-01-01"` | fixed bound |
| `min="now"` | today |
| `min="-18y"` | 18 years ago |
| `max="+2m"` | two months ahead (month arithmetic, clamped: Jan 31 + 1m → Feb 28/29) |
| `min="-5d"` | five days ago |

## ful-input-local-time

Same shape over `HH:MM[:SS]`. Offsets use `h`/`m` units (`min="-30m"`, `max="+8h"`), and resolved bounds are **floored to the step grid** (default step 60s → `HH:MM`), so a `now`-derived bound never invalidates every value.

## ful-input-instant

Same shape, ISO in/out. `min`/`max` take ISO instants (no `now`/offsets). The `change` detail carries the ISO string.

## Display elements

Read-only formatters for when the value is text in a page, not a field:

```html
<p>shipped on <ful-local-date>2030-12-10</ful-local-date>,
   at <ful-instant>2030-12-10T11:12:13.456Z</ful-instant></p>
```

- `ful-local-date`: `YYYY-MM-DD` text content becomes a localized numeric date.
- `ful-instant`: ISO text content becomes a local wall-clock date-time, `hour12: false`.

Both honor a `locale` attribute over the page locale, and show the `default` attribute's text when the content is blank or does not parse as a date.

## Localization

Inputs resolve their rendering locale in order: the page locale (plugin `language`), then the platform default. The native widgets themselves already speak the user's language; what fml localizes is the surrounding chrome (warnings, errors, `#l10n:bytes` sizes). Display elements resolve `locale` attribute → page locale → platform default.
