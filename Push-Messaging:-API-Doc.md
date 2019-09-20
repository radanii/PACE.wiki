**[HOME](https://github.com/radanii/PACE/wiki/Home)** > **[Push Messaging](https://github.com/radanii/PACE/wiki/Push-Messaging)** > **[API-Doc](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Api-Doc)**

# Content

* 1 [Current internal related](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#1-current-internal-related)
* 2 [Current external related](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#2-current-external-related)
* 3 [Details](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#3-details)
  * 3.1 [Pushmessage History : /pushMessage](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#31-pushmessage-history)
    * 3.1.1 [GET](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#311-get)
    * 3.1.2 [POST](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#332-post)
  * 3.2 [/pushMessage/firebaseToken](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#32-firebase-token)
    * 3.2.1 [POST](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#321-post)
    * 3.2.2 [DELETE](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#322-delete)
  * 3.3 [/pushMessage/subscribed](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#33-change-subscription)
    * 3.3.1 [POST](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#331-post)
  * 3.4 [/pushMessage/login](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#34-login)
    * 3.4.1 [POST](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#341-post)
  * 3.5 [/pushMessage/logout](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#35-logout)
    * 3.5.1 [POST](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#351-post)


## 1. Current internal related

* [Get pushmessages history](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#311-get) : `GET /api/pushMessage`
* [Save pushmessage](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#332-post)           : `POST /api/pushMessage`


## 2. Current external related

Each endpoint manipulates information related to the Users-Device whose
Token is provided with the request:

* [Add Firebase Token](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#321-post) : `POST /api/pushMessage/firebaseToken`
* [Delete Firebase Token]((https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#322-delete) : `DELETE /api/pushMessage/firebaseToken`
* [Change subscription](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#331-post) : `POST /api/pushMessage/subscribed/{subscribed}`
* [on Login](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#341-post) : `POST /api/pushMessage/login`
* [on Logout](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-API-Doc#351-post) : `POST /api/pushMessage/logout/`

## 3. Details

### 3.1 Pushmessage History:

#### 3.1.1 GET
----
  Returns data about sent Pushmessages

* _**URL:**_  `/api/pushMessage`

* _**Method:**_  `GET`
  
*  **URL Params:**

   _**Required:**_  `none`

* _**Data Params:**_   `none`

* _**Auth required:**_ `yes/no?`
* _**Permission required:**_ `yes/no?`

* **Success Response:**

  * _**Code:**_ 200 <br />
    _**Content:**_ `List<ViewPushMessageDTO`
 
* **Error Response:**

  * _**Code:**_ TODO <br />
    _**Content:**_ `TODO`

  OR

  * _**Code:**_ 401 UNAUTHORIZED <br />
    _**Content:**_ `TODO }`

* **Content examples:**

*One Object of ViewPushMessageDTO*
```
public class ViewPushMessageDTO {
    private Long notificationID;
    private String sentTo;
    private String title;
    private String messageNotification;
    private String messageData;
    private Date date;
}
```

* **Notes:**

- Display all Information about sent Messages. Will be used to track Messages. Optional -> Statistics!

#### 3.3.2 POST 
----
  _Saves one Pushmessage in Database_

* _**URL:**_  `/api/pushMessage`

* _**Method:**_  `POST`
  
*  **URL Params:**

   _**Required:**_  `none`

* _**Data Params:**_   `ViewPushMessageDTO`

* _**Auth required:**_ `yes/no?`
* _**Permission required:**_ `yes/no?`

* **Success Response:**

  * _**Code:**_ 200 <br />
    _**Content:**_ `TODO`
 
* **Error Response:**

  * _**Code:**_ TODO <br />
    _**Content:**_ `TODO`

  OR

  * _**Code:**_ 401 UNAUTHORIZED <br />
    _**Content:**_ `TODO }`

* **Content examples:**

*One Object of ViewPushMessageDTO*
```
public class ViewPushMessageDTO {
    private Long notificationID;
    private String sentTo;
    private String title;
    private String messageNotification;
    private String messageData;
    private Date date;
}
```

* **Notes:**

- Display all Information about sent Messages. Will be used to track Messages. Optional -> Statistics!

### 3.2 Firebase Token:
#### 3.2.1 POST
----
  _Saves instanceID in Database_

* _**URL:**_  `/api/pushMessage/firebaseToken`

* _**Method:**_  `POST`
  
*  **URL Params:**

   _**Required:**_  `none`

* _**Data Params:**_   `MapPushWithPersitentTokenDTO` -JSON (required)

* _**Auth required:**_ `yes/no?`
* _**Permission required:**_ `yes/no?`

* **Success Response:**

  * _**Code:**_ 200 <br />
    _**Content:**_ `TODO`
 
* **Error Response:**

  * _**Code:**_ TODO <br />
    _**Content:**_ `TODO`

  OR

  * _**Code:**_ 401 UNAUTHORIZED <br />
    _**Content:**_ `TODO }`

* **Content examples:**

*One Object of MapPushWithPersistentTokenDTO*
```
public class MapPushWithPersitentTokenDTO {

    private String instanceID;   //Firebase instanceID
    private String series;       // PersistentToken->series
}

JSON:

{
   "instanceID" : "xxxInstanceID"
   "series"     : "persistentToken->series"
}
```

* **Notes:**

   _Maps instanceID with a PersistentToken via series._
  - instanceID (required)
  - series (optional)

#### 3.2.2 DELETE 

----
  _Deletes a instanceID/series relation in Database_

* _**URL:**_  `/api/pushMessage/firebaseToken`

* _**Method:**_  `DELETE`
  
*  **URL Params:**

   _**Required:**_  `none`

* _**Data Params:**_   `MapPushWithPersitentTokenDTO` -JSON (required)

* _**Auth required:**_ `yes/no?`
* _**Permission required:**_ `yes/no?`

* **Success Response:**

  * _**Code:**_ 200 <br />
    _**Content:**_ `TODO`
 
* **Error Response:**

  * _**Code:**_ TODO <br />
    _**Content:**_ `TODO`

  OR

  * _**Code:**_ 401 UNAUTHORIZED <br />
    _**Content:**_ `TODO }`

* **Content examples:**

*One Object of MapPushWithPersistentTokenDTO*
```
public class MapPushWithPersitentTokenDTO {

    private String instanceID;   //Firebase instanceID
    private String series;       // PersistentToken->series
}

JSON:

{
   "instanceID" : "xxxInstanceID"
   "series"     : "persistentToken->series"
}
```

* **Notes:**

   _Deletes Database entry based on instanceID_
  - instanceID (required)
  - series (not relevant)

### 3.3 Change Subscription:
#### 3.3.1 POST
----
  _Subscribes/unsubscribes instanceID from Messaging Service_

* _**URL:**_  `/api/pushMessage/subscribed/{subscribed}`

* _**Method:**_  `POST`
  
*  **URL Params:**

   _**Required:**_  `subscribed/:subscribed` -> (boolean(true/false)

* _**Data Params:**_   `none`

* _**Auth required:**_ `yes/no?`
* _**Permission required:**_ `yes/no?`

* **Success Response:**

  * _**Code:**_ 200 <br />
    _**Content:**_ `TODO`
 
* **Error Response:**

  * _**Code:**_ TODO <br />
    _**Content:**_ `TODO`

  OR

  * _**Code:**_ 401 UNAUTHORIZED <br />
    _**Content:**_ `TODO }`

* **Content examples:**

*One Object of MapPushWithPersistentTokenDTO*
```
public class MapPushWithPersitentTokenDTO {

    private String instanceID;   //Firebase instanceID
    private String series;       // PersistentToken->series
}

JSON:

{
   "instanceID" : "xxxInstanceID"
   "series"     : "persistentToken->series"
}
```

* **Notes:**

  - instanceID (required)
  - series (not relevant)

### 3.4 Login: 
#### 3.4.1 POST
----
  _Maps instanceID with series(Session) -relation_

* _**URL:**_  `/api/pushMessage/login`

* _**Method:**_  `POST`
  
*  **URL Params:**

   _**Required:**_  `none`

* _**Data Params:**_   `MapPushWithPersistentTokenDTO` - JSON

* _**Auth required:**_ `yes/no?`
* _**Permission required:**_ `yes/no?`

* **Success Response:**

  * _**Code:**_ 200 <br />
    _**Content:**_ `TODO`
 
* **Error Response:**

  * _**Code:**_ TODO <br />
    _**Content:**_ `TODO`

  OR

  * _**Code:**_ 401 UNAUTHORIZED <br />
    _**Content:**_ `TODO }`

* **Content examples:**

*One Object of MapPushWithPersistentTokenDTO*
```
public class MapPushWithPersitentTokenDTO {

    private String instanceID;   //Firebase instanceID
    private String series;       // PersistentToken->series
}

JSON:

{
   "instanceID" : "xxxInstanceID"
   "series"     : "persistentToken->series"
}
```

* **Notes:**

  - instanceID (required)
  - series (required)

### 3.5 Logout: 
#### 3.5.1 POST

----
  _Unloads instanceID with series(Session) -relation_

* _**URL:**_  `/api/pushMessage/logout`

* _**Method:**_  `POST`
  
*  **URL Params:**

   _**Required:**_  `none`

* _**Data Params:**_   `MapPushWithPersistentTokenDTO` - JSON

* _**Auth required:**_ `yes/no?`
* _**Permission required:**_ `yes/no?`

* **Success Response:**

  * _**Code:**_ 200 <br />
    _**Content:**_ `TODO`
 
* **Error Response:**

  * _**Code:**_ TODO <br />
    _**Content:**_ `TODO`

  OR

  * _**Code:**_ 401 UNAUTHORIZED <br />
    _**Content:**_ `TODO }`

* **Content examples:**

*One Object of MapPushWithPersistentTokenDTO*
```
public class MapPushWithPersitentTokenDTO {

    private String instanceID;   //Firebase instanceID
    private String series;       // PersistentToken->series
}

JSON:

{
   "instanceID" : "xxxInstanceID"
   "series"     : "persistentToken->series"
}
```

* **Notes:**

  - instanceID (required)
  - series (required)



