Teaq offers a means to arbitrarily map .NET classes to relational data. There are 4 distinct layers to the Teaq library that can be used together or independently, depending on your use case:

* [[Model Definition and Query Building]] - Generate queries based on DTO's or domain objects
* [[Query Execution and Query Batching]] - Execute queries individually or in batches
* [[Object Materialization]] - Build objects directly from a data reader

The design allows for using its parts in any combination. In most cases, your code may be as simple as follows (C# example):

<img src="https://github.com/bkjuice/teaq/raw/master/docs/images/Simple-Usage.PNG" alt="Simple Usage"/>

[(gist)](https://gist.github.com/bkjuice/bb033d6e23bfbf9da69237018b903ca4#file-simplecustomeridselect-cs)

See [[Getting Started]] - Common scenarios and uses.

Teaq expresses design opinions regarding data access, in part as a reaction to real production performance and anti-pattern design issues using Entity Framework (v5):

* Complex queries should be written using SQL. 
* Object materialization should be fast by default and work by convention. Performance must be great by default for the majority of use cases.
* Developers should be able to inject rote mapping code for very hot path scenarios and still use other areas of the Teaq framework by convention.
* Object hierarchies vary by use case and run-time condition and therefore should not be described as a design time problem. Let developers decide the appropriate mix of ORM and in-memory hierarchy logic. To help these use cases, enable developers to batch queries to minimize DB round trips, and expose an API such that multiple result sets are easy to work with.
* O(n) data access patterns are evil and should not be hidden; you as a developer should be able to see query execution clearly in code.
* It is naive to view a database as a CRUD application state machine; real-world applications often have complex data access patterns and functional behaviors that don't translate easily into "a collection of mutable entities". CQRS and Event Sourcing architecture patterns are common examples of this truth.
* Pluggable data providers are cool, but in practice, teams tend to fix themselves on a single RDBMS and focus their skills accordingly. Teaq focuses on integrating SQL Server and doesn't bother with abstracting for different underlying data stores.

On the last point above, the underlying ADO.NET API's do offer some abstractions and these abstractions are used to improve the internal test-ability of the framework. However, there is no design intent to fully support and test for other ADO.NET providers at this time. This might be an interesting area for future contribution.


