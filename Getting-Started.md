## Getting Started

First have modeled your relational schema. To use Teaq, build corresponding PONOs (Plain Old .NET Objects) that will be your [**D**ata **T**ransfer **O**bjects](http://martinfowler.com/eaaCatalog/dataTransferObject.html). These objects should be simple classes containing public properties that represent columns that will be returned in query results, or table names if inserting, updating or deleting. Ideally, the column names match property names exactly, but they don't have to. The data types should match however. You can build a variety of DTO's for any scenario (e.g. "_CustomerSearchResult_" and "_CustomerToInsert_" can be defined according to very different search and insert requirements). These classes can collaborate or be completely independent; this is up to you.

DTO's:
* must expose a default constructor
* should expose public properties that will convey the relational data
* may contain values, collections or methods used by your code; Teaq will be indifferent
 

Once you have imported the Teaq namespace using the appropriate directive for the .NET language of your choice, use the _Repository_ static class as your entry point:

<img src="https://github.com/bkjuice/teaq/raw/master/docs/images/Repository-Intellisense.png" alt="Repository Intellisense"/>

In most scenarios, you will care about three members: _Default_, _BuildModel_ and _BuildContext_. _Default_ and _BuildModel_ represent the ability to define data to property mappings, and _BuildContext_ allows access to the underlying database.

# EXAMPLES COMING SOON

[[Home]]