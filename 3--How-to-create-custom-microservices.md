requirements:  
1- [Have Escobot up and running locally](https://github.com/pbgnz/tellme/wiki/TellMe-how-to-setup-the-application-locally)  
2- [Know how to start Escobot locally](https://github.com/pbgnz/tellme/wiki/TellMe-how-to-start-the-application-locally)  

It is simple to add new microservices to Escobot and make it more customizable.

### Step 1: register to wit.ai
The natural language processing (NLP) of Escobot is powered by [wit.ai](https://wit.ai/). Wit.ai is a service that analyses the slack messages and tries to find out if the message is related to one of the microservices. The way it does this is by Intents. For example, in the Escobot-Time microservice, the NLP service analyses if the message is related to time. If you want to create a microservice related to Foosball notifications, you will need to add a Foosball intent and so forth. 

You need to register your app in wit.ai and add your intents according to your microservice.

![screenshot from 2018-05-20 14-20-20](https://user-images.githubusercontent.com/20388583/40282210-e46d0380-5c39-11e8-9027-5f071d65223d.png)


### Step 2: create your microservice
The next step is to create a microservice. You can use Escobot-time as a [template](https://github.com/escobot/escobot-time).

If you are having trouble understanding how the microservices works look at the tests.

### Step 3: wire up your microservice to the core
Hook up your microservice to the main application. Create a class similar to one of [these](https://github.com/escobot/escobot/blob/master/server/intents/timeIntent.js)

### Step 4: enjoy
Start your the main application and your microservices. Proceed by sending a message in your slack channel. Make sure that your bot has access to your channel.