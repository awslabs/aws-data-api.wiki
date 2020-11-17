There are several operations within Data API Stages that affect overall system behaviour and which are separately secured from Resource or Metadata operations.

## Creating Stages

Data API's are configured with default `Stages` of `Dev`, `Test`, and Production resides at Stage `/`, and as you can see are intended to support your application lifecycle within a single account. You can create new `Stages` based upon your environment requirements using the AWS Console, CLI, or SDK's.

To deploy a Stage, simply run the following command after you've cloned the Github repository:

```
chalice deploy --stage <stage name>
```

## Endpoint & Stage Discovery

Every deployed Data API is able to provide an inventory of all the deployed stages, for the purposes of endpoint discovery. To use the discovery API, simply access any API's `/data-apis` resource. All Data API stages in a given account will return the same data, so it doesn't matter which one you use.

For example:

```
http GET https://<myapi-stage>/data-apis

HTTP/1.1 200 OK
...

{
    "dev": "https://dm8906f6ae.execute-api.eu-west-1.amazonaws.com",
    "test": "https://txcoxv32dh.execute-api.eu-west-1.amazonaws.com"
}
```

Either of the returned endpoint addresses can be used to access the `/data-apis` resource.

## Provisioning a new Namespace

In order to create a new API Namespace, you must possess rights to perform `PUT https://<api-guid>/<stage>/<namespace>/provision`. Provisioning a new API requires several arguments in order to correctly expose your service, including:

* The 'name' of the Namespace - this is usually something simple like 'preferences' or 'customer'
* The 'primary key' for the Namespace - this is an Attribute that must be provided in every call to the Data API and whose value uniquely identifies every `Resource` or `Metadata` item.

For example, an HTTP request to provision new 'Customer' Data API in Dev stage would look like this:

```
http PUT https://<myapi-stage>/customer/provision
{
	"PrimaryKey":"CustomerID"
}
```

You can signficantly modify the behaviour of an API Namespace by adding additional configuration properties, including:

| Property | Default | Details |
| -------- | ------- | ------- |
| `TableIndexes` | None | Attribute Names from `Resources` that should be automatically indexed |
| `MetadataIndexes` | None | Attribute Names from `Metadata` that should be automatically indexed |
| `DeleteMode` | Soft | Deletes can be made as 'soft' deletes, meaning that they can be undone via the `restore` operation, or as 'tombstone' deletes which are hard deletes that leave a permanent record of their deletion. Please see [Deleting and Restoring](DeletingAndRestoring) for more detail. |
| `AllowRuntimeDeleteModeChanges` | False | This setting governs whether you allow the caller to a `DELETE` operation to modify the `DeleteMode` at runtime. For example, can someone perform a 'soft' deletion when Tombstoning is activated. |
| `NonItemMasterWritesAllowed` | True | Setting which governs whether clients can update records with an Item Master set. See [Item Masters](ItemMasters) for more information.|
| `StrictOCCV` | True | Setting which requires clients to provide the ItemVersionID which they are attempting to update, thereby implementing Strict Optmistic Concurrency support.|
| `CatalogDatabase` | data-api| The name of the Database in AWS LakeFormation/Glue to be used for all API Namespace bindings |
| `CrawlerRolename` | None | The IAM Role Name to be used by the LakeFormation Crawler for data lake integration. See [security configuration](Security) for IAM Role Details. |
| `SchemaValidationRefreshHitcount` | 1000 | For API Namespaces with Schemas applied, this number dictates how many objects will be validated before the Schema will be refreshed from the Namespace Metadata store. See [Schemas](Schemas) for more information. |
| `StorageEncryptionKMSKeyARN` | None | The encryption Key ARN from KMS which should be used for at-rest encryption. |


## Adding Data API Integrations

Data API's can be enhanced with other AWS Services to provide specific features, such as Natural Language Search Functionality, and Relationship Graphs.

### Natural Language Search with ElasticSearch

