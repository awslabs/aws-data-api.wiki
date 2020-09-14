Data API's offers several ways to search for data:

## Searching by Attribute

You can search for Items in an API Namespace by using the `/find` method. This API doesn't make any data changes, but uses the `POST` HTTP verb so that you can include complex search criteria. You can search on Resources or Metadata (but not both), and provide specific Attribute values you are searching for. Multiple attributes are supported, but `OR` clauses are not.

### Search Behaviour

When you create a `Namespace` with the `/provision` API, you can provide 

### Search Examples

#### Search for Resources with Attribute "FirstName" of "Bob"

```
http POST https://$API_ENDPOINT/$STAGE/MyItem/find Resource:='{"FirstName":"Bob"}'
```

#### Search for Metadata with Attribute "CostCenter" of "7003" and "Location" in "EMEA"

```
http POST https://$API_ENDPOINT/$STAGE/MyItem/find Metadata:='{"CostCenter":7003, "Location":"EMEA"}'
```

## Searching using ES Dialect

Data API's support indexing object changes into ElasticSearch, and then provide information about the ElasticSearch domain per `Namespace` which allows you to connect directly to the ElasticSearch cluster for the purposes of performign searches.

### Getting the ElasticSearch Endpoint

To find the ElasticSearch endpoint, you must first have configured an ES Domain in your Namespace, and then you can use the `/endpoints` API to obtain information about the ElasticSearch cluster and other underlying resources for the Namespace:

```
http GET https://$API_ENDPOINT/<namespace>/endpoints
HTTP/1.1 200 OK

{
    "Elasticsearch": str,
    "GraphURL": str,
    "MetadataTableARN": str,
    "MetadataStreamARN": str,
    "ResourceTableARN": str,
    "ResourceStreamARN": str
}

```

Containing:

* `Elasticsearch` - the DNS Name of the ElasticSearch cluster, if configured
* `GraphURL` - the DNS Name of the Gremlin cluster supporting lineage searches, if configured
* `MetadataTableARN` - the ARN of the DynamoDB table containing Metadata
* `MetadataStreamARN` - the ARN of the DynamoDB stream containing Metadata changes
* `ResourceTableARN` - the ARN of the DynamoDB table containing Metadata
* `ResourceStreamARN` - the ARN of the DynamoDB stream containing Resource data changes

## Data Lineage Searches

You can perform data lineage searches for `References` that have been stored in a Namespace, linking Resources together by using the `/upstream` and `/downstream` API's.

* `Upstream` searches look 'up' the tree for all objects that refer to the provided Resource
* `Downstream` seachres look 'down' the tree and return all objects that the provided Resource points to

Lineage searches support a `search_depth` parameter indicating how many 'generations' up or down the lineage tree you wish to search (unspecified by default).