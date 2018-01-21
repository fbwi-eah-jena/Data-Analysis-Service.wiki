### STEP 1: Preperation
Copy the data analysis services files from github to your computer. Install the latest Version of Node JS and Mosquitto MQTT Broker ([HOW TO](https://sivatechworld.wordpress.com/2015/06/11/step-by-step-installing-and-configuring-mosquitto-with-windows-7/) - this is necessary for using the other services as well).

Go to the directory from data analysis service using cmd and install the required Node-Modules (`npm install`). After that you have to install further Node-Modules called "mqtt" and "date-format".

If you want to use the included MongoDB-database and database-server go on with **STEP 3**. If you want to set up your own MongoDB database and server database continue with **STEP 2**.

***

### STEP 2: Setup your own Dataserver

At first you will need to setup your own mongodb. This can be done locally on your machine or online on some free cloud database providers like: "cloud.mongodb.com". A tutorial how to do it can be found [here.](https://docs.atlas.mongodb.com/getting-started/)
If the database should be installed locally this [guide](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/) will help. 
When there is everything ready your own personal URI should replace the one in the existing "server.js".

![](http://up.picr.de/31526797jz.jpg)
 
In the URI there is your Username, Password and several other information about your database. More information about the URI can be found [here.](https://docs.mongodb.com/manual/reference/connection-string/)
To read something from the database open the "server.js". After the `app.get(…)` there will be the search function.

![](http://up.picr.de/31526808ky.jpg) 
 
In this case we want to search in the collection called “fancydrink” and find all entries and count them. After the database counted the amount of entries, it will write that number into the variable "result". Now we create another variable, called as you wish, and write the number into this one.
If you want to search specifically just write it into the brackets after .find like in the next example.

![](http://up.picr.de/31526819jd.jpg)
 
Here I searched for FruitJuice with the restriction of "1". 1 equals "orangejuice" in the database. So, I wanted that the mongodb finds all entries who got “orangejuice” in them and to count the entries. This number will again be saved into the variable "result" and will be written into another variable.  
Except of count there are many other possibilities. For example, you can use toArray so that the database will write the complete results of that search into an array.

![](http://up.picr.de/31526831br.jpg)


***

### STEP 3: Function Test
To start the services use "node server.js" in cmd. If everything worked the service will tell you in the console that he's "connected to the mqtt broker" and "listening to 3000". Now you can open the webpage of the Data-Analysis-Service with navigating to ‘localhost:3000‘ in a browser of your choice.

![](http://up.picr.de/31526725qk.jpg)

Once the page is entered the server will start to collect all relevant data from the MongoDB-database. This process is being viewable via the command prompt. To refresh the data just hit F5 and the server will collect the data again from the database.

![](http://up.picr.de/31526738us.jpg)