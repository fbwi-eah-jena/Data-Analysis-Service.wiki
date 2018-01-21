MongoDB is a so-called NoSQL (not only SQL) database. That means, that this kind of databases do not reliant on tables. Data is being saved as JSON-documents. 
In this project we used MongoDB as our primary choice for databases. MongoDB can split the upcoming work onto many servers. This is called the shards. It’s especially useful when a big amount of data needs to be recalled. Many servers can handle this faster as just one server who might struggle under the load. The database can be divided up into multiple collections. We used just one collection at the moment but it can be useful to divide the data simply for the findability.
MongoDB is able to call up any field of data at any time while doing some operations like writing the result into an array or count the results and just return the amount. We used the count operation to let us give, for example, the amount of orange juice has been chosen over the other types of juice.

![](http://up.picr.de/31589837ms.jpg)
