As stated in the overview, Data API's manage your data through Namespaces, which then allows you to divide your data up into `Resources`, and link `Metadata` to those `Resources`. You can then create `References` between `Resources` (but not Metadata) to create a relationship graph (requires configuration of a Gremlin endpoint to store the Graph). These 3 entity types are collectively referred to as 'Items'.

## Items

The term `Item` is used to refer to the collection of `Resource`, `Metadata`, and `References` that are linked by a common `PrimaryKey` value for the `Namespace`.

## Resources

Resources are the core entities managed by a Data API Namespace, and contain any type of data that is accessed via a `PrimaryKey` attribute. A simple implementation of a Namespace might represent a Resource as a single flat list of Attributes, enabling RDBMS like data storage. You could also store an Attribute as a List, or even create arbitrarily complex document models where you have Attributes of type Map, who can then store other Lists and Maps. However, because Data API Namespaces use JSON payloads, you can instead just focus on modelling your data as JSON, and let Data API's handle all the storage and retrieval.

For example, Customer `239408092` stored in us-east-1:

```
arn:aws:dapi:us-east-1:<account>:customer:239408092

{
	"FirstName": John,
	"LastName": Doe",
	"MI": "F",
	"Salutation": "MR"
}
```

Resource structure can be constrained by applying a JSON Schema constraint to the Namespace. This JSON Schema may allow for developers to extend the structure of your Resource, or not. See [Schemas](Schemas) for more information on the usage of Schemas.

Please see [Resource Examples](ResourceExamples) for more examples of Resource structure.

## Metadata

Metadata are data elements that can be stored against Resources, and which provide application developers the ability to store secondary information that doesn't directly affect the model of a Resource. For example, you may want to model your data, but then have internal only attributes that are secured separately from Resources. This type of functionality can be useful to (for example) allow you to track corporate Assets, that have an ID, description, assigned individual, but then you can also attach Metadata that could represent check-in/check-out events, or to store Cost Center information.

When adding Metadata, we can understand the Resource from above as a complete unit:

```
arn:aws:dapi:us-east-1:<account>:customer:239408092

"Resource": {"CustomerId": 239408092, "FirstName": John, "LastName": Doe", "MI": "F", "Salutation": "MR"},
"Metadata": {"CostCenter":4493, "DataLocale":"NAMER"}
```

Like Resources, Metadata can have a JSON Schema applied, which then requires that Metadata conform to the definition provided by the Administrator, as well as allowing Metadata structure extension. See [Schemas](Schemas) for more.

Metadata is not intended to allow you to store one-to-many type relationships against a Resource, but if that use case works best for you, then you can certainly do so.

## Attributes

`Attributes` are the properties of `Resources` or `Metadata`. Because Data API's handle JSON payloads, these map directly to JSON Attributes, and within the SDK's will be mapped to response properties.

## References

If your Data API Administrators have provided a Gremlin Endpoint Integration for your Namespace, then you can also add References to Resources. If you do not have a Gremlin Endpoint configured, then you will receive an `HTTP 501 Not Implemented` response.

References create a directed Edge between 2 Verticies, which are Resource References, and the Edge stores internal properties about when the reference was created and by whom, but can also store properties that you attach. Building on the above objects, if we wanted to point John Doe at his wife's Resource Record (`69075067`), the data would show:

```
arn:aws:dapi:us-east-1:<account>:customer:239408092

"Resource": {"CustomerId": 239408092, "FirstName": John, "LastName": Doe", "MI": "F", "Salutation": "MR"},
"Metadata": {"CostCenter":4493, "DataLocale":"NAMER"},
"References": [{"Resource":"arn:aws:dapi:us-east-1:<account>:customer: 69075067", "Relationship": "Spouse"}]
```

## FAQ

__Q: When should I use Metadata vs allowing Resources to be extendeed?__

That's up to you. In general, if you allow Resources to be extended (by adding a Schema with `additionaProperties=true`, then anything that is added to Resource will be returned on each GET request. This could become costly if you store a large amount of non-essential data against frequently queried items. In this case, storing additional attributes of a Resource in Metadata makes more sense, and will help you to keep overhead of a Resource low. In general, Resources will typically be used for 'stuff you know about and always want to to manage', while  Metadata could be considered more unstructure and flexible over time.