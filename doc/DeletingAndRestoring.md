Data API's have several unique features to enable to do work with data that should be removed from the system:

## Deleting and Restoring

Deletes in Data API's are 'soft' by default, meaning that `Resources` are simply marked as deleted and will no longer be usable within the API. This also means that you can `/restore` them from a deleted state, and all Data and Metadata will be usable again.

### Deleting a Resource

You can delete a `Resource` from the system using the following operation:

```
http DELETE https://<myapi-stage>/customer/123
```

or

```
http DELETE https://<myapi-stage>/customer
{
	"CustomerID":123
}
```

from the Data API SDK's, this is implemented as a simple resource delete:

`client.delete_resource(data_type='customer', item_id=123)`

In both of these operations, you can supply an optional parameter `DeleteMode`, which may change the default behaviour of the deletion. For example, if you have configured 'Soft' deletes on the Namespace, you can add `DeleteMode=Tombstone` (or `delete_mode=params.DELETE_MODE_TOMBSTONE` in the sdk's) to force a Tombstone deletion. Please note that your ability to use this parameter is governed by [Administrative](Administration) permissions for the Namespace (`AllowRuntimeDeleteModeChanges=True`). If this parameter is set of `False` (the default) then the delete operation will fail with an `HTTP 400 - InvalidArgumentsException`.

### Deleting Metadata

You can also choose just to delete `Metadata` for an Item by including the `Metadata` stub argument as an empty list, or by calling the `client.delete_metadata(data_type=?, item_id=?)` method:

```
http DELETE https://<myapi-stage>/customer/123
{
	"Metadata":[]
}
```

### Restoring

Restoring items that have been soft deleted is a simple request:

```
http PUT https://<myapi-stage>/customer/123/restore
```

If the item was previously 'Soft' deleted, then this will return `HTTP 200 - OK` and you will be able to retreive the `Resource` and its `Metadata`. However, if it was Tombstone deleted, then you will receive an `HTTP 404 - ResourceNotFound` response.

## Removing Attributes from Resources or Metadata

You can also remove individual Attributes from an Item, including both `Resource` or `Metadata` attributes. In the SDK, you simply use the `client.delete_attributes(id, resource_attributes=[], metadata_attributes=[])` method, and with the pure HTTP interface, use:

```
http DELETE https://<myapi-stage>/customer/123
{
	"Resource":[],
	"Metadata":[]
}
```

You can supply either `Resource` or `Metadata`, and only those Attributes that are in the provided List will be removed. Please **NOTE** that this operation is not reversible and Attributes cannot be restored.

## Tombstone Deletion

'Tombstone' Deletion is a special delete mode that provides for hard deletes that are not recoverable. However, they also leave behind a deletion marker (the 'Tombstone') that allows you to prove that an Item has been deleted. When your `Namespace` `DeleteMode` is set to `Tombstone`, then a deletion will result in:

* All `Metadata` being hard-deleted
* All `References` being cleared
* All `Resources` being Tombstoned

Please note that Tombstone deletes are not recoverable and `/restore` operations will fail with an `HTTP 400 - ResourceNotFoundException`.