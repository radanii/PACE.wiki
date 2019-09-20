**[HOME](https://github.com/radanii/PACE/wiki/Home)** > **[Push Messaging](https://github.com/radanii/PACE/wiki/Push-Messaging)**

This is the entry Page for the feature Push Messaging!

# Content


* 1 [Why Pushnotifications](https://github.com/radanii/PACE/wiki/Push-Messaging#1-why-pushnotifications)
* 2 [Velocity Pushnotifications](https://github.com/radanii/PACE/wiki/Push-Messaging#2-velocity-pushnotifications)

## 1. Why Pushnotifications

Push Notifications are a good Way to address an user of an App directly and without a huge time delay.    
  
Possible Scenarios could be:
* App has been updated    
* Certain Service currently not availible    
* Information request from the user (get my current Bank balance)    
* Advertising    

Each individual can decide whether he wants to subscribe to Pushnotifications and or choose certain groups of notifications(optional).

## 2. Velocity Pushnotifications
The Backend will provide these following interfaces:

_**Messages to:**_ 
* All users    
* one or more groups(topics)    
* one or more particular individuals (ex. Bike not properly injected into Station)  

  
_**Possible Groups could be:**_
* ALL users
* logged IN users
* logged OUT users
* users that reserved Bikes
* currently driving users (??? Security? It's not allowed to look on the Phone while driving, or whatch out: Police on xy Street, drive Safe)
* new Users (ex. first four weeks from subscription, Tutorial-Style???)
* advertising-group
* private customers
* Company customers
* Station Groups (subscribe to one or many "favorite" - stations)
* tbc...

_**For Velocity, these are possible use-cases:**_

_**For All Users:**_
* Update notes
* Christmas wishes
* Big changes (new Station, new Bikes, new Pricing)

_**Individual users:**_
* Time reminder(U have only 5 minutes of free riding time left)
* Bike battery low, get to next station unless u want to push

_**Station Notifications:**_
* Station is shutdown
* Station is again usable
* Station is full(can't stop your ride here)
* Station is empty(can't start your ride here)    
optional:
* Preferred destination station is full of Bikes(needs implementation of destination station)

_**Bike Notifications:**_
* Bike not properly inserted into station
* Bike only 10% battery.
* Bike out of range/borders(u can't drive to Cologne from Aachen)

_**Reservation:**_
* Reservation Status (u have only 5 minutes left, hurry up!)
* Reservation cancelled due to timeout(more than 15m?)
* Resevation successful

**TBC...**