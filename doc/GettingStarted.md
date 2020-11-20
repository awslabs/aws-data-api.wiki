# Getting Started

To get started with Data API's, you must have a Python 3 environment which is ready to be used to install and deploy the module. 

## Installing Dependencies

Once you have a Python environment that you are happy with, run `pip3 install -r requirements.txt`. This will install the following dependencies:

```
gremlinpython==3.4.1
SPARQLWrapper==1.8.4
fastjsonschema==2.14.5
pystache==0.5.4
boto3==1.14.48
formencode==1.3.1
elasticsearch==7.9.1
chalice==1.18.1
aws-xray-sdk==2.6.0
```

## Creating a Deployment

In order to deploy to your account, for each Stage AWS Data API's creates the following resources:

* An API Gateway
* An AWS Lambda Function installed into your VPC
* An IAM Role

In order to create these resources, Data API's needs some information from you, specifically:

* Which subnets to place the Lambda function in
* Which security group to use for network connectivity
* Whether you want to turn on [AWS X-Ray](https://aws.amazon.com/xray) Tracing

To create a deployment, you can use the built in deployment module, which generates the required configuration files and provides options to deploy to your AWS Account.

### Deployment Helper

To deploy from the command line, your workstation must have a valid [AWS Command Line](https://aws.amazon.com/cli) configuration, including credentials which will be used to target the account for installation. You must also set environment variables [`AWS_REGION`] & [`AWS_DEFAULT_REGION`](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html) to the location where the Data API should be installed.

Once done, you can run `bin/deploy` with the following arguments:

* `-subnets` (required) - The VPC Subnets in which the Lambda Functions will be deployed.
* `-sgs, -security-groups` (required) - The Security Groups to attach to the Lambda Function.
* `-stage` (required) - The name of the deployed stage. Typically `dev`, `test`, or `prod`, but you can create custom stage names if required.
* `-log-level` (optional) - The logging level for the Stage, applied to all Namespaces. Value can be changed later through Lambda configuration. Values of `INFO`,`WARN`,`ERROR`, and `DEBUG` are allowed.
* `-schema-refresh-default` (optional) - The default rate at which API's with Schemas refresh the schema definitions. Higher values will limit access to the underlying store, but will result in clients using old versions of schemas for longer. Default is 100.
* `-enable-xray` (optional) - AWS XRay is enabled by default in all non-production stages. If you are deploying to production and would like to keep XRay enabled, set the value to True.
* `-authorization` (optional) - What type of authorisation should be used to secure the Data API. This argument is optional, and when omitted will result in a publicly accessible API. Valid values are `IAM`, `Cognito`, and `Custom`
* `-cognito-details` (optional) - If using Cognito Authorization, a CSV list which starts with the name of the Cognito User Pool, and then one or more Cognito Provider ARN's
* `-allow-all-cors` (optional) - Use this flag to enable requests from any Domain
* `-cors-domain` (optional) - Domain name from which to allow requests
* `-deploy-custom-domain` (optional) - Information for deploying to custom domains. CSV list of Domain Name, ACM Certificate ARN, and URL Prefix (optional)
* `-action` (optional) - The deployment module can be used just to generate or view the needed configuration files, but not actually deploy to production. Set this argument to `dry-run` to view the configuration, `prepare` to generate output files, or omit to generate and deploy to the target account.
* `-verbose` (optional) - The deployment will print all generated configuration files to stdout when True.

### Programmatic Configuration

You can generate the required configuration files directly from a python environment by:

```
import sys
sys.path.append('chalicelib')
import chalicelib.utils as utils

verbose_output = False
generate_action = 'prepare'

config_doc = {
	"subnets": <list>,
	"sgs": <list>,
	"stage_name": <stage name>,
	"log_level": <logging level>,
	"refresh_schema_hits": <refresh rate per request - default 100>,
	"enable_xray": <should AWS XRay be enabled>,
	"auth": <what type of authorization should be used>,
	"cog_pool_name": <The name of the Cognito User Pool name, if auth=Cognito>,
	"cog_provider_arns": <Comma separated list of Cognito Provider ARN's, if auth=Cognito>,
	"allow_all_cors": <Boolean indicating if all domains can make requests>,
	"cors_domain": <Domain name that is allowed to make requests>,
	"custom_domain_name": <Domain name which is used by the Data API Gateway>,
	"acm_cert_arn": <AWS Certificate Manager SSL Certificate ARN>,
	"custom_url_prefix": <URL Prefix to be optionally added to the custom domain>,
}

utils.generate_configuration_files(config_doc, generate_action, verbose_output)
```

### Generated Config Files

There are two files created during the above steps: 

1. `chalicelib/config.json`, which includes information about the Chalice Application that contains Data API's for the Stage
2. `iam_policy.json`, the IAM Policy granted to the underlying Lambda functions that enable Data API's to work. This policy grants access to Stage specific resources.
3. `chalicelib/cors.json`, which includes CORS directives to allow https requests from alternative domains.

### Deploying with a previous used or hand rolled configuration

If you wish to bypass creating a configuration, want to deploy a new stage with the previous configuration, or use a configuration file that you created separately, you can instead directly through AWS Chalice:

```
chalice deploy --stage
```

This command will use the contents of `.chalicelib/config.json` and `./iam_policy.json`, which includes security groups, subnets, and stage specific permissions. This should be only used by advanced administrators.

### Deployment Output

The deployment log will include output similar to:

```
Resources deployed:
  - Lambda ARN: arn:aws:lambda:eu-west-1:887210671223:function:AwsDataAPI-dev-EsIndexer
  - Lambda ARN: arn:aws:lambda:eu-west-1:887210671223:function:AwsDataAPI-dev-Provisioning
  - Lambda ARN: arn:aws:lambda:eu-west-1:887210671223:function:AwsDataAPI-dev-Understander
  - Lambda ARN: arn:aws:lambda:eu-west-1:887210671223:function:AwsDataAPI-dev
  - Rest API URL: https://sdma0i6rek.execute-api.eu-west-1.amazonaws.com/dev/
  - Custom domain name:
      HostedZoneId: Z2FDTNDATAQYW2
      AliasDomainName: dbfje2qy9pn4z.cloudfront.net
```

### Custom Domains

AWS Data API's support custom domain names, but they do require several specific steps both before and after setup. To use custom domains:

1. Purchase the domain name from the Registrar of your choice
	* This can be done directly through Route53 and a Hosted Zone will be created for you
2. Create a Route53 Hosted Zone which will be used for the domain, and import the zone file for the domain
3. Use AWS Certificate Manager to create an SSL Certificate for your custom domain name. This Certificate must be created in us-east-1. Take a note of the Certificate ARN
4. Use parameter `-deploy-custom-domain` during deployment which will include the custom domain name, the Certificate ARN, and an optional URL prefix

### Completing custom domain configuration

Following deployment of a stage with custom domain information, please follow these instructions using the AWS Console:

1. Navigate to your Route53 Hosted Zone
2. Under 'Records', select 'Create Record'
3. Select 'Simple Routing'
4. Next, 'Define Simple Record'
5. Leave 'Record Name' blank
6. Choose 'Value/Route Traffic To' value 'Alias to CloudFront distribution'
7. Choose 'Record type' set to 'A' record
7. Choose the Region where your Data API is Deployed
8. Type the domain name from the last line of the above, in the example `dbfje2qy9pn4z.cloudfront.net`
9. Click the orange 'Define simple record' button

In the end, it will look like this:

[[/doc/arecord.png|a record example]]

Alternatively, you can issue following command with the CLI, using values from above:

```
$ aws route53 change-resource-record-sets --hosted-zone-id <ID of your hosted zone> --change-batch \
'{
  "Changes": [
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "<custom domain name>",
        "Type": "A",
        "AliasTarget": {
          "DNSName": "dbfje2qy9pn4z.cloudfront.net",
          "HostedZoneId": "Z2FDTNDATAQYW2",
          "EvaluateTargetHealth": false
        }
      }
    }
  ]
}'
```