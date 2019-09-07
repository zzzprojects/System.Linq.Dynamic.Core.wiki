# NullPropagation

## Normal LINQ
When you try to use NullPropagation in a query:
``` c#
var customers = queryable.Where(c => c.Location?.Name == "test");
```

You get exception:
> An expression tree lambda may not contain a null propagating operator.

The solution for normal LINQ is like:
``` c#
var customers = queryable.Where(c => c.Location != null ? c.Location.Name == "test" : false);
```

## System.Linq.Dynamic.Core
Using this library, you can use the function name **np()** or **np(...)**.
Example:
``` c#
var customers = queryable.Where("np(Location.Name) == \"test\"");
```

In case you want to supply a default value, this looks like:
``` c#
var customers = queryable.Where("np(Location.Name, \"unknown\") == \"test\"");
```

**NOTE** : This does (yet) only work for properties!