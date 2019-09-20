**[HOME](https://github.com/radanii/PACE/wiki/Home)** > **[Push Messaging](https://github.com/radanii/PACE/wiki/Push-Messaging)** > **[Firebase](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase)**

This is the entry Page for the feature Push Messaging!

# Content


* 1 [Overview](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#1-overview)
* 2 [Requirements](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#2-requirements)
  * 2.1 [Client Side Requirements](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#21-client-side-requirements)
  * 2.2 [Server Side requirements](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#22-server-side-requirements)
* 3 [Setting up](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#3-setting-up)
  * 3.1 [Firebase Admin SDK](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#31-firebase-admin-sdk)
  * 3.2 [Quick-Setup](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#32-quick-setup)
  * 3.3 [Firebase with Maven](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#33-firebase-with-maven)
    * 3.3.1 [Add dependencies to 'pom.xml'](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#331-add-dependencies-to-pomxml)
    * 3.3.2 [Private Firebase-project Key](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#332-private-firebase-project-key)
    * 3.3.3 [Init SDK](https://github.com/radanii/PACE/wiki/Push-Messaging#%3A-Firebase333-init-sdk)
      * 3.3.3.1 [Using Enviroment Variables](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#3331-using-enviroment-variables)
      * 3.3.3.2 [Using OAuth 2.0 refresh token - Currently used](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#3332-using-oauth-20-refresh-token---currently-used)
    * 3.3.4 [Sending requests](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Firebase#334-sending-request)

## 1. Overview

This Quick-Workflow is a summary of the Firebase-FCM documentation
-> https://firebase.google.com/docs/cloud-messaging

Firebase, in our Case, the FCM(Firebase Cloud Messaging) is a Service provided by Google to send Pushnotifications to users end devices.

## 2. Requirements
### 2.1 Client Side Requirements
Client Side Requirements
  - Android 4.1 or higher
  - Gradle
  - Google Play Store App installed

### 2.2 Server Side Requirements
  - Able to send properly formatted messages requests to the FCM-Backend
  - Able to handle requests and resend them using exponential back-off, in order to handle different Status-Code responses
  - Able to securely store server authorization credentials and client registration Tokens

## 3. Setting up
### 3.1 Firebase Admin SDK

The Firebase Admin SDK handles authenticating, sending messages and managing topics
If Firebase Admin SDK is not desired, you can use the plain HTTP v1. API.
Firebase Admin SDK is build on top of the HTTP v1. API.

### 3.2 Quick-Setup

**Quick Server Side Workflow:**

  1. Add Firebase dependencies to 'pom.xml'
  2. Get a private_access-Key for FCM through the Firebase Web-App (Firebase needs some Authentication for the relation: Server<->Client-App)
  3. Initialize the Firebase SDKs
  4. Send Notifications, Data, requests

### 3.3 Firebase with Maven
#### 3.3.1 Add dependencies to 'pom.xml'
**1. Add dependencies to 'pom.xml'**
```    <dependency>
   <groupId>com.google.firebase</groupId>
   <artifactId>firebase-admin</artifactId>
   <version>6.9.0</version>
   </dependency>
```

#### 3.3.2 Private Firebase-project Key
In order to call the Firebase API we do need authorization.
The authorization is handled via Googles "Service Accounts".
The private Key is stored as JSON and needs to be safely stored.
The Key can NOT be changed.
In order to get a new private Key, you have to create a new Firebase Project.

### 3.3.3 Init SDK
**There are 2 Options to get access to the private Key:**

#### 3.3.3.1 Using Enviroment Variables
_Set the enviroment variable GOOGLE_APPLICATION_CREDENTIALS to the file path of the Service Accounts JSON-File_

**UNIX **: `export GOOGLE_APPLICATION_CREDENTIALS="/path/to/file/service-account-file.json"`    
**WIN **: `$env:GOOGLE_APPLICATION_CREDENTIALS="C:\path\to\file\service-account-file.json"`    
**This Method is recommended by Firebase due to higher Security**

**Initialize SDK:**

```    
FirebaseOptions options = new FirebaseOptions.Builder()    
                .setCredentials(GoogleCredentials.getApplicationDefault())    
                .setDatabaseUrl("https://<DATABASE_NAME>.firebaseio.com/")    
                .build();    

                FirebaseApp.initializeApp(options);    

```  

#### 3.3.3.2 Using OAuth 2.0 refresh token - Currently used
_Access the 'service-account-file.json' directly in the Code:_
```
FileInputStream refreshToken = new FileInputStream("path/to/refreshToken.json");  // This Line changed

            FirebaseOptions options = new FirebaseOptions.Builder()
              .setCredentials(GoogleCredentials.fromStream(refreshToken))
              .setDatabaseUrl("https://<DATABASE_NAME>.firebaseio.com/")
              .build();

              FirebaseApp.initializeApp(options);
```    

### 3.3.4 Sending request

Docs -> https://firebase.google.com/docs/cloud-messaging/send-message    
Through the Firebase SDK we can send to these Targets:
- Topic Names
- Conditions
- Device Registration Tokens

- Device group names (Node.js only)

Sending Request will be handled by the Firebase SDK.    
If u dont want to let the Firebase SDK handle the request, you have to use the HTTP v1. API    
Basically it is a HTTP-POST request sending JSON Data.    

We can send Data or Notifications.    
    
**Sending to specific Device Registration Tokens:**     
```
// This registration token comes from the client FCM SDKs. This Token is unique for an installed App on a particular Device.
            String registrationToken = "YOUR_REGISTRATION_TOKEN";

            // See documentation on defining a message payload.

            Notification myPushNotification = new Notification("Title", "BodyMessage");

            Message message = Message.builder()
            .setNotification(myPushNotification)      // Will be handled by Android
            .putData("score", "850")                  // needs to be handled by Client-Code
            .putData("time", "2:45")
            .setToken(registrationToken)
            .build();

            // Send a message to the device corresponding to the provided
            // registration token.
            String response = FirebaseMessaging.getInstance().send(message);
            // Response is a message ID string.
            System.out.println("Successfully sent message: " + response);
```
On success, each send method returns a message ID.
The Firebase Admin SDK returns the ID string in the format projects/{project_id}/messages/{message_id}.    
The HTTP protocol response is a single JSON key.
