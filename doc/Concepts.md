# AWS Data API Concepts and Terms

## AWS Data API

AWS Data API's are an Open Source project that helps you to create back-end, HTTPS REST JSON API's in seconds, that represent highly available and scalable data structures that are used to create your applications. Data API's build on the AWS [Chalice](https://github.com/aws/chalice) framework for simplicity of delivery and deployment. Each Data API can be installed into a single AWS Account, and exposes a single API Endpoint for each Stage that you configure.

## API Endpoints

Data API's are presented within an AWS Account and Region using a highly available AWS API Gateway HTTPS endpoint. Each Data API is assigned a random guid when installed in your AWS Account, and has a URL of the following form:

```
https://<api-endpoint>.data-api.<region>.amazonaws.com/<stage>/<namespace>
```

with the following properties:

* `api-endpoint` - The Unique ID assigned to the endpoint by AWS. This can be used to create a vanity CNAME within your Domain
* `region` - The AWS Region where the API is deployed
* `stage` - The Data API Environment Name
* `namespace` - The data domain managed by the Endpoint & Stage
 
## Stages

Data API's group data into `Stages`, which allow you to create environmental boundaries within a single AWS Account. Data API's provision `Namespaces` into `Stage` 'Dev' by default. `Stages` form part of the URL for a Data API. Please see [Administration](Administration) for more information.

## Namespace

A `Namespace` is a mechanism used by Data API's to keep your data elements separate from each other, and to allow you to create fine grained access control models using OAuth 2.0. Each Data API provides a highly avialable HTTP Endpoint within an AWS Region. You then create a `Namespace` for your data, which can be anything you want. You set configuration properties on each `Namespace` to govern system behaviour, and apply `Schemas` that restrict the structure of your data in the `Namespace`. Each `Namespace` will create 2 tables within your Data Lake, one for `Resources` and the other for `Metadata`. Please see [Administration](Administration) for more information.

## Schemas

`Schemas` are JSON Schemas that can be applied as configuration items within a `Namespace` to constrain the structure of a `Resource` or `Metadata`. Please see [Schemas](Schemas) for more information.

## Items, Resources, & Metadata

Please see [this page](ResourcesMetadataReferences) for detail on Items, Resources, and Metadata.