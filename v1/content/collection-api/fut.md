---
title: "fut"
weight: 263
---

Schedules a [future](../../data-types/future) from a `closure` and an optional `list` of arguments. ThingsDB handles the deferred execution internally, making `fut()` ideal for splitting queries so a change is only opened when needed.

{{% notice info %}}
Modules no longer need to be routed through [future()](../future); call modules directly using their module name.
{{% /notice %}}

Like [future()](../future), a `fut()` callback gets its own *change-Id* when a mutation is required, and `fut()` itself does *not* generate a [change](../../overview/changes). It is also *not* possible to store a future in a `thing`, `dict`, `list`, or `tuple` (attempting to do so raises a [type_err](../../errors/type_err)).

### Function

```thingsdb
fut: |callback: closure, args?: list| -> (future)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
callback | closure (required) | Closure to execute asynchronously.
args | list (optional) | Arguments passed to `callback`.

### Return value

Returns a [future](../../data-types/future).

### Examples

> Split a query so a change is only created when a condition holds:

```thingsdb,should_pass
x = 42;

if (x > 10) fut(|val: int| {
    .x = val;
}, [x]);
```
