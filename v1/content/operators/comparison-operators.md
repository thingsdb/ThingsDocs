---
title: "Comparison operators"
weight: 232
---

Comparison operators compare two values and return a [bool](../../data-types/bool) value (`true` or `false`).

Operator | Description
-------- | -----------
`==` | Equal to.
`!=` | Not equal to.
`<` | Less than.
`<=` | Less than or equal to.
`>` | Greater than.
`>=` | Greater than or equal to.

All comparison operators—including the [three-way comparison operator](../three-way-comparison-operator) (`<=>`)—share the same precedence level and are evaluated from left to right.

- Equality (`==` and `!=`) works across all [data types](../../data-types); values of different types are considered unequal (except [int](../../data-types/int) and [float](../../data-types/float), which are compared numerically).
- Ordering (`<`, `<=`, `>`, `>=`) is supported for compatible types such as numbers ([int](../../data-types/int), [float](../../data-types/float)), [str](../../data-types/str), [bytes](../../data-types/bytes), [datetime](../../data-types/datetime), and [timeval](../../data-types/timeval). Comparing incompatible types with an ordering operator raises a [type_err](../../errors/type_err).

> Comparison operator examples:

```thingsdb,json_response
[
    10 == 10,
    10 == 10.0,
    10 != '10',
    'a' < 'b',
    5 >= 5,
    1 < 2 == true,
];
```

> Return value in JSON format


```json
[
    true,
    true,
    true,
    true,
    true,
    true
]
```