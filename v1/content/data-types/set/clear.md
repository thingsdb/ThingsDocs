---
title: "clear"
weight: 147
---

Removes all things from a [set](..).

This function generates a [change](../../../overview/changes)

### Function

```thingsdb
set.clear: || -> (nil)
```

### Arguments

None

### Return value

Returns `nil`.

### Example

> This code adds things to a set:

```thingsdb,json_response
a = {item: 'a'};
b = {item: 'b'};
s = set(a, b);

s.clear();
s;  // the set is empty
```

> Return value in JSON format

```json
[]
```
