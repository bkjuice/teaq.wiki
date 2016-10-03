## Teaq version 2.x Breaking Changes

When upgrading from Teaq 1.x, there is a little refactor pain in the following changes, but this will be worth it, as it will clarify your code and reduce its size, and in some cases, work properly.

### Async Defects Fixed and API corrected
The underlying handling of async was fundamentally incorrect. This has been fixed such that the asynchronous fetch of data is done using the underlying BCL async capabilities whenever possible. The API shape has been modified such that if you are iterating a _BatchReader_ directly, you are now responsible for invoking MoveNext or MoveNextAsync, which will (potentially) round trip to the backing store.

### API Surface Reduced
The act of reading from the underlying data reader is no longer asynchronous. If you are using the IDataReader extensions, you will no longer see these async methods.

If you are using the reader extensions that hang off the _IDbConnection_, these are no longer available. These methods were redundant to the IDataReader extensions, and didn't offer much in the way of user code reduction. If this is too much pain to bear, open an issue requesting these methods be restored and it will likely happen.

### DataConfiguration is renamed to "Repository"
The name DataConfiguration is not a good name as it reflects only one aspect of the class responsibility. This class is a facade over underlying repository capabilities, and its purpose is to provide an entry point into your repository. To create an access point to the underlying DB, now use _Repository.BuildContext(...)_.

### IDataModel is more visible
The _IDataModel_ interface is now found in the Teaq root namespace as it is often used in declarations. This is most likely non-breaking for the majority of code that is written with imported namespaces.

### Simplification of IDataHandler
The _IDataHandler_ interface is originally designed to be a dispatching mechanism to specific entity handlers. This means the implementer has to write "typeof" boilerplate code, and do type conversions that are a nuisance. The _IDataHandler_ now requires the DTO type parameter as part of the interface definition, allowing you to implement handler-per-entity strategies. If you have invested in such type mapping code, you can re-purpose this code relatively easily to be builder or factory, to serve _IDataHandler_ instances that target a single entity type.

In addition, _IDataHandler_ now only exposes the _ReadEntity<T>_ method, expressing a single purpose: materialize a row into an object. The "CanRead" method is removed because it is now irrelevant, and if you pass a data handler as an argument for the type you wish to materialize, it will be used unconditionally.

### Decoupling _IDataContext_ and _IDataModel_
If you are creating _IDataContext_ instances from your _IDataModel_ instance, this has changed. Instead, create _IDataContext_ instances using the _Repository_ static class. The intent is to decouple data access from specific models. You can now pass _IDataModel_ instances to the Query<T> methods for use when materializing objects.

For example:

    var myConnection = "someConnectionString"; 
    // "old" way, use an IDataModel instance:
    // var context = DataConfiguration.DefaultModel.CreateContext(myConnection);
    // "new" way, use Repository:
    using (var context = Repository.BuildContext(myConnection))
    {
        ...
    }

Also, if you pass a _QueryCommand_ instance built using an _IDataModel_ instance, the underlying model reference is preserved for object materialization so you don't have to do anything, as follows:

    // Assuming "myDataModel" is an existing IDataModel instance:
    var queryCommand = myModel.ForEntity<Customer>()
        .BuildSelect()
        .Where(c => c.CustomerId == 123)
        .ToCommand();

    var myConnection = "someConnectionString"; 
    var context = Repository.BuildContext(myConnection);

    // The following will use "myDataModel" for object materialization by default:
    var results = context.Query<Customer>(queryCommand);

### Simplified Entry into Fast Reflection Types
You can now access the Fast Reflection types using myType.GetTypeDescription(...). The use of _RuntimeTypeHandle_ is removed. This was a well intended optimization that didn't measure up after several rounds of profiling. Using _System.Type_ is more direct.

## Additional Changes to Dusty Corners
For batching of query commands mapped to handler lambdas, the _DataBatchProcessor_ class is now named _BatchProcessor_ for brevity. "Data" as a prefix in this context is slightly less useful than Hungarian Notation. Prefer this class for batching of queries and corresponding handler methods.

When using the lower level _BatchContext_ API to iterate batched query results, you will now use the _Repository.BuildBatchReader(...)_ method (FKA _DataConfiguration.BuildBatchReaderContext_). The returned interface is now named _IBatchReader_, from _IBatchReaderContext_ (you may not see any code ripple with this particular change if using 'var'). When moving to the next result in a multiple result set, the myContext.NextReaderResult() method is now: myContext.NextResult();
