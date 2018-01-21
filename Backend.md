## 1. Node.js-Server

To use our service, we had to start an Node.js-Server which get created by the "server.js" file. There we create a server by simply using the command as shown in the picture below.

![](http://up.picr.de/31589213ze.jpg)

Further we told the server that he is listen to "localhost:3000" and that we want to get a console log so we see if the Node.js-Server is running. The Node.js-Server has a great usage in a local environment.

***

## 2. Mosquitto MQTT Broker

### 2.1 What's MQTT

The MQTT connectivity protocol is created to deal with larger numbers of messages in the "Internet of Things" environment. Through its lightweight design it is fast and can handle a lot of traffic. [(look here)](http://mqtt.org/)

### 2.2 Broker

Broker also known as "middleware" or "man in the middle" is the point where every message is going through. To ensure the communication in a machine-to-machine (M2M) field its necessary to use a broker. The big advantage with a broker is that every service can publish a message without knowing the address of another service. The broker is the heart part for the communication between the services. [(look here)](http://whatis.techtarget.com/definition/message-broker)

### 2.3 Mosquitto

As MQTT Broker we installed the so called: “Mosquitto MQTT Broker”. The Mosquitto Broker has a lot of functions which are useful to track all the messages which get published through the broker. Moreover, you are also allowed to publish or subscribe messages directly from the consol. Visit our ["How to install"](https://github.com/fbwi-eah-jena/Data-Analysis-Service/wiki/How-to-install%3F) for further information about the installation.

### 2.4 Subscribe a topic

As a monitoring service we must know all messages which are published in the broker. Therefore, our service must subscribe to all published messages in our service environment. To do that we have to connect our services with the broker first.

![](http://up.picr.de/31589286xw.jpg)

The first line ensure that we already installed the MQTT-module. The second line create a value called “mqttClient” with the connection of the MQTT-broker from the "conf.json". In our case its “mqtt:localhost” cause our MQTT-broker is installed local.

![](http://up.picr.de/31589291ry.jpg)

Now we are ready to connect to the MQTT-client. After we created the connection and the console.log is showing that, we are also able to subscribe immediately to the topics of the MQTT-broker. With the usage of the “#” we say that we want to subscribe to all messages published from other services.

***

## 3. Extract information from an JSON-object

To ensure that you always send the right data to the MongoDB you must figure out which data you need from the message. The messages from other services are mostly following the rules of an JSON-object. Now its task to go through the message with the help of java script and pick the important values out. As a short example that’s how the message looks like from the “orderservice”.

![](http://up.picr.de/31590378vd.jpg)

In the previous picture you see how the published message from the “orderservice” to the topic “order/new” looks like. As an example how we go through the code and took the important value out we will have a closer look at the token at the beginning of the message. The following picture show the java script code which handle the value token.

![](http://up.picr.de/31589349jj.jpg)

At first we check the topic of an incoming message using if-clauses. Following we set a variable called `regex` where we tell that we search the string “token” and a result we want to get the indices. Then we execute the search in the message string by using another variable called "result". "result" contains now the indices of the first letter from the value “token”. With that knowledge we can add the number of the indices until the real token began and search the length of the token (which is always 10). The token is saved into the variable token and will appear in the console log to prove if everything went right.

![](http://up.picr.de/31589351fd.jpg)

***

## 4. Publish data to MongoDB

After we got all necessary values from the message we upload the values to the MongoDB. To write the values into the MongoDB we use the following code.

![](http://up.picr.de/31589389uy.jpg)

First, we connect with the MongoClient [(How to set up your MongoDB can be find here)](https://github.com/fbwi-eah-jena/Data-Analysis-Service/wiki/How-to-install%3F) via the URI. To write the values into the Database we use `insertMany` on the data base collection "fancydrink". As shown in the picture we now give the values to the database by first giving the name “Topic” and then the value topic. We also used arrays for the ID which made it much easier to search for the values in the message.

***

## 5. Consol log for testing

Beside that we also worked with some consol log which provide us some information about the status of the MQTT-broker, the subscribed messages and the messages which we uploaded into the mongoDB. It was an essential part to increase our workflow.

***

## 6. Dataserver

In order to communicate via web browser with the database we were in need of a server, who performs the operations of calling the database and returns the result to be used and shown in the browser. We used Express to set up our server.

![](http://up.picr.de/31589637gw.jpg)

With these few lines of code the server gets started on localhost:3000 and connects to the MongoDB. When a browser now opens localhost:3000 the server starts to do the operations called in the app.get function.

![](http://up.picr.de/31589648ok.jpg)

In this example the server should send the command to find all entries in the “fancydrink”-collection and count them. The result will be saved in a variable. After the server catches all the data we want and saved them in variables we want the server to render the web page. At first, we had to choose a view engine. In this case Embedded JavaScript (ejs) was chosen because of the simplicity to use. Ejs allows to use JavaScript directly into HTML without the usual <script>-tag.

![](http://up.picr.de/31589669xu.jpg)

After we set up the vie engine, the server should now render the web page and hand over the variables to the browser.

![](http://up.picr.de/31589672pr.jpg)

Special to Embedded JavaScript the new index.ejs hat to be located in the views directory in the root and the CSS, images and JavaScript directories need to be in a folder called public. [(look here)](http://expressjs.com/de/)