<br>
MongoDB  is  a  documented-oriented  database  that  is  very  powerful,  flexible,and scalable.  It allows the user to store data efficiently, quickly and securely.  Itstores the data in a JSON-like document [3]. <br><br>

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

***
<br>

## Download & Install MongoDB on Windows

Follow the steps to install MongoDB on Windows 10

<b>Step 1.</b> Go to link and Download MongoDB Community Server.  We willinstall the 64-bit version for Windows.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/1.PNG" >
</p>

<b>Step 2.</b> Once download is complete open the msi file.  Click Next in thestart up screen.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/2.PNG" >
</p>

<b>Step 3.</b> 
- 1. Accept the End-User License Agreement
- 2. Click Next

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/3.PNG" >
</p>

<b>Step 4.</b> Click on the ”complete” button to install all of the components.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/4.PNG" >
</p>

<b>Step 5.</b> 
- 1. Select “Run service as Network Service user”. Make a note of the data directory, we’ll need this later.
- 2. Click Next

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/5.PNG" >
</p>

<b>Step 6.</b> Click on the Install button to start the installation.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/6.PNG" >
</p>

<b>Step 7.</bn> Installation begins. Click Next once completed.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/7.PNG" >
</p>

<b>Step 8.</b> Click on the Finish button to complete the installation.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/8.PNG" >
</p>

***
<br>

## Create a MongoDB Account

- Go to link and fill in your details.  Once finished, click on Sign up.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/9.PNG" >
</p>

***
<br>

## Create A Cluster

- Click on the Create a New Cluster button.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/10.PNG" >
</p>

<br>

- Click on aws, select your region and click Create Cluster.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/11.png" >
</p>

***
<br>

## Create New Database

- Click on the COLLECTIONS button.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/12.png" >
</p>

- Click Add My Own Data

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/13.png" >
</p>

- Enter a database name and collection name.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/14.png" >
</p>

- You will be brought back to clusters were you can see the new database.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/14.png" >
</p>

***
<br>

## Network Access
- Click on the Network Access button.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/15.png" >
</p>

- Click Add IP Address

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/16.png" >
</p>

- If you want only your IP address to access the database then select ADDCURRENT IP ADDRESS but we want to access the database from any machineso we selected ALLOW ACCESS FROM ANYWHERE. Click Confirm to add.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/17.png" >
</p>

***
<br>

## Set up database user
To allow access from our project.

- Click on Password, enter username, you can enter your own password butwe recommend that you click on the Autogenerate Secure Password.  Copy thepassword because you’ll need it.  Then click on Add User.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/18.png" >
</p>

***
<br>

## Connect To A Cluster
- Click on Clusters.

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/19.png" >
</p>

- Click connect

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/20.png" >
</p>

- Click Connect your application

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/21.png" >
</p>

- Select Driver and Version.Click Copy and close.  This copies the connection string.  The connection stringis then placed within your application.
  - newUser – the user we just created.
  - Password – the password we created and copied when we clicked Autogenerate Secure Password
  - dbname – is the name of the database that we just created.
  - mongodb+srv://newUser:<password>@cluster0.hj2lm.mongodb.net/<dbname>?retryWrites=true&w=majority

<p align="center">
  <img src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/22.png" >
</p>

***
<br>

***

* [Home](https://github.com/G00362383/G00362383/wiki/Home)
* [MongoDB](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/MongoDB)
* [Setup Virtual Machine Linux](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/Setup-Virtual-Machine-Linux)
* [Setup VM](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/Setup-VM)
* [Webcam Linux Virtual Machine](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/Webcam-Linux-Virtual-Machine)
* [References](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/References)
***

## References

<b>[1]</b> Smita Agrawal et al. “Survey on Mongodb: an open-source document database”.In:Database1.2 (2015), p. 4.<br>
<b>[2]</b> Divya Chauhan and KL Bansal. “Using the Advantages of NoSQL: A case study on MongoDB”. In: International Journal on Recent and Innovation Trends in Computing and Communication5.2 (2017), pp. 90–93.<br>
<b>[3]</b> Kristina Chodorow. MongoDB:  the  definitive  guide:  powerful  and  scalable data storage. ” O’Reilly Media, Inc.”, 2013.<br>