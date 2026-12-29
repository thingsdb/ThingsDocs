---
title: "syntax_err"
weight: 470
---

Returns an [error](../../data-types/error) when the given ThingsDB code contains a syntax error.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
syntax_err: |error_msg?: str| -> (error)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
error_msg | str (optional) | Alternative error message.

### Return value

An error value *(in a client response, an error value will be packed as a string value with the error message)*.

### Example

> This code shows ***syntax_err()***:

```thingsdb,json_response
syntax_err();
```

> Return value in JSON format

```json
"syntax error in query"
```
