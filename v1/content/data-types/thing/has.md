---
title: "has"
weight: 203
---

Determines if a [thing](..) has a given property.

This function does *not* generate a [change](../../../overview/changes).

### Function

```thingsdb
thing.has: |property: str| -> (bool)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
property | str (required) | Name of the property to check.

### Return value

Returns `true` when the given property name is found and otherwise `false`.

### Example

> This code shows an example use case of ***has()***:

```thingsdb,json_response
tmp = {name: 'Iris'};

/* Check if `tmp` has a property `name` */
tmp.has('name');
```

> Return value in JSON format

```json
true
```
