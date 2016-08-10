## Getting Started

Once you have imported the Teaq namespace, use the _Repository_ static class as your entry point:

<img src="https://github.com/bkjuice/teaq/raw/master/docs/images/Repository-Intellisense.png" alt="Repository Intellisense"/>

In most scenarios, you will care about three members: _Default_, _BuildModel_ and _BuildContext_. _Default_ and _BuildModel_ represent the ability to define data to DTO mappings, and _BuildContext_ allows access to the underlying database.

### Show Me The Code
[Build a simple query](https://gist.github.com/bkjuice/bb033d6e23bfbf9da69237018b903ca4#file-simplecustomeridselect-cs)

[Insert an entity and get the identity](https://gist.github.com/bkjuice/28ff3d90a1e56a50f63ac2e887c03118#file-insertcustomerexamplewithmodel-cs)

[Update an entity] (https://gist.github.com/bkjuice/b8c3017e8ac1703ec9157dda1b6cc3ed#file-updatecustomer-cs)

## For Consideration
First, model your relational schema. In most cases, schema is long established, often to the dismay of the current development team. Such is life.

To use Teaq, build PONOs (**P**lain **O**ld .**N**ET **O**bjects) that will be your [**D**ata **T**ransfer **O**bjects](http://martinfowler.com/eaaCatalog/dataTransferObject.html). These objects should be simple classes with public properties that represent the data you wish to use. Ideally, the property names match column names exactly, but they don't have to. The data types should match however. You can build a variety of DTO's for any scenario. For example, "_CustomerSearchResult_", "_Customer_" and "_CustomerToInsert_" can be defined according to very different search, read and insert requirements. These classes can collaborate or be completely independent; it is up to you to decide what matters to your application architecture.

DTO's:
* must expose a default constructor
* should expose public properties that will convey data as a supported data type (more on this later)
* must represent nullability on primitive types that can be null (be cognizant of outer joins)
* may contain values, collections or methods used by your code; Teaq will be indifferent


###See also: [[Model Definition and Query Building]] 


[[Home]]