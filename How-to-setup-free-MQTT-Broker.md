[![](https://d2imkaiqu95sh.cloudfront.net/assets/img/logo_with_name_black_40.png)](https://beebotte.com)

> There are many open source MQTT Broker available. In our projects we will be using **[Beebotte](https://beebotte.com/)**

### Why Beebotte ?   
1. They have a free plan with **Unlimited Channels**, **50,000 Messages/day** and with **SSL Encryption**. For a normal user or for a hobbyist this is a very good plan 
1. In future if you need to upgrade, their packages start from just 10$/month 
1. The attracting features they have are 
   1. You can created multiple token [usernames] with different type of access limits. Means you can create a username which can only have read access 
   1. They have both public and private channels 
   1. They have an awesome dashboard, you can create UI very easily. [Learn more](https://beebotte.com/docs/dash)
   1. [![](https://github.com/Erratums/ESP8266/blob/master/images/beebotte-dash.png)](https://beebotte.com)

### How to setup MQTT Broker   
1. Register an account [here](https://beebotte.com/register)
1. Once registered, login and go to channels and click create new 
1. Give a name to your channel
1. If you see and item under `Configured Resources`, remove it [click cross at end]
1. Click `create channel` to save 
1. Go to `Account Settings` => `Access Management`
1. Click `Create new token`
1. ![](https://github.com/Erratums/ESP8266/blob/master/images/beebotte-create-token.png)
1. This token should be used as both username and password in arduinoArduino code  