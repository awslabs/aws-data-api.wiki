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
{"PrimaryKey":"CustomerID"}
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