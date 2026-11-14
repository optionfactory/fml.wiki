# client-errors

One script tag that posts every uncaught error and unhandled promise rejection on the page to an endpoint of yours. It is the fourth library in the package and the only one that depends on nothing: not ftl, not httpc, not ful. It is a hundred-odd lines of plain script with no imports and no module graph, so it can be the **first** tag in `<head>` and catch failures that happen before anything else loads.

There is deliberately **no module build of it**. A module script is deferred by the platform, so it would start listening after the document had parsed, which is exactly the window this script exists to cover. A page that loads the rest of fml as modules still loads this one as a plain blocking script.

```html
<script
    src="https://cdn.jsdelivr.net/npm/@optionfactory/fml@{VERSION}/dist/client-errors.iife.min.js"
    data-report-client-errors-uri="/api/client-errors"
    integrity="{INTEGRITY}"
    crossorigin="anonymous"
    referrerpolicy="no-referrer"></script>
```

That attribute is the whole configuration. The script finds it by querying for `script[data-report-client-errors-uri]`, so it does not have to be on the script's own tag, though keeping it there is the obvious place. Without it, or with it empty, nothing is sent and the console says so once.

## What it listens to

```js
window.addEventListener('error', report);
window.addEventListener('unhandledrejection', report);
```

Both, at the window, for the life of the page. There is no opt-out, no sampling and no queue: each event is one POST.

## What it sends

One `POST` per event, `application/json`, to your uri:

```json
{
    "page": "https://app.example.com/ledger/42",
    "filename": "https://app.example.com/static/app.js",
    "line": 12,
    "col": 5,
    "message": "could not load the ledger\nCaused by: the endpoint returned 500",
    "stack": ["Error: could not load the ledger", "    at load (app.js:12:5)"]
}
```

| field | source |
|---|---|
| `page` | `window.location.href`, or the string `"unknown"` |
| `filename` / `line` / `col` | the `ErrorEvent`'s own. **Absent for a rejection**, which carries no position |
| `message` | the `cause` chain, joined (below). For a thrown error the first line is the `ErrorEvent`'s own message, which carries the browser's prefix (`Uncaught Error: could not load the ledger` on Chromium); a rejection's starts at the error's message, which for a reason that carries none (a rejected string or number) is the reason itself |
| `stack` | the thrown error's `stack`, split on newlines. Absent when there is none |

Every field except `page` can be missing, so treat them all as optional on the server.

### The message is the whole cause chain

A thrown error carries its context on `cause`, and neither the message nor the stack includes it. Reporting only the outermost message tells you where a failure surfaced and never what caused it, so the chain is walked and joined, on both events the reporter hears, the thrown error and the rejection:

```
could not load the ledger
Caused by: the endpoint returned 500
Caused by: Unexpected end of JSON input
```

The walk stops at six links, at the first error with no message, and at a cycle. An ftl `RenderError` that dropped its outer frames sets `truncated`, and the report appends a final `Caused by: … outer frames omitted` so the elision is visible in the report rather than silent.

This is what makes the reporter worth having in front of ftl and httpc: a render failure arrives naming the directive, the expression and the node at each nesting level, and an `HttpClientError` arrives with the transport failure under it.

### Request shape

| option | value | why |
|---|---|---|
| `mode` / `credentials` | `same-origin` | the endpoint is yours; a cross-origin report is not attempted |
| `keepalive` | `true` when the body fits the 64KiB keepalive quota | a report started during unload still goes out; a larger one is sent without `keepalive`, since `fetch` refuses a keepalive body over the quota |
| `cache: 'no-cache'` |  | reports are never served from cache |
| `redirect: 'error'` |  | a redirected report fails rather than posting the body somewhere else |
| `referrerPolicy` | `no-referrer-when-downgrade` | the full page url is sent as the referrer; for a same-origin post the platform default, `strict-origin-when-cross-origin`, sends the same |

If `meta[name="_csrf_header"]` and `meta[name="_csrf"]` are **both** present, the token is sent under the named header. A half-configured pair is ignored rather than sending the literal string `undefined`, which would fail the server's check on every report.

## It never reports itself

Two guards, both deliberate:

- the `fetch` rejection is swallowed. An unreachable endpoint would otherwise surface as an unhandled rejection, which calls this handler again, which posts again.
- a throw while building or sending the report is caught and dropped, for the same reason.

The cost is that a broken reporting endpoint is silent. That is the right trade: a reporter that can add load to a failing server is worse than one that misses reports while it is failing.

## The endpoint

Anything that accepts the json above. The two things worth doing on your side:

- **treat every field as optional**: a rejection has no `filename`, and an error without a thrown object has no `stack`.
- **rate-limit by `page` plus `message`.** A loop that throws every frame posts every frame, and the script does no deduplication of its own.

## With the rest of fml

It stands alone, so nothing has to be loaded for it to work, and nothing has to be configured for the rest of fml to reach it. ftl deliberately attaches no handler to a failing upgrade, and `ful-table` rethrows a load failure after painting its error row, precisely so that failures reach the platform's `error` event, which is where this script is listening.
