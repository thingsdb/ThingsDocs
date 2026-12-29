---
title: "cancelled_err"
weight: 462
---

Returns an [error](../../data-types/error) when an operation is cancelled before completion. Fox example by a time-out or stop of service.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
cancelled_err: |error_msg?: str| -> (error)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
error_msg | str (optional) | Alternative error message.

### Return value

An error value *(in a client response, an error value will be packed as a string value with the error message)*.

### Example

> This code shows ***cancelled_err()***:

```thingsdb,json_response
cancelled_err();
```

> Return value in JSON format

```json
 "operation is cancelled before completion"
```
