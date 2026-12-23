---
title: "typed"
weight: 220
---


A *typed* thing is a thing with predefined properties and/or methods with are defined by a *[Type](../../overview/type)*.
When creating a *typed* thing, all defined properties of the *[Type](../../overview/type)* are guaranteed to exist with a value matching the type definition.

Most, but not all, functions of a *thing* work on *typed things* as well. Next to the functions below, a *typed thing* may have [additional methods](../../overview/type/#methods) which are defined by the [Type](../../overview/type).


### Functions

Function | Description
------ | -----------
[assign](../thing/assign) | Copies properties from a typed thing.
[copy](../thing/copy) | Copy a typed thing as a new [thing](../thing). The Type is *not* preserved.
[dup](../thing/dup) | Duplicate a typed thing while preserving the Type.
[each](../thing/each) | Iterate over all properties of a typed thing.
[equals](../thing/equals) | Test if two things are equal.
[filter](../thing/filter) | Return a new [thing](../thing) with properties that pass a given test.
[get](../thing/get) | Return the value of a property on a typed thing by a given property name.
[has](../thing/has) | Determine if a typed thing has a given property.
[id](../thing/id) | Return `id` of the typed thing or `nil` when the typed thing is not stored.
[keys](../thing/keys) | Return a list with all the property names of a typed thing.
[len](../thing/len) | Return the number of items.
[map](../thing/map) | Return a [list](../list) with the results of calling a provided closure on every property.
[search](../thing/search) | Search for a given thing within a thing.
[set](../thing/set) | Set a property of a typed thing to a new value.
[to_thing](./to_thing) | Converts a *typed* thing to a *non-typed* [thing](../thing).
[values](../thing/values) | Return a list with all the property values of a typed thing.
[vmap](../thing/vmap) | Returns a new [thing](../thing) with equal keys but values as a result of a given closure.
[wrap](../thing/wrap) | Wrap the *typed* thing with a [Type](../../overview/type).

{{% notice info %}}
Most of the above functions correspond to those of a `thing`. For that reason, they are only listed under the data type `thing`.
{{% /notice %}}