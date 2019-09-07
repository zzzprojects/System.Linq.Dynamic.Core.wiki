# CustomTypeProvider

By providing an own implementation from the `CustomTypeProvider`, you can add more types to the accessible types.

For example if you want to use `XName` and `XElement` in your dynamic LINQ Query, create a custom type provider to add XName and XElement to the accessible types:

``` c#
public class MyCustomTypeProvider : DefaultDynamicLinqCustomTypeProvider {
    public override HashSet<Type> GetCustomTypes() => new[] { typeof(XName), typeof(XElement) }.ToHashSet();
}
```

Now assign this custom provider to the configuration like:
``` c#
var config = ParsingConfig.Default;
config.CustomTypeProvider = new MyCustomTypeProvider();
```

And call you query like:
``` c#
var OSName = (XName)"OS";
var query = XmlSource.Elements().AsQueryable()
                .Select(config, "new (Attribute(XName.Get(\"IP\")).Value as IP, Element(@0).Value as OS)", OSName);
```

More details can be found at:
- https://github.com/StefH/System.Linq.Dynamic.Core/issues/300
- https://stackoverflow.com/questions/57827436/dynamic-linq-to-xml/57829472#57829472