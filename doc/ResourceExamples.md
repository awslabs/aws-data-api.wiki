## Example: Flat Namespaces

For example, let's say we wanted to store Customers and their Addresses. We could create 2 simple, flat API Namespaces:

```
http PUT https://<myapi-stage>/customer/provision
{"PrimaryKey":"CustomerID"}

http PUT https://<myapi-stage>/address/provision
{"PrimaryKey":"AddressID"}
```

We can then create data for John and Jane Doe who live at the same address:

```
http PUT https://<myapi-stage>/address/abc
{"StreetNumber": 4,
 "Street": "Paradise Road",
 "City": "Los Angeles",
 "State": "CA",
 "Country" : "USA",
 "Postcode" : "90210"}
 
http PUT https://<myapi-stage>/customer/123
{"FirstName": John,
 "LastName": Doe",
 "MI": "F",
 "Salutation": "MR",
 "PrimaryAddress": "arn:aws:dapi:<region>:<account>:address:abc"}

http PUT https://<myapi-stage>/customer/456
{"FirstName": Jane,
 "LastName": Doe",
 "MI": "Q",
 "Salutation": "DR",
 "PrimaryAddress": "arn:aws:dapi:<region>:<account>:address:abc"}
```