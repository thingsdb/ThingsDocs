---
title: "fill"
weight: 102
---

Fills a list with a given value.

This function generates a [change](../../../overview/changes) *(except when called on a [variable](../../../overview/variable))*.

### Function

```thingsdb
list.fill: |item: (any)| -> (list)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
item | any | The value to fill the `list` with.

### Return value

Returns the filled _list_.

### Example

> This code creates a list with five nil values

```thingsdb,json_response
range(5).fill(nil);
```

> Return value in JSON format

```json
[null, null, null, null, null]
```
