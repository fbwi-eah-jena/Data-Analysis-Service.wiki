### STEP 1: Preperation
Copy the data analysis services files from github to your computer. Install the latest Version of Node JS and [Mosquitto MQTT Broker](https://sivatechworld.wordpress.com/2015/06/11/step-by-step-installing-and-configuring-mosquitto-with-windows-7/) (this is necessary for using the other services as well).

Go to the directory from data analysis service using cmd and install the required Node-Modules (`npm install`). After that you have to install further Node-Modules called 'mqtt' and 'date-format'.

If you want to use the included MongoDB-database and database-server go on with STEP 3. If you want to set up your own MongoDB database and server database continue with STEP 2

***

### STEP 2: 

***

### STEP 3: Function Test
To start the services use `node server.js` in cmd. If everything worked the service will tell you in the console that he's 'connected to the mqtt broker' and 'listening to 3000'. Now you can open the webpage of the Data-Analysis-Service with navigating to ‘localhost:3000‘ in a browser of your choice.

![](https://picload.org/thumbnail/ddlwrwci/webseite1.jpg)

???
-bild von der Webseite
-bild von einem Diagramm

Once the page is entered the server will start to collect all relevant data from the MongoDB-database. This process is being viewable via the command prompt. To refresh the data just hit F5 and the server will collect the data again from the database.