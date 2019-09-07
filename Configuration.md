# Configuration

## Background

The original library could only be used like:
``` c#
var query = db.Customers.Where("City == @0", "London");
```

However this library offers more functionality which is made optional via configuration.

## ParsingConfig

This is the configuration class for System.Linq.Dynamic.Core, which provides the following settings:

- `AllowNewToEvaluateAnyType`: Allows the New() keyword to evaluate any available Type. Default value is false.

- `AreContextKeywordsEnabled`: Determines if the context keywords (it, parent, and root) are valid and usable inside a Dynamic Linq string expression. Does not affect the usability of the equivalent context symbols ($, ^ and ~). Default value is true.

- `CustomTypeProvider`: See https://github.com/StefH/System.Linq.Dynamic.Core/wiki/CustomTypeProvider

- `DateTimeIsParsedAsUTC`: By default DateTime (like 'Fri, 10 May 2019 11:03:17 GMT') is parsed as local time. Use this flag to parse all DateTime strings as UTC. Default value is false.

- `DisableMemberAccessToIndexAccessorFallback`: By default when a member is not found in a type and the type has a string based index accessor it will be parsed as an index accessor. Use this flag to disable this behaviour and have parsing fail when parsing an expression where a member access on a non existing member happens. Default value is false.

- `EvaluateGroupByAtDatabase`: Gets or sets a value indicating whether the EntityFramework version supports evaluating GroupBy at database level. Default value is false. See [linq-groupby-translation](https://docs.microsoft.com/en-us/ef/core/what-is-new/ef-core-2.1#linq-groupby-translation)

- `RenameParameterExpression`: Renames the (Typed)ParameterExpression empty Name to a the correct supplied name from `it`. Default value is false.

- `ResolveTypesBySimpleName`: By default finding types by a simple name is not supported. Use this flag to use the CustomTypeProvider to resolve types by a simple name like "Employee" instead of "MyDatabase.Entities.Employee". Note that a first matching type is returned and this functionality needs to scan all types from all assemblies, so use with caution. Default value is false.

- `SupportEnumerationsFromSystemNamespace`: Support enumeration-types from the System namespace in mscorlib. An example could be "StringComparison". Default value is true.

-  `UseDynamicObjectClassForAnonymousTypes`: Gets or sets a value indicating whether to use dynamic object class for anonymous types. Default value is false.

- `UseParameterizedNamesInDynamicQuery`: Use Parameterized Names in generated dynamic SQL query. Default set to false. See also [entity-framework-dynamic-queries-and-parameterization](See https://github.com/graeme-hill/gblog/blob/master/source_content/articles/2014.139_entity-framework-dynamic-queries-and-parameterization.mkd)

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
