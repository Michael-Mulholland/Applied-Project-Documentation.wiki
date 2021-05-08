## Download & Install MongoDB

Follow the steps to install MongoDB on Windows 10

<b>Step 1.</b> Click the following [link](https://www.mongodb.com/try/download/community) and Download MongoDB Community Server.  We will install the 64-bit version for Windows.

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

- Click the following [link](https://www.mongodb.com/try) and fill in your details.  Once finished, click on Sign up.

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
