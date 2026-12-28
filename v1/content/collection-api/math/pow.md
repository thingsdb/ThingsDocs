---
title: "pow"
weight: 321
---

Returns _x_ to the power of _y_.

This function does *not* generate a [change](../../../overview/changes).

### Function

```thingsdb
pow: |x: (int | float), y: (int | float)| -> (float)
```

### Arguments

Argument | Type                 | Description
-------- | -------------------- | ------------
x        | int/float (required) | Base number
y        | int/float (required) | Power number

### Return value

Returns with a [float](../../../data-types/float).

### Example

> _pow()_ function example:

```thingsdb,json_response
pow(3, 4);
```

> Return value in JSON format

```json
81.0
```
