---
title: "pack"
weight: 348
---

Converts a ThingsDB value into [mpdata](../../data-types/mpdata) (MessagePack data). If the given value is already of type `mpdata`, it is returned as-is.

Normally, ThingsDB packs return values at the end of a query when writing the response to the client stream. Calling `pack(..)` performs this serialization immediately—evaluating any [wrapped](../../data-types/wtype) types and computed properties at the moment `pack(..)` is called. When `mpdata` is returned to a client, it is unpacked transparently (written directly to the MessagePack stream, or converted when JSON output is requested).

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
pack: |value: any| -> (mpdata)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
value | any | The value to serialize into `mpdata`.

### Return value

MessagePack data of type [mpdata](../../data-types/mpdata).

### Example

> Freezing mutable state at a specific point in time:

```thingsdb,json_response
t = {x: 1, arr: [10]};
frozen = pack(t);
t.x = 99;
t.arr.push(20);
[frozen, t];
```

> Return value in JSON format

```json
[
    {
        "arr": [
            10
        ],
        "x": 1
    },
    {
        "arr": [
            10,
            20
        ],
        "x": 99
    }
]
```

> Evaluating a wrapped type while local variables are still in scope:

```thingsdb,json_response
new_type('W');
set_type('W', {
    name: 'str',
    computed: |this| `{this.name}:{multiplier}`,
});

res = (|| {
    multiplier = 42;
    t = W{name: 'item'};
    pack(t.wrap('W'));
}).call();

del_type('W');
res;
```

> Return value in JSON format

```json
{
    "computed": "item:42",
    "name": "item"
}
```

> Extracting raw MessagePack bytes using [bytes](../bytes):

```thingsdb,json_response
base64_encode(bytes(pack([1, 2, 3])));
```

> Return value in JSON format

```json
"kwECAw=="
```