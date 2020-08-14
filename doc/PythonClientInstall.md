# Installing the Data API Python Client

The AWS Data API Python client is distributed through pypi, and can be installed with:

```
pip install aws-data-api-python-sdk --user
```

which will install:

* `botocore`: The core of the AWS Python SDK, which is used for automating [credential](PythonClientCredentials) management.
* `requests-aws4auth`: Helper module that performs sigv4 signing of the requests you make to AWS Data API's
* `shortuuid`: Helper module to generate short, unique addresses