Data API's have been designed to provide very high avialability and scalability, enabling you to use them across many application tenants within your business. For example, business often have separate 'Customer' databases which are eventually consistent with each other, but may have different ID schemes and which create complex data integration challenges in your Data Lake. With Data API's, all of these applications can use the same back end API, even if they continue to store data with a different ID scheme, or different structure. These applications can then take advantage of ItemMasters which facilitate data convergence over time.

## What is an ItemMaster?

An ItemMaster is a record that is considered the 'Master' for one or more other Items within an API. They don't have to share any information, and an unlimited number of Items can point to a single Master. 

## Data API behaviour with ItemMasters

So why would you set an ItemMaster? ItemMasters allow your Data API consumers to change their behaviour, by notifying them that 'their' record is no longer the most current and up to date version. Clients can then take programmatic steps to deal with this information, based upon their own business logic and implementation.

### Querying for ItemMaster information

When a client queries for a `Resource`, it can add parameters that allow it to understand whether the there is a Master for the Item overall. It does this by adding the `ItemMaster` parameter to the base `GET` request:

```
http GET https://<myapi-stage>/customer/123?ItemMaster="(include | prefer)"
```

or in the SDK by setting the ```prefer_master="(include | prefer)"``` option.

When using the `include` option, or in the client `parameters.ITEM_MASTER_INCLUDE` constant, this will result in the query for the `Resource` to now *also* include the ItemMaster Item:

```
http GET https://<myapi>.data-api.amazonaws.com/dev/customer/123?ItemMaster=include
HTTP 200
{
	"Item: {
		"Resource": {
			"Resource Attributes"...			
		},
		"Metadata": {
			"Metadata Attributes"...
		}
	},
	"Master": {
		"Resource": {
			"Resource Attributes"...			
		},
		"Metadata": {
			"Metadata Attributes"...
		}
	}
}
```

The application can now check if the response includes a `Master`, and implement business logic accordingly.

Alternatively, application may only wish to work with the ItemMaster, and proactively retire non-ItemMaster Items. In this case, they can ask for the `GET` request to only return the ItemMaster:

```
http GET https://<myapi-stage>/customer/123?ItemMaster=prefer
HTTP 200
{
	"Master": {
		"Resource": {
			"Resource Attributes"...			
		},
		"Metadata": {
			"Metadata Attributes"...
		}
	}
}
```

Please note that in this case, while Item ID `123` was requested, this is not the Item that is returned, which can be inspected by the client.

### Updating non-ItemMaster Items

When [configuring](Administration) a new Namespace, you can set property `NonItemMasterWritesAllowed `, which is `True` by default. If enabled, when a client updates an Item that has an ItemMaster id set, their operation will succeed, but will include an additional response element:

```
{"Warning": 
	{
		"Message": "Updated Non Item Master",
		<NamespacePrimaryKey>: <id of the updated item>,
		"ItemMasterID": <id of the master>
	}
}
```

Clients should always inspect the successful response from an `HTTP PUT` or `client.put_resource()` request for ItemMaster advisory notices.

If `NonItemMasterWritesAllowed` is set to `False`, then an attempt to update a `Resource` that has an `ItemMasterID` assigned will result in `HTTP 400 - InvalidArgumentsException`. Metadata can continue to be updated on non-ItemMaster Items.

## Determining which Item should be Master

Determining which Item among many should be marked as the Master is outside the scope of AWS Data API's. Giweverm tge [Glue FindMatches ML Transform](https://docs.aws.amazon.com/glue/latest/dg/machine-learning.html) can be used to find duplicates within your Namespace tables and integrate with the `/ItemMaster` operation.

## Setting an ItemMaster in a Data API

ItemMasters are applied to a `Resource`, and can be set using the following operation:

```
http PUT https://<myapi-stage>/customer/ItemMaster
{
	PrimaryKey: <Item Primary Key>,
	ItemMasterID: <Primary Key Value of the Master Item>
}
```

or through the SDK: `client.set_item_master(item_id=?, item_master_id=?)`. Please note that you can change an Item's Master record through the same API.

## Removing an ItemMaster link

ItemMasters can be removed from Items as easily as they are set, and use the same API operation with the HTTP `DELETE` verb:

```
http DELETE https://<myapi-stage>/customer/ItemMaster
{
	PrimaryKey: <Item Primary Key>,
	ItemMasterID: <Primary Key Value of the Master Item>
}
```

or

`client.remove_item_master(item_id=?, item_master_id=?)`

Please note that if you supply an invalid ItemMasterID, you will get an `HTTP 400 - InvalidArgumentsException`, and if you use this API request on a `Resource` that doesnt have an ItemMaster specified, you'll receive an `HTTP 204` or `False` response.
