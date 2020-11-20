# Logging & Monitoring

AWS Data API's are delivered through a variety of AWS services, each which have inbuilt logging and monitoring capabilities. The primary services covered in this section include:

* AWS API Gateway - Provides the HTTP front end for your Data API Stage. Each Stage is independently configured due to the need for differing CORS and custom domain settings, and so should be monitored separately from each other
* AWS Lambda - Provides the codebase for Data API's. There are 4 independent Lambda functions that implement the Data API Functionality, and each function is separately deployed per-stage to allow for environment level upgrades and scaling. These include:
	* `AwsDataApi-<stage>` - Provides to overall compute functionality for hosting a Data API stage, connecting to back end data sources, and provisioning and hosting Namespaces.
	* `AwsDataApi-<stage>-Understander` - Used to implement AI service based metadata extraction features which are access asyncronously from the `/understand` URI.
	* `AwsDataApi-<stage>-Provisioning` - Used to implement the provisioning workflow, which is also asyncronous due to the need to create DynamoDB tables, indexes, Streams, Firehose Delivery Streams, and so on.
	* `AwsDataApi-<stage>-EsIndexer` - Implements the ElasticSearch indexing workflow, which creates the associated ES Domains on the provided ES cluster, and consumes the DynamoDB Stream for each Namespace's Resource & Metadata tables and generates indexing documents.
* DynamoDB - Provides storage for Data API Resources & Metadata, as well as DynamoStreams for the change log

## Logging

AWS Lambda automatically logs to CloudWatch logs using a LogGroup based upon the function name. The Log Group name is set automatically, and has name `/aws/lambda/<function name>`. Therefore, when attempting to review logs for a given Data API Stage and activity, you must choose the correct Log Group.

## Setting Log Levels

By default, Data API's will log `INFO`, `WARNING`, and `ERROR` messages, which are only the most essential events that will be logged. This will include all application level Warnings and Errors, as well as events such as new Namespace creations, refreshes of Data API caches due to configuration updates, and so on. You can also set the log level to `DEBUG` by updating the specific Lambda Function for an activity and Stage's environment variable `LOG_LEVEL`:

[[/doc/lambda-env-var.png|lambda-env-vars]]

When setting DEBUG logs, you will see all procedural annotations from the code, as well as all method invocation signatures and arguments. For example:

[[/doc/debug-log-example.png|lambda-debug-example]]


## Monitoring

Data API's leverage a serverless architecture to limit the need for operational intervention, and each tier of implementation is highly available and fault tolerant within a region. Specific to data storage, Data API storage has been configured to support automatic scaling and Point in Time Recovery (PITR). A full monitoring guide for serverless applications is beyond the scope of this documentation, but we recommend that you monitor and alarm on the following conditions to best support Data API's:

* __Availability__
	* API Gateway: HTTP 4xx and 5xx response codes
	* AWS Lambda: Function Timeout, Errors
	* DynamoDB: Throttling events
* __Performance__ - based upon anomaly detection type alarms above 2 stddev.
	* API Gateway: Latency
	* AWS Lambda: Duration
	* DynamoDB: SuccessfulRequestLatency for both TableOperation and StreamLabel

### Additional Resources

* [Monitoring Serverless Applications](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-monitoring.html)

## AWS X-Ray Tracing

AWS Data API's includes support for AWS X-Ray, a distributed tracing service which helps developers analyze and debug production, distributed applications, such as those built using a microservices architecture. With X-Ray enabled, you can see a dependency graph for all calls and AWS Services involved in AWS Data API's. This will allow you to see your most expensive requests, and to potentially tune your application (though no changes should be required).

To enable X-Ray, you need to deploy Data API's with the `--enable-xray` option, which will inject the following configuration into `.chalice/config.json`:

```
"XRAY_ENABLED": true,
"AWS_XRAY_CONTEXT_MISSING": "LOG_ERROR",
"AWS_XRAY_TRACING_NAME": "AwsDataAPI-<stage>"
```

* `XRAY_ENABLED` - Flag turning on X-Ray patching of the boto3 SDK
* `AWS_XRAY_CONTEXT_MISSING` - tells the X-Ray SDK what to do if an existing Trace Context isn't already manually opened by the codebase. Log Error will simply let you know that a tracing context has been created.
* `AWS_XRAY_TRACING_NAME` - tells AWS X-Ray what name to use for the X-Ray Context. You will use this name within the X-Ray Service to view the call graph and performance.

When correctly activated, you will then be able to see a service map similar to the below in the AWS X-Ray Console:

[[/doc/xray.png|example xray trace]]

Please note that X-Ray does create a small performance overhead to execution during runtime, and so should only be turned on periodically in Production workloads. When Data API's is deployed with X-Ray support, you can simply change the value of `XRAY_ENABLED` to `false` in the Data API Lambda function configuration:

[[/doc/xray-change-env.png|changing xray trace]]