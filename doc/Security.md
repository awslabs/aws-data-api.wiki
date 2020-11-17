# Data API Security

## Encryption

When you provision a new API Namespace, you can supply a KMS Key to be used to encrypt the underlying DynamoDB storage for the Data API (both Resources and Metadata), and encryption using KMS keys is also available when you:

* Underlying DynamoDB Table Streams for Resources & Metadata
* Export API Namespace data to S3
* Configure Data API's to deliver data to ElasticSearch via Firehose (Delivery Streams will be encrypted)

## Optional IAM Roles

### Firehose Delivery Role

Your Data API obtains rights to push data into Kinesis Firehose, for the purposes of forwarding data into an Elasticsearch Service Domain, if one is configured. Before this can be setup, you must configure a Role that allows Firehose to write to Elasticsearch, and to write failed record batches to S3. 

The following CloudFormation definition can be used to create this role:

```
{
  "Type": "AWS::IAM::Role",
  "Properties": {
    "RoleName": "FirehoseDeliverToES",
    "Description": "Role allowing Kinesis Firehose to deliver data to Elasticsearch Service, create log entries, and write failed index documents to S3",
    "AssumeRolePolicyDocument": {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "Service": [
              "firehose.amazonaws.com"
            ]
          },
          "Action": [
            "sts:AssumeRole"
          ]
        }
      ]
    },
    "Policies": [
		{
		    "Version": "2012-10-17",
		    "Statement": [
		        {
		            "Sid": "VisualEditor0",
		            "Effect": "Allow",
		            "Action": [
		                "s3:GetAccessPoint",
		                "logs:DescribeLogStreams",
		                "s3:ListBucket",
		                "es:ESHttpDelete",
		                "es:ESHttpHead",
		                "logs:CreateLogStream",
		                "es:DescribeElasticsearchDomain",
		                "es:ESHttpPost",
		                "es:ESHttpPatch",
		                "es:DescribeElasticsearchDomains",
		                "s3:PutObjectAcl",
		                "logs:DescribeDestinations",
		                "logs:DescribeLogGroups",
		                "es:ESHttpGet",
		                "logs:CreateLogGroup",
		                "logs:PutLogEvents",
		                "firehose:DescribeDeliveryStream",
		                "s3:PutObject",
		                "s3:ObjectOwnerOverrideToBucketOwner",
		                "es:ListDomainNames",
		                "s3:ListAllMyBuckets",
		                "s3:PutObjectVersionAcl",
		                "es:GetCompatibleElasticsearchVersions",
		                "firehose:ListDeliveryStreams",
		                "es:ESHttpPut",
		                "es:ListElasticsearchVersions"
		            ],
		            "Resource": "*"
		        }
		    ]
		}
    ]
  }
}
```

### DataAPIGlueCrawlerRole

In order to allow for [Data Lake Integration](DataLakeIntegration), you must configure an IAM Role to be used by AWS Glue to crawl the underlying Data API storage tables, and then to write to the Glue Catalog. The following CloudFormation definition can be used to create this role:

```
{
  "Type": "AWS::IAM::Role",
  "Properties": {
    "RoleName": "DataAPICrawlerRole",
    "Description": "Role allowing Data API Crawlers to read Data API Storage and create Glue Catalog Entries",
    "AssumeRolePolicyDocument": {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "Service": [
              "glue.amazonaws.com"
            ]
          },
          "Action": [
            "sts:AssumeRole"
          ]
        }
      ]
    },
    "Policies": [
      {
        "Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
              "glue:GetResourcePolicy",
              "glue:GetTags"
            ],
            "Resource": [
              "arn:aws:glue:*:*:catalog/*",
              "arn:aws:glue:*:*:devendpoint/*",
              "arn:aws:glue:*:*:trigger/*",
              "arn:aws:glue:*:*:workflow/*",
              "arn:aws:glue:*:*:crawler/*",
              "arn:aws:glue:*:*:job/*"
            ]
          },
          {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": [
              "glue:BatchCreatePartition",
              "glue:SearchTables",
              "glue:GetCrawler",
              "glue:GetDataCatalogEncryptionSettings",
              "glue:GetPartitions",
              "glue:GetTableVersions",
              "glue:UpdateTable",
              "glue:UpdateCrawler",
              "glue:GetSecurityConfiguration",
              "glue:GetJobRun",
              "glue:StopCrawlerSchedule",
              "glue:GetClassifier",
              "glue:UpdateDatabase",
              "glue:CreateTable",
              "glue:GetJobs",
              "glue:GetTables",
              "glue:DeleteCrawler",
              "glue:CreateCrawler",
              "glue:GetMapping",
              "glue:GetPartition",
              "glue:StartCrawlerSchedule",
              "glue:StartJobRun",
              "glue:DeletePartition",
              "glue:GetJob",
              "glue:GetConnections",
              "glue:CreateSecurityConfiguration",
              "glue:GetCrawlers",
              "glue:GetClassifiers",
              "glue:BatchDeletePartition",
              "glue:DeleteTableVersion",
              "glue:StopCrawler",
              "glue:GetCatalogImportStatus",
              "glue:CreateJob",
              "glue:ImportCatalogToGlue",
              "glue:GetTableVersion",
              "glue:GetConnection",
              "glue:PutDataCatalogEncryptionSettings",
              "glue:StartCrawler",
              "glue:CreatePartition",
              "glue:UpdateJob",
              "glue:UpdatePartition",
              "glue:GetSecurityConfigurations",
              "glue:GetDatabases",
              "glue:GetTable",
              "glue:GetDatabase",
              "glue:UpdateCrawlerSchedule",
              "glue:BatchGetCrawlers",
              "glue:UpdateConnection",
              "glue:CreateDatabase",
              "glue:ListCrawlers",
              "glue:GetCrawlerMetrics",
              "glue:GetJobRuns"
            ],
            "Resource": "*"
          }
        ]
      },
      {
        "Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
              "dynamodb:BatchGetItem",
              "dynamodb:DescribeTable",
              "dynamodb:GetItem",
              "dynamodb:Scan",
              "dynamodb:Query"
            ],
            "Resource": "arn:aws:dynamodb:*:*:table/*"
          },
          {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": [
              "dynamodb:Scan",
              "dynamodb:Query"
            ],
            "Resource": "arn:aws:dynamodb:*:*:table/*/index/*"
          },
          {
            "Sid": "VisualEditor2",
            "Effect": "Allow",
            "Action": "dynamodb:ListTables",
            "Resource": "*"
          }
        ]
      },
      {
        "Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
              "logs:DescribeLogGroups",
              "logs:DescribeLogStreams",
              "logs:GetLogGroupFields"
            ],
            "Resource": "arn:aws:logs:*:*:log-group:*"
          },
          {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "logs:PutLogEvents",
            "Resource": "arn:aws:logs:*:*:log-group:*:log-stream:*"
          },
          {
            "Sid": "VisualEditor2",
            "Effect": "Allow",
            "Action": "logs:DescribeDestinations",
            "Resource": "*"
          }
        ]
      }
    ]
  }
}
```