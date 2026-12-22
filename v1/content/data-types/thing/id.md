---
title: "id"
weight: 204
---

Returns the `id` of a [thing](..) or `nil` if the thing is not stored.

This function does *not* generate a [change](../../../overview/changes).

### Function

```thingsdb
thing.id: || -> (int | nil)
```

### Arguments

None

### Return value

Returns `id` of a thing or `nil` when the thing is not stored.

### Example

> This code uses `id()` to return a collection id:

```thingsdb,should_pass
.id();  // Returns the collection id
```

> Return value in JSON format

```json
1
```
