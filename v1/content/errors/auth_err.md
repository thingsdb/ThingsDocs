---
title: "auth_err"
weight: 460
---

Returns an [error](../../data-types/error) when authentication has failed.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
auth_err: |error_msg?: str| -> (error)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
error_msg | str (optional) | Alternative error message.

### Return value

An error value *(in a client response, an error value will be packed as a string value with the error message)*.

### Example

> This code shows ***auth_err()***:

```thingsdb,json_response
auth_err();
```

> Return value in JSON format

```json
"authentication error"
```
