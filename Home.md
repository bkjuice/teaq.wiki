># Teaq is available via NuGet package: <https://www.nuget.org/packages/Teaq/> #

>If you staying on latest, and will likely upgrade from version 1.4 to 2.0, there are some [breaking changes] of which to >be aware. The 2.0.1-alpha is be available via the NuGet feed and the release version of the package will be available >soon, pending additional performance tuning and functional testing.

***

Teaq offers a means to arbitrarily map classes to relational data. The design of this API allows for using its parts in any combination. You can opt to use fluent query comprehension with expressions, object materialization, and query batching together, or independently.

Teaq expresses design opinions regarding data access, in part as a reaction to real production performance and anti-pattern design issues using Entity Framework (v5):

* Complex queries should be written using SQL. 
* Object materialization should be fast by default and work by convention
* Developers should be able to inject rote mapping code for hot path scenarios and still use other areas of the Teaq framework to save on code. Performance must be great by default for the majority of data access uses.
* Object hierarchies vary by use case and run-time condition and therefore should not be described as a design time problem. Let developers decide the appropriate mix of ORM and in-memory hierarchy logic. To help these use cases, enable developers to batch queries to minimize DB round trips, and expose an API such that multiple result sets are easy to work with.
* O(n) data access patterns are evil and should not be hidden; you as a developer should be able to see query execution clearly in code.
* The database should not be viewed as a domain state machine; real-world applications often have complex data access patterns and functional behaviors that don't always translate easily into "a collection of entities".
* Pluggable data providers are cool, but in practice, teams tend to fix themselves on a single RDBMS and focus their skills accordingly. Teaq focuses on integrating SQL Server and doesn't bother with abstracting for different underlying data stores.
On the last point above, the underlying ADO.NET API's do offer some abstractions and these abstractions are used to improve the internal test-ability of the framework. However, there is no design intent to fully support and test for other ADO.NET providers at this time. This might be an interesting area for future contribution.

There are 4 distinct layers to the Teaq library that can be used together or independently, depending on your use case:

* [Object Materialization] - Build my POCO from an open connection or data reader
* [Model Definition and Query Building] - Generate queries based on DTO's or domain objects
* [Query Execution and Query Batching] - Execute queries individually or in batches
* [Key Generation]  - Generate keys that are RDBMS friendly (GUIDs, Snowflakes, Sequences)

