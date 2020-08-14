The following API Response Codes are used by AWS Data API's to represent successful and failure outcomes of an API request:

| HTTP Status Code | Meaning | Client Return Type or Exception |
| ---------------- | ------- | ---------------- |
| 200 | OK - operation completed successfully | `JSON response or True`|
| 201 | OK - Data Modified | `True` |
| 204 | OK - Data Not Modified or Empty Response| `False` |
| 400 | Error - Invalid Arguments | `InvalidArgumentsException` |
| 404 | Error - Resource Not Found | `ResourceNotFoundException` |
| 409 | Error - Conflict Error due to invalid update | `ConstraintViolationException` |
| 500 | Error - Unknown | `Exception(detail)` |