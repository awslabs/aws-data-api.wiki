# AWS Data API's - [BETA]

AWS Data API's give you the ability to create data oriented application API's that deliver the speed, scalability, reliability, and security of a sophisticated NOSQL platform with zero coding or configuration, and no servers to manage. In seconds, you can create a new Data API Namespace that includes strong data models, natural language search, and sophisticated data lineage tracking, presented as an HTTPS REST API.

Data API's can provide application developers with a powerful new way to build services, replacing complex back-end infrastructure of database clusters and data modelling with a simple to use, document oriented API. It also unifies your application data models with a data lake, offering native integration of your data without the need for periodic ETL processes.

## What is a Data API?

AWS Data API's are provisioned within your AWS Account, and expose an HTTPS REST API that support multiple environments - through 'Stages' such as 'Development', 'Test', and 'Production'. You can create any number of Stages based upon your delivery architecture, or alternatively can place stages in different accounts.

A Data API is provisioned within your account, and provides a fully managed and highly available endpoint within a single AWS region, such as `https://<api-guid>.data-api.<region>.amazonaws.com`, where `api-guid` is a globally unique ID for all API's in an AWS `<region>`. Individual stages are supported through the endpoint URL, such as:

| Stage | URL |
| ----- | --- |
| Dev  | `https://<api-guid>.data-api.<region>.amazonaws.com/dev` |
| Test  | `https://<api-guid>.data-api.<region>.amazonaws.com/test` |
| Prod  | `https://<api-guid>.data-api.<region>.amazonaws.com/` |

You can also use custom domains, apply custom routing rules, and inject CORS restrictions. Data that is stored within a Data API is only stored within the AWS Region specified, and you use standard AWS IAM to grant access to your API paths via OAuth2.

Data API's follow a [HATEOAS](https://en.wikipedia.org/wiki/HATEOAS) structure, meaning that HTTP verbs are used to represent the type of operation you want to perform:

| HTTP Verb | Operation |
| --------- | --------- |
| `GET`, `HEAD` | Retrieves data from a Data API Namespace |
| `PUT`, `POST` | Modifies data in a Data API |
| `DELETE` | Deletes data from a Data API |

Please note that other HTTP Verbs are not supported and will raise an Authentication error from the API stage.

## [Resources & Metadata](ResourcesMetadataReferences)

Data API's offer you the ability to perform sophisticated operations against data that you define within a 'Namespace', which is can be anything that your application requires to implement its functionality. Namespaces are analogous to document databases that may represent a schema, but give you the ability to store not just core business data, but Metadata which is independent of your business data. Core business data is referred to by Data APIs as `Resources`, while `Metadata` is just that - separate properties that refer to a `Resource` but which have a different structure. Data API's offer you the ability to apply a JSON Schema to both `Resources` and `Metadata` independently - or not at all. This means you have nearly unlimited freedom with how you model and govern your data.

## What can a Data API do?

Data API's store `Resources` and `Metadata` within a `Namespace`, which is the single canonical name for a group of related data. Namespace can be whatever you want, and can be analogous to simple, single-table models, or arbitrarily complex document models. You can create and delete Namespaces directly from the API Stage itself, as well as create and read properties:

|Operation|HTTP Method|Data API Service Path|
|---------|-----------|---------------------|
|Provision a new API Namespace in the Stage|PUT|`https://<myapi-stage>/$namespace/provision`|
|Show all API Namespaces provisioned in the Stage|GET|`https://<myapi-stage>/namespaces`|
|Show all Data API's deployed in your Account |GET|`https://<myapi-stage>/data-apis`|

Once created, you can work with Namespaces directly:

