Objects are materialized using cached dynamic methods generated via reflection. There is a one time performance hit to reflect a type and generate the dynamic access methods that is amortized over the execution lifetime of the application domain. Once a type is reflected and optimized access methods are generated, value assignment is 3 orders of magnitude faster than normal reflection, but  roughly 1 order of magnitude slower than direct property assignment, due to the internal dictionary look-ups to resolve the cached delegates. For the majority of uses, performance of the built in materialization code will never be an issue.

The most direct and simple use of object materialization is found via methods that extend _IDataReader_ with the following signature:

    public static List<T> ReadEntities<T>(
            this IDataReader reader, 
            IDataModel dataModel = null, 
            int estimatedRowCount = 64)
        {...

The most simple usage will attempt to match column names to property names on the given type. Columns that don't match property names will be ignored. Just like building a fluent query, you can pass an _IDataModel _instance to naming that does not match by convention. The provided type is expected to have a default constructor and will fail if this is not available. 

Usage is very simple:

    // 'someCommand' is a SqlCommand already configured to execute:
    using (var reader = someCommand.ExecuteReader())
    {
        // Get the list of entities and return them, or otherwise do something
        return reader.ReadEntities<Customer>();
    }

There are several additional overloads and related methods that allow you to inject your own code for performance reasons, or read simple value types that may be null.

ReadEntities<> buffers the full result set, which can stress memory for very large results. The following method will materialize rows from the underlying TDS as they are enumerated (deferred execution), enabling reduced memory stress for large results facilitating a streaming output design:

    using (var reader = someCommand.ExecuteReader())
    {
        // Get the list of entities and return them, or otherwise do something
        var items = reader.EnumerateEntities<Customer>();
        // Do something with the enumerable that is 'streaming'.
    }

Ideally, use this approach when you can perform a stream based operation with the results, such as a transformation to JSON directly to an output stream. This avoids buffering and redundant iteration of large result sets. 

The example above assumes you will enumerate *inside* the using block; if you are instead returning the enumerable to calling code, and, being a good citizen, you want to ensure the reader is disposed *after* enumeration, because of deferred execution. The EnumerateEntities<> methods take an action callback to use for this purpose, as follows:

    // Use the callback when returning the list of entities:
    return reader.EnumerateEntities<Customer>(onCompleteCallback: () => 
    {
        reader.Close(); 
    });

In cases where you require the absolute best performance possible, you can inject explicitly written mapping code using the _IDataHandler{T}_ interface. The various object materialization methods offer an overload similar to as follows:
      
    public static List<T> ReadEntities<T>(
            this IDataReader reader,
            IDataHandler<T> handler,
            int estimatedRowCount = 64,
            NullPolicyKind nullPolicy = NullPolicyKind.IncludeAsDefaultValue)
    {...

The _IDataHandler{T}_ interface offers a means to inject your own mapping logic for complex object hierarchies or very hot path scenarios where exactly specified mappings are preferred. For example, if you want to maximize performance of object materialization, implement this interface to do direct assignment from a data reader, and pass an instance of this handler to the method shown above. You can also use this approach to create a hierarchy of objects from a flat data set, as needed.

The Teaq.FastReflection namespace exposes the optimized reflection API’s for general use apart from the rest of the Teaq framework. For more regarding FastReflection, see [[FastReflection]].

NOTE: Dynamic IL generation and use will work in partial trust scenarios, but be careful to only require access to public properties of your DTO classes if they are fully trusted and Teaq is partially trusted. In most cases, this is not an issue. For more information regarding dynamic methods and partial trust, see: [Using Dynamic Methods in Partial Trust (MSDN)](https://msdn.microsoft.com/en-us/library/bb384237(v=vs.110).aspx#Using_methods). 

[[Home]]