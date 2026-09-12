# Expressions

Expressions are the small language inside `{{ }}` and `data-tpl-*="..."`. They are parsed by a PEG grammar and interpreted over the data stack: no `eval`, no `new Function`. The callable functions are the methods on your data (`obj.method()`) and the functions you register as modules. Nothing else is reachable.

## Identifiers and navigation

```js
data = {
    parent: { nested: { text: "I'm the nested obj", empty: null } },
    today: 'tue',
    carToPick: { mon: 'Ferrari', tue: 'Lambo', wed: 'Porsche' },
}
```

| Expression | Result |
|---|---|
| `parent.nested.text` | `"I'm the nested obj"` |
| `parent.empty?.text` | `undefined` (null-safe chain) |
| `carToPick[today]` | `"Lambo"` (computed access) |
| `self` | the current context (top of the data stack) |

Plain identifiers resolve by scanning the data stack top-down: the most recently pushed overlay containing the property wins. An identifier is taken whole: `nullable`, `falseFlag` or `truex` are plain names, the keywords counting only as exact words, so a data field may carry any name. `self` is exactly the top overlay, so inside `data-tpl-each="items"` with no var, `{{ self }}` is the current item.

## Operators

| Category | Syntax |
|---|---|
| literals | numbers `3` `3.1`, strings `'a'` `"a"`, template strings `` `a{var}b` ``, booleans, `null`, `undefined`, dict `{"a": 1}`, array `[1, 2, 3]` |
| member | `a.b`, `a?.b`, `a[b]`, `a?.[b]` |
| call | `a.toLowerCase()`, `a.toLowerCase?.()` |
| logical | `!a`, `a && b`, `a \|\| b`, `a ?? b` |
| equality | `a == b`, `a != b` |
| relational | `a < b`, `a > b`, `a <= b`, `a >= b` |
| ternary | `a ? b : c` |
| elvis | `a ?: b`, which is `a` if truthy and `b` otherwise |
| grouping | `(a \|\| b) && c` |

The elvis operator is the short "or default": `title ?: 'untitled'`. Template strings interpolate with `{name}` and skip `null`/`undefined` parts (they also serve as dict keys, evaluated: `{`{k}`: 1}` builds a `k`-named entry):

```html
<p>{{ `{user.first} {user.last}` }}</p>
```

Method calls run on the resolved value with optional chaining:

```html
<p>{{ parent.nested.fruits.join(', ') }}</p>
```

## Module functions

Functions you cannot reach through the data are registered as modules and called as `#module:name(...)`:

```js
ftl.registry.defineModule('math', {
    sum: (...addends) => addends.reduce((a, b) => a + b, 0),
});
```
```html
<p>{{ #math:sum(1, 5, 3, 65) }}</p>   <!-- 74 -->
```

A bare `#name(...)` resolves against the whole modules object. Module functions are plain javascript functions: whatever they return is the expression's value, and they run with a proxy over the data stack as `this`, which is how `Localization` reads the active messages.

## Where expressions run

- `data-tpl-*="expr"`: the whole attribute value is one expression.
- `{{ expr }}` inside text, in `MODE_TEMPLATED`: text and expressions can mix, with the three interpolation forms (`{{ }}`, `{{{ }}}`, `{{{{ }}}}`).
- `Template.evaluate(expression, mode?, ...extraData)`, minding that the optional mode argument comes before the data. An `ExpressionEvaluator` gives the same language from javascript, for instance inside a component:

```js
const value = this.template().evaluate('config.fields.length');
const evaluator = ftl.registry.evaluator();   // registry modules + data, ready to evaluate
```

`ftl.Expressions.parse` caches ASTs (bounded FIFO), so repeated evaluation of the same expression is cheap.
