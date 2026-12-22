---
title: "upper"
weight: 175
---

Return a new [string](..) in which all case-based characters are in upper case.

This function does *not* generate a [change](../../../overview/changes).

### Function

```thingsdb
str.upper: || -> (str)
```

### Arguments

None

### Return value

Returns a new string with all characters in upper case.

### Example

> Example using ***upper()***:

```thingsdb,json_response
'Hello World!!'.upper();
```

> Return value in JSON format

```json
"HELLO WORLD!!"
```
