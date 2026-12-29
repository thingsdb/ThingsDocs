---
title: "mod_procedure"
weight: 439
---

Changes the closure for an existing procedure. This function also updates the `created_at` time as if it is a new procedure.

This function generates a [change](../../overview/changes) and requires a call to [commit()](../../collection-api/commit) if [commit history](../../thingsdb-api/set_history) is enabled for the scope.

### Function

```thingsdb
mod_procedure: |procedure: str, closure: closure| -> (nil)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
`procedure` | str (required) | Name of the procedure to modify.
`closure` | closure (required) | Closure which will be attached to the procedure.

### Return value

The value `nil`. A [lookup_err()](../../errors/lookup_err) is raised if the procedure does not exist.

### Example

> Create and modify a procedure `add_one`:

```thingsdb,json_response
// Create a new procedure `add_one`
new_procedure('add_one', |x| {
    x + 1;
});

// Modify the procedure to add a doc string
mod_procedure('add_one', |x| {
    "Adds one to a given value";
    x + 1;
});
```

> Return value in JSON format

```json
null
```
