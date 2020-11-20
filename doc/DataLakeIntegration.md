Data Lakes are an integral part of a modern Enterprise Architecture, and Data API's provide several key features to integrate API data with your Data Lake managed through AWS LakeFormation.

## LakeFormation Catalog Integration

Each API Namespace can store Resources and Metadata, both of which can have independent schemas applied for validation. When creating the Namespace, you can provide a `CrawlerRolename` which is the name of an IAM Role that has rights to read from Data API storage and to create Glue Crawlers and Catalog Entries (see [Security](Security)) for policy details.

Once you have provisioned a new API Namespace, Glue Crawlers will read the schema of of both `Resources` and `Metadata`, and create Glue Catalog Tables within the configured `CatalogDatabase` (see [Administration](Administration) for details).

Tables are created using the API Namespace and Stage, and have the form:

| Table | Contains |
| ----- | -------- |
| `<namespace>_<stage>` | `Resources` Structure and Items |
| `<namespace>_<stage>_metadata` | `Metadata` Structure and Items

So for example the Customer namespace in the Dev stage of your Data API would have tables `customer_dev` and `customer_dev_metadata` in the `data-api` database, unless you have configured a `CatalogDatabase` Namespace property.

These catalog tables allow you to query API data directly (read-only) through [Athena Federated Queries](https://aws.amazon.com/blogs/big-data/query-any-data-source-with-amazon-athenas-new-federated-query/).

## Athena Queries

You can query Data API tables at rest, as registered with the Glue Catalog by following this guide: https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-dynamodb.

## S3 Export

If you don't want to directly access API data from your data lake, or with to create copies of API data, you can use the `/export` operation:

```
http PUT https://<myapi-stage>/<namespace>/export
```

This request accepts the following arguments:

| Property | Default | Usage |
| -------- | ------- | ------- |
| `CatalogDatabase` | API Configured `CatalogDatabase` Property | Sets the destination Glue Catalog Database for the Exported S3 Path |
| `S3ExportPath` | None | The S3 prefix in which to create the exported files |
| `ExportJobDPU` | 5 | Sets the number of [Data Processing Units (DPU's)](https://docs.aws.amazon.com/glue/latest/dg/monitor-debug-capacity.html) used by AWS Glue to export data to S3 |
| `KMSKeyARN` | None | The KMS Key to use to encrypt files exported to S3 |
| `ReadPct` | 50 | The Percentage of the underlying Data API Storage to use for the Export Job |
| `LogPath` | None | The S3 prefix in which to store the export log files |
| `ExportType` | Data | Type of export requested. Can be (`Data`, `Metadata`, or `All`) |
| `SetupCrawler` | True | If this property is set to False a Glue Crawler will not be created |

This request will return an `HTTP 200 - OK` if the export job was submitted succesfully, or a `DetailedException` if the request failed. Once the export job has been completed a Glue Crawler will be run against the export location to create Glue Catalog Entries.

Table naming follows the convention above for API data integration, but includes the datetime of the export in the format `%Y-%m-%d %H:%M:%S`.