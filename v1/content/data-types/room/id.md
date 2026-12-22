---
title: "id"
weight: 142
---

Returns the `id` of a [room](..) or `nil` if the room is not stored.

This function does *not* generate a [change](../../../overview/changes).

### Function

```thingsdb
room.id: || -> (int | nil)
```

### Arguments

None

### Return value

Returns `id` of a room or `nil` when the room is not stored.

### Example

> This code uses `id()` to return a room id:

```thingsdb,should_pass
.chat = room();
.chat.id();  // Returns the room id
```

> Example return value in JSON format

```json
624
```
