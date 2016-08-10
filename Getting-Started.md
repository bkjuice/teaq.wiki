## Getting Started

The _Teaq.Repository_ static class is your entry point to building models and accessing data. In most scenarios, you will care about three members: _Default_, _BuildModel_ and _BuildContext_. _Default_ represents the conventional model, _BuildModel_ provides the ability to define data to DTO mappings when names and data types do not match by convention, and _BuildContext_ provides access to the underlying database.

### Show Me The Code
* [Build a simple query](https://gist.github.com/bkjuice/bb033d6e23bfbf9da69237018b903ca4#file-simplecustomeridselect-cs)
* [Insert an entity and get the identity](https://gist.github.com/bkjuice/28ff3d90a1e56a50f63ac2e887c03118#file-insertcustomerexamplewithmodel-cs)
* [Update an entity] (https://gist.github.com/bkjuice/b8c3017e8ac1703ec9157dda1b6cc3ed#file-updatecustomer-cs)
* [Delete an entity] (https://gist.github.com/bkjuice/fa63552ba896fa799683c12022bb626c#file-deletecustomer-cs)

### For Consideration
To use Teaq, build PONOs (**P**lain **O**ld .**N**ET **O**bjects) that will be your [**D**ata **T**ransfer **O**bjects](http://martinfowler.com/eaaCatalog/dataTransferObject.html). These objects:
 + should be simple classes with public properties that represent the data you wish to use
 + must have property names match column names, or be must mapped using a _Model_
 + must have matching property to column data types that are exact or are a common conversion
 + must expose a default constructor
 + must represent nullability on primitive types that can be null (be cognizant of outer joins)
 + may contain members used by your code; Teaq will be indifferent

You can build a variety of DTO's for any scenario. For example, "_CustomerSearchResult_", "_Customer_" and "_CustomerToInsert_" can be defined according to very different search, read and insert requirements. These classes can collaborate or be completely independent; it is up to you to decide what matters to your application architecture.

###See also: [[Model Definition and Query Building]] 

[[Home]]