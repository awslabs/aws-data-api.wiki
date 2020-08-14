While Data API's do not support transactions, they do support concurrency control which will enable your applications to prevent incorrect concurrent changes to data elements.

## Item Versions

Every Resource is tracked with an `ItemVersion` which is incremented each time it is changed. This attribute is returned when you Get a Resource, but cannot be modified by you.

## Optimistic Concurrency Controls

An [Administrator](Administration) may configure Strict Optimistic Concurrency Control (`StrictOCCV`) on an API, which then requires that every [Update](WorkingWithItems) request include the `ItemVersion` attribute, that is incremented on each mutating request. This value is checked against the 'current' version in the Data API store prior to the update being applied, and if the version is found to differ from what you supply in your update, then a [ConstraintViolationException(ConditionalCheckFailed)](ApiResponses) is thrown with an `HTTP 409 - Conflict` response. This indicates that the data changed before you applied your updates, and you must set the correct version number by re-reading the state of the Resource before updating.

## Example

We can retrieve an item, and see that it returns an `ItemVersion` for both Resources & Metadata, and these may differ because they can be modified independently:

```
http GET https://dm8906f6ae.execute-api.eu-west-1.amazonaws.com/dev/MyItem/123

{
    "Item": {
        "Arn": "arn:aws:dapi:eu-west-1:887210671223:MyItem-dev:123",
        "Metadata": {
            "CostCenter": "9485",
            "ItemVersion": 10,
            "LastUpdateAction": "update",
            "LastUpdateDate": "2020-03-15 13:21:15",
            "LastUpdatedBy": "887210671223.AROA45EPAPR3Q7HLRS63S:AwsDataAPI-dev"
        },
        "Resource": {
            "ItemMasterID": "14",
            "ItemVersion": 48,
            "LastUpdateAction": "update",
            "LastUpdateDate": "2020-03-15 13:21:15",
            "LastUpdatedBy": "887210671223.AROA45EPAPR3Q7HLRS63S:AwsDataAPI-dev",
            "attr1": "value1-123",
            "attr2": "value2-123",
            "attr3": "value3-123",
            "attr4": "value4-123",
            "attr5": "value5-123",
            "id": "123"
        }
    }
}
```

The Metadata is at version 10, and the Resource at version 48. When `StrictOCCV` is configured, I must supply either version 10 or 48 with my `PUT` request:

```
http PUT https://dm8906f6ae.execute-api.eu-west-1.amazonaws.com/dev/MyItem
{"Resource":
	{
	    "ItemMasterID": "14",
	    "ItemVersion": 48,
	    "FirstName": "Bob",
	    "LastName": "Jones",
	    "City": "Seattle",
	    "State": "WA",
	    "Postcode": "value5-123",
	    "id": "123"
	}
}
```

Any other value will suggest that my update was based upon an alternative version of the Resource or Metadata and should be blocked.