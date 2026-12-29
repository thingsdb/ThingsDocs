---
title: "err"
weight: 260
---

Returns an [error](../../data-types/error).

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
err: |error_code?: int, error_msg?: str| -> (error)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
error_code | int (optional) | Integer error code between -127 and -50, defaults to -100. See [error documentation](../../errors) for build-in errors.
error_msg | str (optional) | Optional error message.

### Return value

An error value *(in a client response, an error value will be packed as a string value with the error message)*.

### Example

> This code shows some return values for ***err()***:

```thingsdb,json_response
// Error 59 is the internal integer overflow error
[
    err(),
    err(-100, 'some error occurred'),
    err(-101),
    err(-59),
];
```

> Return value in JSON format

```json
[
    "error:-100",
    "some error occurred",
    "error:-101",
    "integer overflow"
]
```
