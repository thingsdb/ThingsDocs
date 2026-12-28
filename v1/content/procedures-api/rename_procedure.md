---
title: "rename_procedure"
weight: 444
---

Rename a procedure.

This function generates a [change](../../overview/changes) and requires a call to [commit()](../../collection-api/commit) if [commit history](../../thingsdb-api/set_history) is enabled for the scope.

### Function

```thingsdb
rename_procedure: |current_name: str, new_name: str| -> (nil)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
`current_name` | str (required) | Current procedure name.
`new_name` | str (required) | New name for the procedure.

### Return value

Returns `nil` when successful.
