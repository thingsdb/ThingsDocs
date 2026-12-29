---
title: "modules_info"
weight: 414
---

Returns module information about all modules in ThingsDB.

See the [module_info()](../../thingsdb-api/module_info) function documentation for an example of the exposed module information.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
modules_info: || -> (list<mpdata<{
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
}>>)
```

### Arguments

None

### Return value

List with modules [mpdata](../../data-types/mpdata) about all modules in ThingsDB.
