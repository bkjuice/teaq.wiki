># Teaq is available via NuGet: <https://www.nuget.org/packages/Teaq/> #

>If you staying on latest, and will likely upgrade from version 1.4 to 2.0, there are some [breaking changes] of which to be aware. The 2.0.1-alpha is available and the release version of the package will be available soon, pending additional performance tuning and functional testing.

***

Teaq offers a means to arbitrarily map .NET classes to relational data. There are 4 distinct layers to the Teaq library that can be used together or independently, depending on your use case:

* [[Getting Started]] - Common scenarios and uses
* [[Model Definition and Query Building]] - Generate queries based on DTO's or domain objects
* [[Query Execution and Query Batching]] - Execute queries individually or in batches
* [[Object Materialization]] - Build objects directly from a data reader
* [[Key Generation]]  - Generate keys that are RDBMS friendly (GUIDs, Snowflakes, Sequences)

The design allows for using its parts in any combination.

In many cases, your code may be as simple as follows (C# example):

    var connectionString = "...";
    
    // Build a simple query using the fluent interface then execute it:
    using (var context = Repository.BuildContext(connectionString))
    {
        var query = Repository.Default
            .ForEntity<Customer>()
            .BuildSelect()
            .Where(c => c.CustomerId == 123)
            .ToCommand();

        // List<T> of customer entities:
        var results = context.Query<Customer>(query);
    }

Teaq expresses design opinions regarding data access, in part as a reaction to real production performance and anti-pattern design issues using Entity Framework (v5):

* Complex queries should be written using SQL. 
* Object materialization should be fast by default and work by convention
* Developers should be able to inject rote mapping code for hot path scenarios and still use other areas of the Teaq framework to save on code. Performance must be great by default for the majority of data access uses.
* Object hierarchies vary by use case and run-time condition and therefore should not be described as a design time problem. Let developers decide the appropriate mix of ORM and in-memory hierarchy logic. To help these use cases, enable developers to batch queries to minimize DB round trips, and expose an API such that multiple result sets are easy to work with.
* O(n) data access patterns are evil and should not be hidden; you as a developer should be able to see query execution clearly in code.
* The database should not be viewed as a domain state machine; real-world applications often have complex data access patterns and functional behaviors that don't always translate easily into "a collection of entities".
* Pluggable data providers are cool, but in practice, teams tend to fix themselves on a single RDBMS and focus their skills accordingly. Teaq focuses on integrating SQL Server and doesn't bother with abstracting for different underlying data stores.

On the last point above, the underlying ADO.NET API's do offer some abstractions and these abstractions are used to improve the internal test-ability of the framework. However, there is no design intent to fully support and test for other ADO.NET providers at this time. This might be an interesting area for future contribution.


