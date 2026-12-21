---
title: "len"
weight: 113
---

Returns the length of a [list](..) or [tuple](../../tuple).

This function does *not* generate a [change](../../../overview/changes).

### Function

```thingsdb
list.len: || -> (int)
```

### Arguments

None

### Return value

Returns length of the list.

### Example

> This code uses `len()` to return the number of items in a collection:

```thingsdb,json_response
[1, 2, 3, 4].len();
```

> Return value in JSON format

```json
4
```
