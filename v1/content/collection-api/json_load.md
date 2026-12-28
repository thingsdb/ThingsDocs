---
title: "json_load"
weight: 309
---

Converts a JSON [string](../../data-types/str) into a ThingsDB value.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
json_load: |string: str| -> (nil | int | bool | float | str | thing | list)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
string | str | JSON string to convert.

### Return value

ThingsDB value.

### Example

> This code shows an example for *json_load*:

```thingsdb,json_response
json_load('{"success": true}');
```

> Return value in JSON format

```json
{
    "success": true
}
```
