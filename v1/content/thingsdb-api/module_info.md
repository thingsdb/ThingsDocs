---
title: "module_info"
weight: 413
---

Returns information about a specific module.

Value | Description
------- | -----------
`conf` | Configuration for the module. *(Only visible when the user has `CHANGE` privileges in the `@thingsdb` scope)*
`created_at` | [Time Stamp](https://wikipedia.org/wiki/Unix_time) when the module was created.
`file` | Module file name.
`name` | Name of the module.
`restarts` | Number of time the module is restarted. Manual restarts are excluded and will reset the counter to zero. *(Only visible in a `@node` scope)*
`version` | If available, the version string of the module.
`doc` | If available, documentation or a documentation link.
`schema` | Since ThingsDB v1.12.0, the module manifest schema version (`1` or `2`; defaults to `1`).
`scope` | The module can only be used in this scope. When the scope is `nil`, the module can be used in any scope.
`status` | Status of the scope. The status must be `running` before the module can be used.
`tasks` | The number of running tasks (futures) for this module on the current node. When going into *away* mode, open tasks might be cancelled. *(Only visible in a `@node` scope)*

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
module_info: |module: str| -> (mpdata<{
    conf?: any,
    conf_error?: str,
    conf_hint?: thing<{
        default?: any,
        doc?: str,
        hidden?: bool,
        type?: str
    }>,
    created_at: int,
    defaults?: thing<any>,
    doc?: str,
    exposes?: thing<{
        argmap?: list<str>,
        defaults?: thing<any>,
        definition?: str,
        doc?: str,
        with_side_effects?: bool
    }>,
    file?: str,
    github_owner?: str,
    github_ref?: str,
    github_repo?: str,
    github_with_token?: bool,
    name: str,
    restarts?: int,
    schema: int,
    scope: (str | nil),
    status: str,
    tasks?: int,
    ticode?: (thing | nil),
    version?: str
}>)
```

### Arguments

Argument | Type | Description
--------- | ----------- | -----------
module | str/int (required) | Name of the module

### Return value

Returns [mpdata](../../data-types/mpdata) about the module.

### Example

> Returns information about module *DEMO*:

```thingsdb,syntax_only
module_info('DEMO');
```

> Example return value in JSON format

```json
{
    "schema": 1,
    "conf": null,
    "created_at": 1579175900,
    "file": "/usr/lib/thingsdb/modules/demo",
    "name": "DEMO",
    "restarts": 0,
    "scope": null,
    "status": "running",
    "tasks": 0,
}
```
