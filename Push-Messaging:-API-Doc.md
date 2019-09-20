**[HOME](https://github.com/radanii/PACE/wiki/Home)** > **[Push Messaging](https://github.com/radanii/PACE/wiki/Push-Messaging)** > **[API-Doc](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Api-Doc)**

# Content

* 1 [Current internal related]()
* 2 [Current external related]()
* 3 [Details]()
  * 3.1 [Get Pushmessage History : /pushMessage]
  * 3.2 [/pushMessage/firebaseToken]
  * 3.3 [/pushMessage/login]
  * 3.4 [/pushMessage/logout]
  * 3.5 [/pushMessage/subscribed]


## 1. Current internal related

* [Get pushmessages history]() : `GET /api/pushMessage`
* [Save pushmessage]()           : `POST /api/pushMessage`


## 2. Current external related

Each endpoint manipulates information related to the Users-Device whose
Token is provided with the request:

* [Add Firebase Token]() : `POST /api/pushMessage/firebaseToken`
* [Delete Firebase Token]() : `DELETE /api/pushMessage/firebaseToken`
* [Change subscription]() : `POST /api/pushMessage/subscribed/{subscribed}`
* [on Login]() : `POST /api/pushMessage/login`
* [on Logout]() : `POST /api/pushMessage/logout/`

## 3. Details

### 3.1 Get Pushmessage History: /pushMessage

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

### POST /pushMessage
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

### 3.1 POST Firebase Token: /pushMessage/firebaseToken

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
