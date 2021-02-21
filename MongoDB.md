<br>
MongoDB  is  a  documented-oriented  database  that  is  very  powerful,  flexible,and scalable.  It allows the user to store data efficiently, quickly and securely.  Itstores the data in a JSON-like document [3]. <br>

```json
    myObj = {
       "name" : "John",
       "age" : 30,
       "cars" : {
           "car1" : "Ford",
           "car2" : "BMW",
           "car3" : "Fiat"
       }
    }
```

***

## Advantages [2]
- <b>Flexible</b> - MongoDB is a schema-less database.  That means we can haveany type of data in a separate document.  This thing gives us flexibilityand a freedom to store data of different types.

- <b>Sharding</b> - the ability to scale the cluster linearly by adding more ma-chines which allows us to store a larger data.

- <b>High Availability</b> - if supports replication facility called, replica set. Thereplica set is a group of servers that maintains the dataset.  This providesautomatic redundancy, increased data availability and failover.

- <b>Rich query language</b> - it provides us with the features of RDBMS. Someof the features include dynamic queries, sorting, secondary indexes, richupdates and easy aggregation.

- <b>Ease of use</b> - it is very easy to install, use, maintain and configure.

- <b>High performance</b> - it provides high performance data persistence.  Itis easy to access documents by indexing and this supports faster queries.

- <b>Support for multiple storage engines</b> - it supports multiple storageengines and supports pluggable storage engine API that allows third partyto develop storage engine for MongoDB

<br>

## Disadvantages [1]

- <b>Joins not supported</b> - there are no joins in MongoDB like there is in therelational model.  If someone needs to use the join functionality they mustadd it to the code level manually.  This could result in reduced flexibilityand slow execution.

- <b>No transactions</b> -  operations  are  not  treated  as  transactions  in  Mon-goDB. To ensure transaction we have to check manually for completion oftransaction and from that choose to commit or rollback.

- <b>High Memory Usage</b> - due to no functionality of joins,  there is dataredundancy.  This results in increasing unnecessary usage of memory.

- <b>Limited Data Size</b> - You can have document size, not more than 16MB




<p align="center">
<img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/1.PNG" >
</p>
