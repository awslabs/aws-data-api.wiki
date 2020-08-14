# Managing Security Credentials

The Python SDK for AWS Data API's supports two models of credential management:

## Boto Managed Credentials

By default, AWS Data API's uses botocore for credential management, as it supports the largest variety of ways to configure credentials, including environment variables, file based configuration, multiple profiles, and EC2 instance profile support. Please see https://boto3.amazonaws.com/v1/documentation/api/1.9.42/guide/configuration.html for information on how to configure credentials in this way.

## Programmatically supplied Credentials

In some cases, you will not want to use statically defined credentials, and instead may want to connect to Data API's using an [assumed IAM Role](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) (for example).

If you wish to supply credentials explicitly when connecting to your Data API, you can use the following syntax:

```
# Create a Data API Control Plane Handler, specifying the region in which your control plane is installed
control_plane = DataApiControlPlane(region_name=<region>)

# Setup a connection to your Data API
control_plane.connect(from_url=<endpoint>,
                      access_key=<access_key>,
                      secret_key=<secret_key>, 
                      session_token=<session_token>,
                      force_refresh=<boolean>)
```

When you create this connection, you can supply:

* `from_url`: Explicitly connect to the provided Data API Endpoint (Optional)
* `access_key`: The AWS Access Key to use
* `secret_key`: The AWS Secret Access Key to use
* `session_token`: The Session Token to be used to connect with temporary credentials
* `force_refresh`: Causes the cached endpoint configuration to be refreshed.

## Creating a Data API Client

For most applications, you only have to connect to the Data API once, after which time the endpoint information is cached (in `<client install location>/lib/endpoints.json`).

You can then setup a Data API Client:

```
client = DataAPIClient(stage=<stage>, region_name=region)
```

with parameters:

* `stage`: The [Data API Stage](Administration) that you want to connect your client to, such as 'Dev', 'Test', and 'Prod'. In most cases, this will be configured separately from your client or injected by your build system.
* `region_name`: The AWS Region in which your Data API has been installed. This information is used for signing the requests that go to your Data API for the purposes of using IAM or SAML based Authentication.