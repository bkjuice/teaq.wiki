## Model Definition 
By default, Teaq makes a best effort to map simple DTO classes with public properties when performing object materialization from a data reader. However, column names don't always match .NET property names. Often, database naming standards are not compatible with .NET naming standards. To bridge this gap, you define a model that expresses type to table mappings, and property to column mappings.

The entry point for building up a data model is the Repository class, as follows:

    var model = Repository.BuildModel(
        builder => 
        {
            builder.Entity<SomeType>("optional schema name", "optional table name")
                .Column(e => e.SomeProperty)
                .HasMapping("MyColumn")
                .IsNVarChar(50);
        });

In the above example, _Repository.BuildModel_ is invoked and Action\<IDataModelBuilder\> is passed as the callback for you to configure the types you define in your model.

In this callback, to specify a configuration for your type, use the _Entity\<T\>_ method. This method will allow you to chain configuration for your type and its properties using the _Column\<TProperty\>_ method. You can put as many statements in this callback as needed, call any helper methods, ...whatever, this is just another lambda. However, just because you can, don't put extraneous code here, and do keep in mind configuration should only execute once.

The default schema is "dbo" and the default table name is the type name of the entity, by convention. In many cases, this will not be true, and you can pass the schema name and table name in the _Entity()_ method.

By way of model configuration, you can specify computed columns such as identity and time stamps. You can also designate a column as a concurrency token. For example:

    var model = DataConfiguration.BuildModel(
        builder =>
        {
            builder.Entity<SomeType>()
                .ConcurrencyToken(e => e.MyByteArray)
                .Column(e => e.MyId).IsIdentity().IsKey().IsOfType(SqlDbType.Int);
        });

The above example specifies the "MyByteArray" property represents a concurrency token, which is expected to be a SQL _timestamp_ data type, by convention. In addition, the property "MyId" is defined as an identity (excludes from insert and update), a key value (which will exclude this column from update), and is of type integer.

NOTE: You can only declare an entity of a given type once in the callback action. If you violate this rule, you will get an ugly exception telling you there is a duplicate key. Embrace chaining everything important about a particular entity type in a single fluent statement (for now). 

Any API Teaq exposes to generate a query or handle object materialization will allow passing of an _IDataModel_ instance. This is optional and also implicit in cases where you build a query from the model. You can configure as many or as few data models for different scenarios, as needed. In most cases models represent design time knowledge and can be configured once per app domain and used as singletons. Prefer singletons, but isn't expensive to build a conditional model at run-time if needed. 

Teaq does not allow definition of navigation properties (AKA object hierarchies). Instead, you are expected to stitch parents and children together however you must from sets of strongly typed .NET DTOs. You can put together a query batch that returns multiple result sets as a means to this end, with minimal database round trips. This is discussed in the [[Query Execution and Query Batching]] section.

## Query Building
Also, what about writing nice strongly typed, IDE friendly expressive query statements and having Teaq create a query? You can do this using the query builder fluent interface. To do this, use a model that you have already defined. The following is a shorthand means to build a select for an entity with a predicate that requires the "Id" to be 6:

    var command = model.Query<MyEntity>().BuildSelectCommand(a => a.Id == 6);

Simple enough, but this won't do anything until the resulting _QueryCommand_ instance is executed, either directly or as part of a batch. To execute a ready _QueryCommand_ instance, you need a data context:

    using (var context = Repository.BuildContext("my connection string"))
    {
        results = context.Query(query);
    }

For more, see [[Getting Started]] or [[Query Execution and Query Batching]]. 

How about building an update statement?

    // Model, defined as a singleton somewhere, inline here for the example:
    var model = DataConfiguration.BuildModel(
            config =>
            {
                config.Entity<Customer>()
                    .Column(c => c.CustomerId).IsKey()
                    .Exclude(c => c.CustomerKey);
            }
    );
    
    var cust = new Customer { CustomerId = 5 };

    // Now build the query and get a query command instance to do something:
    var qc = model.Query<Customer>()
        .BuildUpdate(cust, c => c.CustomerId == cust.CustomerId)
        .ToCommand();

The above example will configure an update statement that filters for a matching customer ID in the Customer table (by default), and update all "non-key", not excluded properties, based on property to column name matching, or explicit column mapping defined in the model.

Insert statements are similar except you "BuildInsert". Delete? Same pattern. Be sure to include a predicate.

What if you have everything set up to match by convention and don't need to declare any sort of mapping? You can use an ambient, empty default model to build your queries:

    var command = Repository.Default.Query<Customer>()
            .BuildUpdate(cust, c => c.CustomerId == cust.CustomerId)
            .ToCommand();

[[Home]]