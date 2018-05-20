### Step 1: Setup a bot on Slack
0- (optional) read the information about Slack Bot Users, [link](https://api.slack.com/bot-users)   
1- connect to your Slack team, [link](https://slack.com/signin?redir=%2Fservices%2Fnew%2Fbot)  
2- enter the name of the bot you want to create, you will get redirected your bot configuration page when submitting a name   
3- on the configuration page, you can see your API key for the Slack real time messaging and edit your bot name, picture, etc.

### Step 2: Get the API keys
Escobot uses various API keys, namely;
- Slack real time messaging (see above)
- Wit.ai's natural language processing, [link](https://wit.ai/)
- Escobot API token. This one can be made up, since it is used internally for security purposes.

### Step 3: Setup the application with your API keys and install dependencies
1- clone the repository `git clone https://github.com/escobot/escobot.git`      
2- enter the application directory `cd Escobot`  
3- install the npm dependencies `npm install`  
4- create a .env file `touch .env`  
5- inside your .env file, place your API keys
```
  NODE_ENV = development
  WIT_TOKEN = YOUR_WIT_API_KEY
  SLACK_TOKEN = YOUR_SLACK_API_KEY
  TELLME_API_TOKEN = HelloThere
```
take a look at the [example env file](https://github.com/escobot/escobot/blob/master/env_example.txt) 

### What's next? 
[how to START the application locally](https://github.com/pbgnz/tellme/wiki/TellMe-how-to-start-the-application-locally)