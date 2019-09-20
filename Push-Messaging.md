**[HOME](https://github.com/radanii/PACE/wiki/Home)** > **[Push Messaging](https://github.com/radanii/PACE/wiki/Push-Messaging)**

This is the entry Page for the Feature Push Messaging!

* 1 [Contents](https://github.com/radanii/PACE/wiki/Push-Messaging#1-overview)
* 2 [Requirements](https://github.com/radanii/PACE/wiki/Push-Messaging#2-requirements)
  * 2.1 [Client Side Requirements](https://github.com/radanii/PACE/wiki/Push-Messaging#21-client-side-requirements)
  * 2.2 Server Side requirements
* 3 Setting Up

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


