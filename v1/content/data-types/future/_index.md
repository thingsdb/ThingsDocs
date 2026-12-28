---
title: "future"
weight: 86
---

Futures represent asynchronous work in ThingsDB. They are mainly used when calling modules, though they can also schedule code with [`fut`](../../collection-api/fut) to run later.

A future does not require a *change* on its own. If you attach a `then` or `else` closure, the code inside that closure generates its own event only if required.

### Calling modules

Modules are invoked by their registered name and exposed method, and return a future. Chain `then` to handle the resolved response and `else` to handle failures.

```thingsdb,syntax_only
record = {
    Id: 78912,
    Customer: "Jason Sweet",
    Quantity: 1,
    Price: 18.00
};

requests.post_json("https://reqbin.com/echo/post/json", json_dump(record))
    .then(|res| {
        res = res.load();
        json_load(str(res.body));
    })
    .else(|err| {
        // Handle module or transport errors
        err;
    });
```

### Deferred execution with `fut`

Without a future, the snippet below always creates a *change*, because ThingsDB must know whether a *change* is required before evaluating `x`:

```thingsdb,syntax_only
if (x > 10) {
    .answers.push(x);
};
```

Wrapping the work in a future defers the event until the closure actually runs:

```thingsdb,syntax_only
if (x > 10) {
    fut(|x| {
        .answers.push(x);  // Still requires a *change*, but the event
                           // is only created when x > 10.
    }, [x]);  // Arguments must be passed explicitly to the future
};
```

### Passing stored objects by ID

Arguments passed to a future **must not** contain stored data that has an ID—ThingsDB cannot guarantee that the referenced object still exists in the execution context when the future runs.

```thingsdb,syntax_only
.x = {};

fut(|x| {
    .answers.push(x);
}, [.x]);  // !!ERROR: context does not allow arguments which are stored by Id
```

Pass the plain ID instead and re-fetch inside the closure:

```thingsdb,syntax_only
fut(|x_id| {
    x = thing(x_id);
    .answers.push(x);
}, [.x.id()]);
```

### Methods

Function | Description
------ | -----------
[then](./then) | Accepts a closure executed when the future succeeds.
[else](./else) | Accepts a closure executed when the future fails.

### Related functions

Function | Description
------ | -----------
[fut](../../collection-api/fut) | Create a new future.
[is_future](../../collection-api/is/is_future) | Test if a given value is of type `future`.