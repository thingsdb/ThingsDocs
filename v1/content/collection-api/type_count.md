---
title: "type_count"
weight: 376
---

Returns the number of instances of a given [Type](../../overview/type) within a collection.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
type_count: |type: str| -> (int)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
type | str | The name of the Type for which the number of instances must be returned.

### Return value

An `int` representing the number of occurrences.
