# Installing the Data API Python Client

The AWS Data API Python client is distributed through pypi, and can be installed with:

```
pip install aws-data-api-python-sdk --user
```

which will install:

* `botocore`: The core of the AWS Python SDK, which is used for automating [credential](PythonClientCredentials) management.
* `requests-aws4auth`: Helper module that performs sigv4 signing of the requests you make to AWS Data API's
* `shortuuid`: Helper module to generate short, unique addresses

## Using the Python Client

For most applications, you only have to [connect](PythonClientCredentials) to the Data API once, after which time the endpoint information is cached (in `<client install location>/lib/endpoints.json`).

You can then setup a Data API Client:

```
client = DataAPIClient(stage=<stage>, region_name=region)
```

with parameters:

* `stage`: The [Data API Stage](Administration) that you want to connect your client to, such as 'Dev', 'Test', and 'Prod'. In most cases, this will be configured separately from your client or injected by your build system.
* `region_name`: The AWS Region in which your Data API has been installed. This information is used for signing the requests that go to your Data API for the purposes of using IAM or SAML based Authentication.

You can then call any of the [client methods](PythonClientCallingMethods) directly, without considering authentication & authorisation, or HTTP.