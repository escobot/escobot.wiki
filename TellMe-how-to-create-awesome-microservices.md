requirements:  
1- [have tellme READY](https://github.com/pbgnz/tellme/wiki/TellMe-how-to-setup-the-application-locally)  
2- [know how to START tellme](https://github.com/pbgnz/tellme/wiki/TellMe-how-to-start-the-application-locally)  

It is simple to add new micro-services to tellme and make it more powerful :muscle: 

### Step 1: wit.ai
You need to create the intents or keywords, so that the slack messages get processed. If you haven't already, create a project on [wit.ai](https://wit.ai/) and add the intents/keywords.

### Step 2: microservice
Next step is to create a microservice. You can use tellme-weather as a [template](https://github.com/pbgnz/tellme/tree/master/tellme-weather).

If you are having trouble understanding how the microservices works look at the tests.

### Step 3: intents
Hook up your microservice to main application. Create a class similar to one of [these](https://github.com/pbgnz/tellme/tree/master/tellme/server/intents)

### Step 4: enjoy
Start your the main application, your microservices, and go to Slack!