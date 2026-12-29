---
title: "try"
weight: 372
---

Try a statement and if the statement fails with an error, then the error is returned.
It is also possible to *catch* only specific [errors](../../errors).

{{% notice warning %}}
It is not possible to catch *internal errors*.
Such errors should never happen, unless something is really wrong with at least one node.
{{% /notice %}}

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
try: |statement: any, catch?: error...| -> (any)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
statement | any (required) | The statement to try.
catch | error... (optional) | Only catch specific errors, if omitted, catch all errors.

### Return value

The value for the specified *statement*, or an error if the statement has failed.

### Example

> This code shows some return values for ***try()***:

```thingsdb,json_response
[
    is_err( try( x = (1/0) )),
    is_err( try( (1/0), zero_div_err() )),
];
```

> Return value in JSON format

```json
[
    true,
    true
]
```
