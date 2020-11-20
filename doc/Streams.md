# Streams Integration with Data API's

Each Data API Namespace implements separate storage for Resources & Metadata, which allows for independent indexing, scaling, and schema validation. These tables are named for the Namespace and Stage - in format `<namespace>-<stage>`. So for the Customer Namespace in Stage Dev, we will see two tables: `Customer-dev` for Resources, and `Customer-dev-Metadata` for Metadata.

## DynamoDB Streams

Each of these DynamoDB tables automatically have [DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html) configured, which exposes every modification to an Item in the table through a streaming interface and which is retained for 24 hours. Each stream is uniquely identified by the Table Name through an Amazon Resource Notation (ARN) ID. For example, for the Customer Namespace in Stage `dev`, deployed in `eu-west-1`, we will see 2 DynamoDB Streams:

* `arn:aws:dynamodb:eu-west-1:012345678901:table/Customer-dev/stream/2020-03-09T10:36:09.140`
* `arn:aws:dynamodb:eu-west-1:012345678901:table/Customer-dev-Metadata/stream/2020-03-09T10:39:05.701
`

The ARN includes the service name (`dynamodb`), the region (`eu-west-1`), the Account Number in which Data API's is deployed (`012345678901`), the Table Name, as well as the creation date and time. You can view the Stream information at any time by calling the `/endpoints` URI, for example:

```
http GET https://<api id>.execute-api.eu-west-1.amazonaws.com/<stage>/<namespace>/endpoints
HTTP/1.1 200 OK

{
    "Elasticsearch": "https://vpc-data-lake-l2o4lui4xbsq7doslutlzeyqoy.eu-west-1.es.amazonaws.com",
    "GraphURL": "aws-data-api-lineage.crpngd5qgxik.eu-west-1.neptune.amazonaws.com:8182",
    "MetadataStreamARN": "arn:aws:dynamodb:eu-west-1:012345678901:table/MyItem-dev-Metadata/stream/2019-05-30T14:24:03.342",
    "MetadataTableARN": "arn:aws:dynamodb:eu-west-1:012345678901:table/MyItem-dev-Metadata",
    "ResourceStreamARN": "arn:aws:dynamodb:eu-west-1:012345678901:table/MyItem-dev/stream/2019-05-30T14:17:45.238",
    "ResourceTableARN": "arn:aws:dynamodb:eu-west-1:012345678901:table/MyItem-dev"
}
```

The Stream contents are configured to contain `NEW_AND_OLD_IMAGES`, which will contain all of the data for an updated Item from the table both before and after a change is made. Each Stream Event has the following structure:

```json
{
  "Records": [
    {
      "eventID": "1",
      "eventVersion": "1.0",
      "dynamodb": {
        "Keys": {
          ...
        },
        "NewImage": {
          ...
        },
        "OldImage" : {
        	...
        },
        "StreamViewType": "NEW_AND_OLD_IMAGES",
        "SequenceNumber": "<seq>",
        "SizeBytes": <size>
      },
      "awsRegion": "<region>",
      "eventName": "INSERT | MODIFY | DELETE",
      "eventSourceARN": "<stream ARN>",
      "eventSource": "aws:dynamodb"
    },
    ...
  ]
}
```

This Event includes:

* `Records` - List of changes made to individual Items in the underlying table
	* DynamoDB change Record
		* `eventID` - The system assigned ID of the change
		* `eventVersion` - Currently set to `"1.0"`
		* `dynamoDB` - DynamoDB specific information
			* `Keys` - Container for the Primary and Sort Key information associated with the table. For Data API, this will inlude only a single value, which is the name and value of the Namespace primary key
			* `NewImage` - The structure of the Item after the modification was applied. Empty for Deletes
			* `OldImage` - The structure of the Item before the modification was applied. Empty for Inserts
			* `StreamViewType` - set to `NEW_AND_OLD_IMAGES` by Data API's
			* `SequenceNumber` - the monotonically increasing sequence number from the table journal for the DDB table
			* `SizeBytes` - the size of the modification Event record
		* `awsRegion` - the Region in which the modification was processed. Always the current region unless Global Tables has been manually configured for the Namespace and Stage
		* `eventName` - the type of operation performed
		* `eventSourceARN` - the ARN of the underlying DynamoDB Stream
		* `eventSource` - always `aws:dynamodb`

## Creating Streaming Applications from Data API Streams

You can create new applications that direclty consume these change streams as required. Please consult the [DynamoDB/Lambda implementation guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.html) for more information.