|Operation|HTTP Method|Data API Service Path|
|---------|-----------|---------------------|
|Get Namespace Metadata|GET|`https://<myapi-stage>/$namespace/info`|
|Create Namespace Metadata|PUT|`https://<myapi-stage>/$namespace/info`|
|Get information about storage in use|GET|`https://<myapi-stage>/$namespace/usage`|
|Paginate items in a Data API|GET|`https://<myapi-stage>/$namespace/list`|
|Search for a Data Item|PUT|`https://<myapi-stage>/$namespace/find`|
|Get Information about Data Streams|GET|`https://<myapi-stage>/$namespace/stream`|
|Get a `Resource` Schema | GET | `https://<myapi-stage>/$namespace/schema/Resource`|
|Get a `Metadata` Schema | GET | `https://<myapi-stage>/$namespace/schema/Metadata`|
|Show all endpoint information used by an API|GET|`https://<myapi-stage>/$namespace/endpoints`|
|Create or Update a Schema Definition|PUT|`https://<myapi-stage>/$namespace/schema`|
|Export data to S3|PUT|`https://<myapi-stage>/$namespace/export`|

You can then work with `Resources` and `Metadata` within the Namespace, with the following operations:

|Operation|HTTP Method|Data API Service Path|
|---------|-----------|---------------------|
|Create or Update Resources, Metadata, and References|PUT|`https://<myapi-stage>/$namespace`|
|Check if a Resource exists|HEAD|`https://<myapi-stage>/$namespace/$id`|
|Fetch a Data Item|GET|`https://<myapi-stage>/$namespace/$id`|
|Delete a Data Item|DELETE|`https://<myapi-stage>/$namespace/$id`|
|Un-delete a Data Item|PUT|`https://<myapi-stage>/$namespace/$id/restore`|
|Retrieve `Metadata`|GET|`https://<myapi-stage>/$namespace/$id/meta`|
|Create an Item Master|PUT|`https://<myapi-stage>/$namespace/ItemMaster` |
|Find all data Items derived from a given Item|PUT|`https://<myapi-stage>/$namespace/$id/downstream`|
|Find all data Items that refer to a given data Item|PUT|`https://<myapi-stage>/$namespace/$id/upstream`|
|Run AI powered metadata enrichment|PUT|`https://<myapi-stage>/$namespace/$id/understand`|


## FAQ

__Q: What security is provided for a Data API?__

AWS Data API’s are exposed as HTTP API’s which can be secured through AWS IAM. This means that you can create policies that secure API’s using OAuth2.0, and Data API’s support both SAML and OpenID identity federation to your directory infrastructure. On the backend, all service communication is performed over HTTPS, and you can optionally choose to encrypt your data tables and streams with encryption keys stored in the AWS Key Management Service (KMS). Click [here](Security) for more information.

__Q: Do Data API's support Fine Grained Access Controls (FGAC)?__

Yes. Data API’s support data type and action level security through OAuth2 policies, which means that you can easily grant read-only vs read-write access to your customers on a type-by-type basis. You can then use scope-down policies for a given API to restrict certain users to only specific attributes or Items within the API. Click [here](Security) for more information.

__Q: Are Data API’s an application service, or for analytics?__

Both! Data API’s expose an HTTP REST API which makes it easy to integrate with applications, and you can download the OpenAPI specification for your Data API from the AWS console. However, the structure of your Data API’s are also exposed through AWS Glue Data Catalog, which means that you can build analytics applications directly against your master data, or you can export data from your API to Amazon S3. Have a look at [Data Lake Integration](DataLakeIntegration) for details.

__Q: How can I mirror my application RDBMS data into a Data API?__

The AWS Database Migration Service (DMS) supports both one-time and continuous replication from a relational database to a Data API. However, the intended use of Data API’s is to replace application RDBMS platforms, and instead allow multiple application tenants within a business to access a single API for a business data type. This then allows the [ItemMaster](ItemMasters) features to enable cross-business collaboration and data unification based upon the processing rules you determine.

__Q: How are business rules managed in a Data API Architecture?__

Data API’s themselves do not implement business rules, but instead simply allow highly available and scalable storage of structured and semi-structured business data. What data goes into Resources vs Metadata is entirely up to you as the data architect, and how you create business applications on top of Data API’s continues to be the responsibility of solution architects and developers. However, because Data API’s are integrated with AWS Step Functions, you can quickly create complex workflows that bring together multiple business data sources into a coherent business application. Also, Data API’s raise events for all changes made to data elements, allowing you to create powerful stream based business applications.


 