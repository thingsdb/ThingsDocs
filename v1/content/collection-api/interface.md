---
title: "interface"
weight: 271
---

Returns a type-hinting interface descriptor for a single ThingsDB function, method, or procedure (such as `str.lower`, `set_type`, a method or a procedure name).

{{% notice info %}}
`interface()` is intended for tooling, editors, and static analyzers (such as **ThingsCode** and **tilint**) to inspect signatures and type hints. Use [interfaces()](../interfaces) when you need a full scope or schema snapshot.
{{% /notice %}}

### Function

`interface(interface)`

### Arguments

Argument | Type | Description
-------- | ---- | -----------
interface | str | Name of the interface to inspect (for example, `'str.lower'`, `'set_type'`, or a procedure name).

### Return value

Returns an `mpdata` descriptor describing the requested interface. Boolean fields (`optional`, `variadic`, `wse`) are only included when `true`:

```text
mpdata<{
    kind: str,
    name: str,
    owner?: str,
    params: [{
        name: str,
        type: str,
        optional?: bool,
        variadic?: bool
    }],
    returns: str,
    wse?: bool
}>
```

### Example

> This code shows how to use ***interface()***:

```thingsdb,json_response
interface('str.lower');
```

> Return value in JSON format

```json
{
  "kind": "method",
  "name": "lower",
  "owner": "str",
  "params": [],
  "returns": "str"
}
```