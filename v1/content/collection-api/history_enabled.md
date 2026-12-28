---
title: "history_enabled"
weight: 268
---

Determines if [commit](../../collection-api/commit) history is enabled for the current scope or a specified target scope.

* **Without arguments:** Checks whether commit history is enabled for the current scope. This is allowed in a [collection](../../overview/collections) scope or the `@thingsdb` scope, but **cannot** be used in a `@node` scope as commit history cannot be enabled for a node scope.
* **With one argument (`scope`):** Allowed **only** in the `@thingsdb` scope. Checks whether commit history is enabled for the given scope.

Checking if commit history is enabled requires at least `QUERY` [privileges](../../thingsdb-api/grant#permissions) for the target scope (viewing the actual history via [`history()`](../../thingsdb-api/history) requires `CHANGE` privileges as well).

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
history_enabled: |scope?: str| -> (bool)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
scope | str (optional) | Target [scope](../../overview/scopes) name (e.g. `'//stuff'`, `'@collection:stuff'`, or `'/thingsdb'`). Only allowed when called in the `@thingsdb` scope.

### Return value

Returns `true` if commit history is enabled for the scope and otherwise `false`.

### Example

> This code shows an example use case of ***history_enabled()*** in the current scope:

```thingsdb,json_response
history_enabled();
```

> Return value in JSON format

```json
false
```

> This code shows an example use case of ***history_enabled()*** in the `@thingsdb` scope:

```thingsdb,json_response,@t
// Enable commit history on the //stuff collection
set_history('//stuff', true);

[
    history_enabled('//stuff'),
    history_enabled('/thingsdb'),
];
```

> Return value in JSON format

```json
[
    true,
    false
]
```