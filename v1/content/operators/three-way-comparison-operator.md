---
title: "Three-way comparison operator"
weight: 233
---

The three-way comparison operator (also known as the *spaceship* operator) compares two values and returns an [int](../../data-types/int) indicating their relative order.

Operator | Description
-------- | -----------
`<=>` | Three-way comparison. Returns `-1`, `0`, or `1`.

The result of `a <=> b` is determined as follows:

- `-1` if `a` is less than `b` (`a < b`).
- `0` if `a` is equal to `b` (`a == b`).
- `1` if `a` is greater than `b` (`a > b`).

The `<=>` operator has the same precedence as the other [comparison operators](../comparison-operators) (`<`, `<=`, `>`, `>=`, `==`, `!=`) and is evaluated from left to right. It is particularly useful for custom sorting callbacks with [sort](../../data-types/list/sort).

> Three-way comparison examples:

```thingsdb,json_response
[
    1 <=> 2,
    2 <=> 2,
    3 <=> 2,
    'apple' <=> 'banana',
    [3, 1, 2].sort(|a, b| a <=> b),
];
```

> Return value in JSON format

```json
[
    -1,
    0,
    1,
    -1,
    [
        1,
        2,
        3
    ]
]
```