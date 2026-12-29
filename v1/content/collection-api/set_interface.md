---
title: "set_interface"
weight: 362
---

Replaces the interface (type-hinting signature) of an existing procedure, type method, or own enum method without modifying its implementation body.

{{% notice info %}}
`set_interface()` is intended for tooling, editors, and static analyzers (such as **ThingsCode** and **tilint**) to attach or update signatures on existing procedures and methods. Built-in functions, built-in types, and built-in methods are not supported.
{{% /notice %}}

This function generates a [change](../../overview/changes) and requires a call to [commit()](../commit) if [commit history](../../thingsdb-api/set_history) is enabled for the scope.

### Function

```thingsdb
set_interface: |interface: str, signature: str| -> (nil)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
interface | str | Name of the target to update: a procedure name (`'my_proc'`), a type method (`'Type.method'`), or an enum method (`'Enum.method'`).
signature | str | Interface signature string (for example, `'|name: str| -> (str)'`).

### Return value

The value `nil`.

### Examples

> Update a procedure's interface:

```thingsdb,json_response
// Suppose a procedure greet
new_procedure('greet', |name| `Hi {name}!`);

// Update it's signature
set_interface('greet', '|name: str| -> (str)');
```

> Return value in JSON format

```json
null
```

> Update a type method or enum method interface:

```thingsdb,syntax_only
set_interface('Person.label', '|this: Person| -> (str)');
set_interface('Color.tag', '|m: Color| -> (str)');
```