Out of the box, Data API Namespaces provide search functionality direction from their internal data stores, allowing you to search for any Attribute stored in the system. Through the use of `TableIndexes` and `MetadataIndexes`, you can radically scale these searches. However, you can also add support for ElasticSearch to a Data API by calling the `/provision` operation for a namespace with the following parameters:

| Property | Default | Details |
| -------- | ------- | ------- |
| `ElasticSearchDomain` | None | The endpoint address of the ElasticSearch domain to be used for search indexing|
| `FirehoseDeliveryIamRoleArn` | None | The IAM Role that allows Kinesis Firehose to write to your ElasticSearch cluster |
| `FailedIndexRecordBucket` | None | The bucket which should be used to deliver Data API delta change records if they cannot be ingested into ElasticSearch |


### Relationship Graph with Amazon Neptune

Data API resources all possess a natural `PrimaryKey` attribute, and are assigned an ARN by the Data API engine. You can use this attribute to create natural links between entities that can be read by your application, or you can alternatively use `References` (see [Working with Resources, Metadata, and References](ResourcesMetadataReferences)). References allow you to create an arbitrary graph of relationships between any number of Resources, and attached Metadata properties to those relationships. You can then query the relationship graph with operations `/downstream`, and `/upstream` to perform inbound and outbound lineage searches of a specified depth.

To configure relationship graph support, call `/provision` with the following parameters:

| Property | Default | Details |
| -------- | ------- | ------- |
| `GremlinAddress` | None | Specify gremlin address as `<hostname>:<port>` without any protocol designation. |

## Dropping an API Namespace

It is of course possible to drop an API Namespace as an Administrator, which will cause AWS Data API's to create an export to Amazon S3. This step can be suppressed by an Administrator, but is not recommended:

To drop an API Namespace, simply call:

`http PUT https://<myapi-stage>/<namespace>/drop`

if you wish to suppress the final export to S3, add parameter:

`{"DoFinalExport":False}`

When called, by default AWS Data API's will export your `Resources` and `Metadata` as DynamoDB Backups, and drop internal storage.

## Under the Hood

All Data API configuration is managed through a single DynamoDB table, called `AwsDataApi`. This table is organised with the Partition Key of `api`, and Sort Key of `type`. This table leverages a pattern called Attribute Overloading, which when combined with Global Secondary Indexes, creates [extremely flexible](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-gsi-overloading.html) table lookups. In the Data API configuration, the `api` value is always the Namespace for a given API, and there are several `type`s of records stored in the configuration:

* `ApiMetadata`: Stores the configuration settings for an given Namespace
* `JsonSchema-Resource`: Stores the `Resource` JSON Schemas used for object validation
* `JsonSchema-Metadata`: Stores the `Metadata` JSON Schemas used for object validation

### `ApiMetadata`

The API Metadata stores all runtime configurations and allows Data API's to perform background, asyncronous updates to the definition of API's. In general, all provisioning exercises follow the workflow of:

1. Update the `ApiMetadata` configuration values
2. Instruct the Data API to unload it's Namespace cache for the modified data type
3. Load the Data API Namespace into memory on next access, which will
	* Validate the structure of the DynamoDB storage and streams for all Resource & Metadata tables
	* Validate the configuration of Firehose based workflows for sending data to ElasticSearch
	* Validate the configuration of AWS Glue Crawlers and Catalog registries

The following is an example of the structure of an `ApiMetadata` entry, for an object called `MyItem` in Stage `dev`, located in Dublin Ireland (`eu-west-1`):

