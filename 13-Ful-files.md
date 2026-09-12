# ful-input-file

A file field with a themed dropzone, an item list, and size/count/type constraints that enforce themselves with localized warnings.

![file inputs: dropzone, affixes, disabled state](images/files.png)

```html
<ful-input-file name="attachments" multiple accept=".pdf,.png" maxfiles="5" maxfilesize="5242880">
    Attachments
    <template slot="info">pdf or png, up to 5 files, 5MiB each</template>
</ful-input-file>
```

## Attributes

| Attribute | Type | Default | Description |
|---|---|---|---|
| `value` | string |  | the file name(s); read-only in effect, since only a falsy assignment clears and filenames cannot select files |
| `accept` | csv |  | the native picker's vocabulary: extensions matched case-insensitively against file names, mime types and `image/*`-style families matched against the file's type |
| `multiple` | presence |  | multiple files |
| `maxfiles` | number |  | inclusive cap on the count |
| `maxfilesize` | number |  | inclusive per-file byte cap |
| `maxtotalsize` | number |  | inclusive byte cap across the selection |
| `itemlist` | presence |  | render the chosen files as a `ful-item-list` |
| `dropzone` | presence |  | render the default dropzone |
| `readonly` / `required` | presence |  | core protocols |
| `placeholder` | string |  | like `ful-input` |

## Slots

`default` (label), `info`, `before`/`after` (inside `ful-affix`), and:

- **`dropzone`**: a fully custom drop area. Slot content replaces the default; the host still receives a `dragover` attribute while a drag hovers, as the styling hook, and drops anywhere on it land in the field.

Without the slot, `dropzone` renders the default: a themed dashed area carrying the localized `files.dropzonelabel`, clicking it opens the native picker.

## Selection and properties

| Member | Description |
|---|---|
| `files` | get/set the `FileList`, the source of truth |
| `file` | the first file, or `null` (setter replaces the whole selection) |
| `value` | the names: an array when `multiple`, else the first name or `null` |
| `totalsize` | sum of the sizes |

```js
input.files;                 // FileList
await form.submit();          // files travel through FormData (multipart), not json:
                              // give the form a loader that submits multipart, or map values yourself
```

## Constraints

On every selection change (picker, drop, programmatic), violations are enforced and reported:

| Violation | Enforcement | Warning key |
|---|---|---|
| extension outside `accept` | offending files dropped | `files.unacceptablefiletype` (`{types}`) |
| one file over `maxfilesize` | offending files dropped | `files.maxfilesizeexceeded` (`{size}`) |
| total over `maxtotalsize` | whole selection cleared | `files.maxtotalsizeexceeded` (`{size}`) |
| count over `maxfiles` | whole selection cleared | `files.maxfilesexceeded` (plural `{count}`) |

Sizes render localized through `#l10n:bytes` (`1,5MiB` in Italian). Warnings appear in `ful-field-warnings` and dismiss themselves; they do not block submission, since the invalid files are already gone. `setCustomValidity` still applies, as on every field.

## Events

`change`, with `{ value }` in its detail, fires on every selection gesture: the native picker, a drop on the dropzone, an item-removal button. Programmatic `files`/`value` assignments and the form's reset stay **silent**, like a native input's: watch the property (or the warnings) for those.
