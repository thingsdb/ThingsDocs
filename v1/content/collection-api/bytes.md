---
title: "bytes"
weight: 247
---

Convert a value to a byte sequence. If no value is given, an empty byte sequence is returned.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
bytes: |value?: (str | bytes | mpdata | uuid | enum)| -> (bytes)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
value | any (optional) | The value where to create a bytes value for.
