Data API's give you the ability to work with data that is totally semi-structured - every Resource & Metadata Item is only required to have the primary key attribute, as well as the additional attributes added by Data API's. However, many people want to provide constraints on what type of data must be captured for an element, and some want to provide partial schemas, which allow developers to modify and extend objects over time.

To this end, Data API's allow you to create Schemas against Metadata & Resources, which are represented through JSON Schema. By default, a Data API doesn't have a schema, but you can easily add them through the `/schema` resources of the API.

# Working with Schemas

Schemas are all managed through the API's `/schema` resources. You can specify whether you are working with Resource or Metadata Schemas with `/schema/resource` and `/schema/metadata` respectively. Schemas can be created, updated, and deleted at any time, but note that these will affect the behaviour of your system while live, and should be modified with caution.

# Creating & Updating Schemas

You can create an update Schemas by issuing an `HTTP PUT` against the above resources in your API, with the JSON Schema document as the `PUT` body. For example, to create or update a Resource Schema:

```
http PUT https://dm8906f6ae.execute-api.eu-west-1.amazonaws.com/dev/MyItem/schema/resource
{
    "$id": "https://dm8906f6ae/dev/MyItem.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "title": "MyItem",
    "type": "object",
    "required": [ "CostCenter","DataSteward", "Classification", "Regions" ],
    "properties": {
      "CostCenter": {
        "type": "string",
        "description": "Data Cost Center for Billing"
      },
      "DataSteward": {
        "type": "string",
        "description": "Data Owner within NewCo"
      },
      "Classification": {
        "type": "string",
        "description": "Data Classification Level",
        "enum": ["public","restricted","internal only","top secret"]
      },
      "Regions": {
        "type": "string",
        "description": "Valid Regions"
      },
    "additionalProperties": true
  }
HTTP/1.1 204 Accepted
```
There are a few interesting things about this JSON Schema to note:

* The `id` property can be set to something meaningful for your business, including the URI and/or region, the stage of the object, and the name of the Item
* `title` Should typically be the canonical name for the Item
* You can add as many `required` properties as you like, which are the mandatory elements that must be provided on every request
* Any defined properties will be visible to Schema consumers, but will not be required when doing writes
* The `additionalProperties` property dictates whether you allow the customers of your API to extend the structure of the core Resource.

Please note that it is perfectly acceptable to add `additionalProperties:true` even when you use Metadata objects associated with Resources. However, you may wish to tightly constrain the Resource structure (like an RDBMS) and then only let additional properties be added in Metadata.

# Fetching Schema Structure

You can obtain the Schema for an API by issuing an `HTTP GET` against the same resource structure. For example, to access the Metadata Schema for an API:

```
http GET https://dm8906f6ae.execute-api.eu-west-1.amazonaws.com/dev/MyItem/schema/metadata
HTTP/1.1 200 OK
...

{
    "$id": "https://example.com/person.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "additionalProperties": false,
    "properties": {
        "CostCenter": {
            "description": "Cost Center of the MyItem",
            "type": "string"
        }
    },
    "required": [],
    "title": "MyItem",
    "type": "object"
}
```

# Allowing developers to extend Item structure

Because Data API's are based on JSON Schema, you can allow developers who build applications with a Namespace to extend the structure of Resources and Metadata as needed. There are no hard-and-fast rules about when you should allow Schema extension vs using Metadata, but keep in mind that any Attributes on the Resource will be returned when you fetch the Item. It may be that having very 'wide' Resources will cause you to move more data than is needed, and optional or infrequently used properties would be better stored as Metadata.

If you do wish to allow developers to extend either Resource or Metadata objects, simply add `additionaProperties: true` to the Schema.

# Removing Schemas

You can delete a Schema from a Namespace's Resources or Metadata at any time. You do this by calling issuing an `http DELETE https://<endpoint>/<stage>/<namespace>/schema/<resource | metadata>` request or using the client `delete_schema()` method. Please note that for a short period of time (dictated by the API's `SCHEMA_VALIDATION_REFRESH_HITCOUNT`), schemas will still be validated.
