It requires 3 steps to run TellMe locally and takes about 10 minutes.

### Step 1: Setup the bot on Slack
0- (optional) read the infoformation about Slack Bot Users, [link](https://api.slack.com/bot-users)   
1- connect to your Slack team, [link](https://slack.com/signin?redir=%2Fservices%2Fnew%2Fbot)  
2- enter the name of the bot you want to create, you will get redirected your bot configuration page when submitting a name   
3- on the configuration page, you can see your API key for the Slack real time messaging and edit your bot name, picture, etc.

### Step 2: Get the API keys
TellMe uses various API keys, namely;
- Slack real time messaging (see above)
- Wit.ai's natural language processing, [link](https://wit.ai/)
- Google Maps Geocoding, [link](https://developers.google.com/maps/documentation/geocoding/start)
- Google Maps Timezone, [link](https://developers.google.com/maps/documentation/timezone/start)
- OpenWeatherMap, [link](https://openweathermap.org/appid#get)

### Step 3: Setup the application with your API keys and install dependencies
1- clone the repository `git clone https://github.com/pbgnz/tellme.git`    
2- enter the application directory `cd tellme`

*tellme*  

3- enter the tellme sub directory `cd tellme`  
5- install the npm dependencies `npm install`  
6- create a .env file (touch .env)  
7- inside your .env file, place your API keys
```
  NODE_ENV = development
  WIT_TOKEN = YOUR_WIT_API_KEY
  SLACK_TOKEN = YOUR_SLACK_API_KEY
  TELLME_API_TOKEN = HUEDHUEDUHEHWQ5weOBXco
```

*tellme-time*  

8- enter the tellme-time sub directory `cd ../tellme-time`  
9- install the npm dependencies `npm install`  
10- create a .env file (touch .env)  
11- inside your .env file, place your API keys
```
  NODE_ENV = development
  GEO_TOKEN = YOUR_GEOCODING_API_KEY
  TIME_TOKEN = YOUR_TIMEZONE_API_KEY
  TELLME_API_TOKEN = HUEDHUEDUHEHWQ5weOBXco
```

*tellme-weather* 

12- enter the tellme-weather sub directory `cd ../tellme-weather`  
13- install the npm dependencies `npm install`  
14- create a .env file (touch .env)  
15- inside your .env file, place your API keys
```
  NODE_ENV = development
  WEATHER_TOKEN = YOUR_WEATHER_API_KEY
  TELLME_API_TOKEN = HUEDHUEDUHEHWQ5weOBXco
```

### What's next? 
[have the application START the application locally](https://github.com/pbgnz/tellme/wiki/TellMe-how-to-start-the-application-locally)