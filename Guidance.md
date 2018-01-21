# Backend

## 1. Node.js-Server

To use our service, we had to start an NodeJS Server which get created by the server.js file. There we create a server by simply using the command as shown in the picture below.

![](http://up.picr.de/31589213ze.jpg)

Further we told the server that he is listen to localhost:3000 and that we want to get a console log so we see if the NodeJS Server is running. The NodeJS server has a great usage in a local environment.

## 2. Broker (Mosquitto) – MQTT Broker

### a. What's MQTT

The MQTT connectivity protocol is created to deal with larger numbers of messages in the “Internet of Things” environment. Through its lightweight design it is fast and can handle a lot of traffic.(1)

### b. Broker

Broker also known as “middleware” or “man in the middle” is the point where every message is going through. To ensure the communication in a machine-to-machine (M2M) field its necessary to use a broker. The big advantage with a broker is that every service can publish a message without knowing the address of another service. The broker is the heart part for the communication between the services.(2)

### c. Mosquitto

As MQTT Broker we installed the so called: “Mosquitto MQTT Broker”. The Mosquitto Broker has a lot of functions which are useful to track all the messages which get published through the broker. Moreover, you are also allowed to publish or subscribe messages directly from the consol. Visit our “How to install?” for further information about the installation.

### d. Subscribe a topic

As a monitoring service we must know all messages which are published to the broker. Therefore, our service must subscribe to all published messages in our service environment. To do that we have to connect our services with the broker first.

![](http://up.picr.de/31589286xw.jpg)

The first line ensure that we already installed the mqtt module. The second line create a value called “mqttClient” with the connection of the mqtt broker from the conf.json. In our case its “mqtt:localhost” cause our mqtt-broker is installed local.

![](http://up.picr.de/31589291ry.jpg)

Now we are ready to connect to the mqttClient. After we created the connection and the console.log is showing that, we are also able to subscribe immediately to the topics of the mqtt broker. With the usage of the “#” we say that we want to subscribe to all messages published from other services.

## 3. Extract Information from an json-object

