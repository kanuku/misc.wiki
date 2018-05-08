**Resource** - Can be a singleton or a collection like `/Customers`or `/Customers/{customerId}  

**Nouns** - Identify low level resources like `open`an Account or `close`an Account.  


# Rest in practice



### Chapter 4
#### POST or PUT?
* Use POST to create a resource identified by a service-generated URI.
* Use POST to append a resource to a collection identified by a service-generated URI.
* Use PUT to create or overwrite a resource identified by a URI computed by the client.


[How to handle bulk Operation](http://www.l1ghtm4n.com/post/53259404576/patterns-for-rest-api-bulk-operations)  
[Belgian Bank Rest API Resource](https://github.com/NationalBankBelgium/REST-API-Design-Guide/wiki/Bulk-operations-Resources-naming-convention)
