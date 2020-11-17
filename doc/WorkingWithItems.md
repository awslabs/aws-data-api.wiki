'Items' is the collective name for [Resources, Metadata, and References](ResourcesMetadataReferences) that are managed by Data API's. As mentioned in the overview, operations against Data API Items follow a [HATEOAS](https://en.wikipedia.org/wiki/HATEOAS) architecture, meaning that HTTP verbs are used to represent the type of operation you want to perform:

| HTTP Verb | Operation |
| --------- | --------- |
| `GET`, `HEAD` | Retrieves data from a Data API Namespace |
| `PUT` | Modifies data in a Data API |
| `DELETE` | Deletes data from a Data API |

This model provides us a powerful, cross platform mechanism to implement CRUD type operations at massive scale, just using HTTP. Resources, Metadata, and References are all handled by Data API's as JSON structures, making our 'database' fully serverless and able to scale without limit or capacity planning, but also not requiring that we perform traditional data modelling. The following operations can be performed against Items:

## Creating & Updating Items

In general, you create an update Items by `PUT`'ing them with a URL that indicates the value of their `PrimaryKey`, and using a JSON payload that matches the required Schema (if it has one!). There are two forms you can use to create or update Customer 123:

```
http PUT https://<myapi-stage>/customer/123
{
	"Resource": {
		"FirstName": "John",
		"LastName": "Doe",
		"MI": "F",
		"Salutation": "MR"
	}
}
```

or

```
http PUT https://<myapi-stage>/customer
{
	"Resource": {
		"CustomerID": 123,
		"FirstName": "John",
		"LastName": "Doe",
		"MI": "F",
		"Salutation": "MR"
	}
}
```

In the second example, note that the `CustomerID` Attribute is mandatory as it's not provided in the URL path.

You can perform the same API requests, but with Metadata:

```
http PUT https://<myapi-stage>/customer/123
{
	"Metadata": {
		"CostCenter": 9984,
		"DataLocale": NAMER"
	}
}
```

If successful, then a success [Response Code](ApiResponse) will be returned.

## Checking if Items Exist

If you need a very lightweight way to validate if an item exists, you can simply use a `HEAD` request against its ID:

`http HEAD https://<myapi-stage>/customer/123`

or with Query Parameters:

`http HEAD https://<myapi-stage>/customer?CustomerID=123`

This will return `HTTP 200` if the object exists, and `HTTP 404 - Not Found` if it doesn't. Please note that error response codes are represented by typed Exceptions in the DataAPI SDK's.

## Getting Resources by ID

To fetch the entire `Resource` item, you make an `HTTP GET` request, using either Query Parameters or the URL:

`http GET https://<myapi-stage>/customer/123`

or

`http GET https://<myapi-stage>/customer?CustomerID=123`

When successful, this request will return `HTTP 200 - OK` and the `Resource` body for the Item.

## Getting Metadata by ID

Similar to fetching Resources, you can get Metadata by ID using the `/meta` path, which does not support Query Parameters:

`http GET https://<myapi-stage>/customer/123/meta`

When successful, this request will also return `HTTP 200 - OK` and the `Metadata` body for the Item.

## Listing Items

You can grab large numbers of items from an API using the `/list` operation, which supports pagination:

```
http GET https://<myapi-stage>/customer/list?qp
```

Where supported query parameters (qp) include:

* `page_size` - The number of records to be returned from the request
* `last_token` - The value of the previous page's `last_token` value, which can be used to create contiguous pages. For example, doing 10 Item pagination with a Namespace whose primary key is `id`:

__Initial Page__

```
http GET https://<myapi-stage>/customer/list?page_size=10

HTTP 200 OK

{
    "Items": [{"id":1},{"id":2}...{"id":10}],
    "LastEvaluatedKey": {
        "id": "10"
    }
}
```

__Second Page__

```
http GET https://<myapi-stage>/customer/list?page_size=10&last_token=7150

HTTP 200 OK

{
    "Items": [{"id":11},{"id":12}...{"id":20}],
    "LastEvaluatedKey": {
        "id": "20"
    }
}
```

If you require ultra-high throughput list operations, then you can use parallel listing through the `segment` and `total_segments` parameters. These allow you to create multiple `/list` threads over separate http connections which will operate independently and return mutually exclusive data.

## Finding Items

Please see [Search](Search) for full detail.

## Deleting & Undeleting Items

Please see [Deleting & Restoring Items](DeletingAndRestoring) for full detail.

## AI Powered Metadata Extraction

There are examples of where `Metadata` needs to be extracted from Files which are related to `Resources` within an API Namespace. AWS Data API's support automated Metadata extraction through the `/understand` operation, which requires a link between a Resource and a file on S3 that contains the content to be used for Metadata resolution. For example:

`http PUT https://<myapi-stage>/customer/123/understand`

In this examnple, our `Resource` must contain an Attribute that contains a location on Amazon S3 - and by default it will look for an Attribute called `StorageLocation` if you don't provide one. If you wanted to reference another Attribute from your Resource (such as `FilePath`) that contained the link to S3, you would use:

```
http PUT https://<myapi-stage>/customer/123/understand
{"StorageAttribute":"FilePath"}
```

This request will return an `HTTP 200 - OK` if it was able to start the asynchronous Metadata extraction job, or an exception if it was unable to submit the job.