```
{
  "api": "MyItem-dev",
  "type": "ApiMetadata",  
  "AllowRuntimeDeleteModeChange": true,
  "CatalogDatabase": "data-api",
  "CrawlerRolename": "glue-role",
  "DataType": "MyItem-dev",
  "DeleteMode": "tombstone",
  "DeployedAccount": "0123456789012",
  "GremlinAddress": "mygremlinendpoint.eu-west-1.neptune.amazonaws.com:8182",
  "LastUpdateAction": "update",
  "LastUpdateDate": "2020-11-06 15:42:55",
  "LastUpdatedBy": "System",
  "MetadataIndexes": "CostCenter=string",
  "NonItemMasterWritesAllowed": true,
  "PrimaryKey": "id",
  "region": "eu-west-1",
  "Resources": [
    {
      "name": "EsIndexer_role",
      "resource_type": "iam_role",
      "role_arn": "arn:aws:iam::0123456789012:role/AwsDataAPI-MyItem-dev-EsIndexer",
      "role_name": "AwsDataAPI-MyItem-dev-EsIndexer"
    },
    {
      "lambda_arn": "arn:aws:lambda:eu-west-1:0123456789012:function:AwsDataAPI-MyItem-dev-EsIndexer",
      "name": "EsIndexer",
      "resource_type": "lambda_function"
    },
    {
      "name": "api_handler_role",
      "resource_type": "iam_role",
      "role_arn": "arn:aws:iam::0123456789012:role/AwsDataAPI-MyItem-dev-api_handler",
      "role_name": "AwsDataAPI-MyItem-dev-api_handler"
    },
    {
      "lambda_arn": "arn:aws:lambda:eu-west-1:0123456789012:function:AwsDataAPI-MyItem-dev",
      "name": "api_handler",
      "resource_type": "lambda_function"
    },
    {
      "name": "rest_api",
      "resource_type": "rest_api",
      "rest_api_id": "dm8906f6ae",
      "rest_api_url": "https://dm8906f6ae.execute-api.eu-west-1.amazonaws.com/dev/"
    }
  ],
  "SearchConfig": {
    "DeliveryStreams": {
      "Metadata": {
        "DestinationDeliveryStreamARN": "arn:aws:firehose:eu-west-1:0123456789012:deliverystream/AwsDataAPI-MyItem-dev-ES-Metadata",
        "SourceStreamARN": "arn:aws:dynamodb:eu-west-1:0123456789012:table/MyItem-dev-Metadata/stream/2019-05-30T14:24:03.342"
      },
      "Resource": {
        "DestinationDeliveryStreamARN": "arn:aws:firehose:eu-west-1:0123456789012:deliverystream/AwsDataAPI-MyItem-dev-ES-Resource",
        "SourceStreamARN": "arn:aws:dynamodb:eu-west-1:0123456789012:table/MyItem-dev/stream/2019-05-30T14:17:45.238"
      }
    },
    "ElasticSearchDomain": {
      "ARN": "arn:aws:es:eu-west-1:0123456789012:domain/data-lake",
      "DomainId": "0123456789012/data-lake",
      "ElasticSearchEndpoint": "https://vpc-data-lake-l2o4lui4xbsq7doslutlzeyqoy.eu-west-1.es.amazonaws.com"
    }
  },
  "SearchSetup": {
    "ElasticSearchDomain": "data-lake",
    "FailedSearchIndexRecordBucket": "meyersi-ire",
    "FirehoseDeliveryIamRoleARN": "arn:aws:iam::0123456789012:role/firehose_delivery_role"
  },
  "Stage": "dev",
  "Status": "ACTIVE",
  "StorageHandler": "dynamo_data_api",
  "StorageTable": "MyItem-dev",
  "StrictOCCV": "false",
}
```

## Uninstalling Data API's

Should you wish to remove Data API's from an account, you can simply sign in as an administrative user for that account, and export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `SESSION_TOKEN` if required. With your `AWS_REGION` set to where Data API's are deployed, you can then issue command:

`chalice delete`

This will drop all the Chalice managed infrastructure that makes up Data API's, including:

* CloudFront Distributions used for private domains
* API Gateways used for hosting the Data API
* Lambda functions implementing Data API features

However, it will not delete:

* Underlying Data API storage either for administration, configuration, or namespaces
* The AWS Glue Catalog Databases and associated tables
* AWS Glue Crawlers
* Firehose Delivery Streams for ElasticSearch
* Additional IAM Roles you created to enable access to other resources.