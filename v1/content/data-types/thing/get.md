---
title: "get"
weight: 202
---

Return the value of a property on a [thing](..) by a given property name.
If the property is not found then the return value will be `nil`, unless an alternative
return value is given.

This function does *not* generate a [change](../../../overview/changes).

### Function

```thingsdb
thing.get: |property: str, alt?: any| -> (any)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
property | str (required) | Name of the property where to return the value for.
alt | any (optional) | Optional return value.

### Return value

Returns the value for the given property name. If the property is not found then the
return value will be `nil`, unless an alternative return value is given as second argument.

### Example

> This code shows an example use case of ***get()***:

```thingsdb,json_response
tmp = {name: 'Iris'};
tmp.get('name');
```

> Return value in JSON format

```json
"Iris"
```
