---
title: "lower"
weight: 168
---

Return a new [string](..) in which all case-based characters are in lower case.

This function does *not* generate a [change](../../../overview/changes).

### Function

```thingsdb
str.lower: || -> (str)
```

### Arguments

None

### Return value

Returns a new string with all characters in lower case.

### Example

> Example using ***lower()***:

```thingsdb,json_response
'Hello World!!'.lower();
```

> Return value in JSON format

```json
"hello world!!"
```
