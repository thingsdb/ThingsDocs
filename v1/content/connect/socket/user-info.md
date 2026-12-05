---
title: "Example user-info"
weight: 21
---

Can be used as keep-alive. A successful run request will respond with a `DATA (18)` package.

{{% notice note %}}
No scope is required for sending a `user-info` request.
{{% /notice %}}

## Example

A User-Info package has no data so we only need to construct the header:

- Data length (0) `\x00\x00\x00\x00`
- Identifier (0) `\x00\x00`
- Ping package type (42) `\x2a`
- Inverse type check bit (213) `\xd5`

> Sending the *User-Info* package

```none
\x00\x00\x00\x00\x00\x00\x2a\xd5
```

> Responding *Data* package

_Equal to a query response for `user_info();`_
