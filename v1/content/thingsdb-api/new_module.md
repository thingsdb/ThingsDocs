---
title: "new_module"
weight: 407
---

Register a new module for ThingsDB.

After a module is registered, a [future()](../../data-types/future/#modules) is required to use the new module.

Modules might need configuration; use [set_module_conf(..)](../set_module_conf) to apply the configuration.

{{% notice note %}}
Prior to ThingsDB **v1.13.0**, `new_module(..)` accepted an optional configuration parameter. A separate call to [set_module_conf(..)](../set_module_conf) is now required to apply the configuration.
{{% /notice %}}

ThingsDB has special support for Python modules, which is activated when your module file ends with `.py`. In this case, the [Python interpreter](../../getting-started/configuration) will be used to start the module.

{{% notice tip %}}
By default, a **module** can be used in all scopes. However, it is possible to restrict usage with [set_module_scope(..)](../set_module_scope).
{{% /notice %}}

This function generates a [change](../../overview/changes).

### Function

`new_module(name, source)`

### Arguments

Argument | Type | Description
-------- | ---- | -----------
`name` | str (required) | Name of the new module.
`source` | str (required) | Source of the module. This may be a filename or a GitHub repository (see [sources](#sources)).

### Sources

Source | Description
------ | -----------
Filename | The same file may be configured multiple times. The file must be a path relative to the [modules path](../../getting-started/configuration). If the file ends with `.py`, the Python interpreter will be used to start the module.
GitHub | A GitHub repository like `github.com/owner/repo[:token][@tag/branch]`, for example: `github.com/thingsdb/module-py-demo@v0.1.0`. If no tag or branch is given, the *default* branch will be used. A personal access token may be used for *private* repositories.

### Return value

Returns `nil`. You might want to use [module_info(..)](../module_info) to check if the module is running successfully.

### Example

> Create a new module `demo`:

```thingsdb,syntax_only
new_module('demo', 'github.com/thingsdb/module-py-demo');
```

> Return value in JSON format

```json
null
```