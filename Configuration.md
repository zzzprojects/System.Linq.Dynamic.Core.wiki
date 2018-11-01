# Configuration

## Background

The original library could only be used like:
``` c#
var query = db.Customers.Where("City == @0", "London");
```

However this library offers more functionality which is made optional via configuration.

## ParsingConfig

This is the configuration class for System.Linq.Dynamic.Core, which provides the following settings:

- `AreContextKeywordsEnabled`: Determines if the context keywords (it, parent, and root) are valid and usable inside a Dynamic Linq string expression. Does not affect the usability of the equivalent context symbols ($, ^ and ~). Default value is true.
-  `UseDynamicObjectClassForAnonymousTypes`: Gets or sets a value indicating whether to use dynamic object class for anonymous types. Default value is false.
- `EvaluateGroupByAtDatabase`: Gets or sets a value indicating whether the EntityFramework version supports evaluating GroupBy at database level. Default value is false. See [linq-groupby-translation](https://docs.microsoft.com/en-us/ef/core/what-is-new/ef-core-2.1#linq-groupby-translation)
- `UseParameterizedNamesInDynamicQuery`: Use Parameterized Names in generated dynamic SQL query. Default set to false. See also [entity-framework-dynamic-queries-and-parameterization](See https://github.com/graeme-hill/gblog/blob/master/source_content/articles/2014.139_entity-framework-dynamic-queries-and-parameterization.mkd)
- `AllowNewToEvaluateAnyType`: Allows the New() keyword to evaluate any available Type. Default value is false.
- `RenameParameterExpression`: Renames the (Typed)ParameterExpression empty Name to a the correct supplied name from `it`. Default value is false.
- `CustomTypeProvider`: todo
- `ExpressionPromoter`: todo

This can be used like:
``` c#
// Create a config object
var config = new ParsingConfig
{
    UseParameterizedNamesInDynamicQuery = true
};

// Pass the config object as first parameter in the IQueryable extension methods, in this example Where(...)
var query = db.Customers.Where(config, "City == @0", "London");
```
