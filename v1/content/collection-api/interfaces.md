---
title: "interfaces"
weight: 272
---

Returns a type-hinting interface snapshot for the current scope, optionally including built-ins, root, types, wrap-only types, enums, procedures, and modules.

{{% notice info %}}
`interfaces()` is intended for tooling, editors, and static analyzers (such as **ThingsCode** and **tilint**) to inspect signatures and type hints. Use [interface()](../interface) when you need a single function, method, or procedure descriptor.
{{% /notice %}}

### Function

`interfaces([options])`

### Arguments

Argument | Type | Description
-------- | ---- | -----------
options | thing (optional) | Optional flags controlling which sections are included in the returned snapshot (see [options](#options)).

### Options

Option | Type | Description
------ | ---- | -----------
`include_builtins` | bool | Include built-in functions, built-in types, and constants.
`include_root` | bool | Include the root descriptor for the current scope.
`include_types` | bool | Include user-defined types, fields, and methods.
`include_wpo_types` | bool | Include wrap-only (`WPO`) types and methods.
`include_wpo_names` | bool | Include wrap-only type names (`list<str>`).
`include_enums` | bool | Include enums, members, and methods.
`include_procedures` | bool | Include procedures and their signatures.
`include_modules` | bool | Include modules and their methods.

### Return value

Returns an `mpdata` descriptor containing scope metadata and any requested sections. Boolean fields (`optional`, `variadic`, `wse`) are only included when `true`:

```text
mpdata<{
    schema: int,
    version: str,
    scope: str,
    root?: {
        kind: str,
        name?: str,
        type?: str,
        keys?: {str: str}
    },
    types?: thing<{
        kind: str,
        name: str,
        fields: {str: str},
        ro_fields?: [str],
        id_field?: str,
        methods: thing<{
            kind: str,
            name: str,
            owner?: str,
            params: [{
                name: str,
                type: str
            }],
            returns: str,
            wse?: bool
        }>
    }>,
    wpo_types?: thing<{
        kind: str,
        name: str,
        fields: {str: str},
        ro_fields?: [str],
        id_field?: str,
        methods: thing<{
            kind: str,
            name: str,
            owner?: str,
            params: [{
                name: str,
                type: str
            }],
            returns: str,
            wse?: bool
        }>
    }>,
    wpo_names?: list<str>,
    enums?: thing<{
        kind: str,
        name: str,
        type: str,
        default: str,
        members: thing<(int | str | bytes | float | thing | typed)>,
        methods: thing<{
            kind: str,
            name: str,
            owner?: str,
            params: [{
                name: str,
                type: str
            }],
            returns: str,
            wse?: bool
        }>
    }>,
    procedures?: thing<{
        kind: str,
        name: str,
        owner?: str,
        params: [{
            name: str,
            type: str
        }],
        returns: str,
        wse?: bool
    }>,
    modules?: thing<{
        kind: str,
        name: str,
        methods: thing<{
            kind: str,
            name: str,
            owner?: str,
            params: [{
                name: str,
                type: str
            }],
            returns: str,
            wse?: bool
        }>
    }>,
    builtins?: {
        types: thing<{
            kind: str,
            name: str,
            methods: thing<{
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
        }>,
        functions: thing<{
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
        }>,
        constants: {str: str}
    }
}>
```

### Example

> This code shows how to use ***interfaces()***:

```thingsdb,should_pass
interfaces({
    include_procedures: true
});
```

> Return value in JSON format

```json
{
  "version": "1.16.0",
  "schema": 1,
  "scope": "//stuff",
  "procedures": {
    "add_one": {
      "kind": "procedure",
      "name": "add_one",
      "params": [
        {
          "name": "x",
          "type": "int"
        }
      ],
      "returns": "int"
    }
  }
}
```