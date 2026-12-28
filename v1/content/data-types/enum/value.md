---
title: "value"
weight: 81
---

Returns the value of the enumerator member.

This function does *not* generate a [change](../../../overview/changes).

### Function

```thingsdb
member.value: || -> (int | float | str | bytes | thing | typed)
```

### Arguments

None

### Return value

Returns the value of the enumerator member.

### Example

> This code creates a closure with a doc string:

```thingsdb,json_response
set_enum("Color", {
    RED: '#f00'
});

val = Color{RED}.value();

assert( is_str( val ) );  // the value is of type `str`

val.upper();  // Return the value upper case
```

> Return value in JSON format

```json
"#F00"
```
