**[HOME](https://github.com/radanii/PACE/wiki/Home)** > **[Push Messaging](https://github.com/radanii/PACE/wiki/Push-Messaging)** > **[Bikeman](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman)**

# Content

* 1 [Concept](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#1-concept)
  * 1.1 [Database](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#11-database)
  * 1.2 [Workflow](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#12-workflow)
* 2 [Implementation](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#2-implementation)
  * 2.1 [router.js](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#21-routerjs)
  * 2.2 [service.js](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#22-servicejs)
  * 2.3 [controller.js](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#23-controllerjs)
  * 2.4 [REST-Controller](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#24-rest-controller)
  * 2.5 [Service-Class](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#25-service-class)
  * 2.6 [Repository](https://github.com/radanii/PACE/wiki/Push-Messaging%3A-Bikeman#26-repository)


## 1. Concept
Firebase is a Push-Messaging Service provided by Google. With the Firebase FCM and Firebase Admin SDK we are able to send Push-Messages from our Server to all Clients that has our App installed. With the Admin SDK, which we will use, Google provides us with a prepared API to send Push Messages. The other approach is to build the HTTP-Messages by yourself. See HTTP.1 API for Firebase!
### 1.1 Database
For each App installed on a particular Device, Firebase gives us an "instanceID". The instanceID is a unique Identifier-Token which represents the Device on which the App is installed. The Token will be refreshed on following scenarios.

The app deletes Instance ID
The app is restored on a new device
The user uninstalls/reinstall the app
The user clears app data.
This instanceID needs to be saved persistent. In our scenario we will have 2 possible conditions:

User is not logged in, but App is installed.
User is logged in (a persistentToken is present(session))
The User will have the option to turn ON/OFF Pushnotifications.

Additionally we want to save sent Messages. 

### 1.2 Workflow

Most of the Time the Backend will process Pushnotification automatically on certain patterns. For ex: -station shutdown, -station full, etc... Additionally we want to send "special" Messages manually.

An Admin will have the ability to send Pushnotificaton-Messages via BikeMan-Frontend.
The Admin is capable to set following things:

- Sent to -> to which User we want to send Messages(ALL/ONE/GROUP?)
- Message Title -> Title which will be displayed on Users device
- Message Notificaiotn -> The Message
- Message Data -> (Optional) We can send Data in form of JSON(Key-Value)

Furthermore he can see all sent Pushmessages in the Pushmessaginghistory.

## 2. Implementation
We will start at the GUI-side and go down till we end in the Database.

The GUI of our Pushmessaging-Service contains of 2 Views(HTML).

1. The Main view(pushMessagingMain.html) -> Provides control for Pushmessages

2. The History view(pushMessagingHistory.html) -> Shows sent Pushmessages

The JS Webcontrollers can be found in package ``` webapp.scripts.pushmessaging ```

Our REST-API can be found in ``` de.rwth.idsg.bikeman.web.rest   ```

The API-Endpoint for Pushmessages is : ``` ../api/pushMessage ```
### 2.1 router.js
_Routes the http request to the right Controller and right templates_

```
bikeManApp
    .config(['$stateProvider', '$httpProvider', '$translateProvider', 'USER_ROLES',
        function ($stateProvider, $httpProvider, $translateProvider, USER_ROLES) {
            $stateProvider
                .state('pushMessagesHistory', {
                    url: '/pushMessage',
                    templateUrl: 'views/pushMessagingHistory.html',
                    controller: 'PushMessageHistoryController',
                    resolve:{
                        resolvedPushMessages: ['PushMessage', function (PushMessages) {
                            return PushMessages.getAll();
                       }],

                    },
                    access: {
                        authorizedRoles: [USER_ROLES.all]
                    }
                })
                .state('pushMessagesMain', {
                    url: '/pushMessage/create/',
                    templateUrl: 'views/pushMessagingMain.html',
                    controller: 'PushMessageMainController',
                    access: {
                        authorizedRoles: [USER_ROLES.all]
                    }
                })


        }]);
```

### 2.2 service.js
_Maps self defined Methods to the REST-API(part)_
```
bikeManApp.factory('PushMessage', ['$resource',
    function ($resource) {
        return $resource('api/pushMessage', {}, {
            'getAll': { method: 'GET', isArray: true},
        });
    }]);
```
### 2.3 controller.js

- The PushMessageHistoryController:
  Gets the Pushmessage we got from our API and stores them in $scope so we can access it on GUI-Side

```
bikeManApp.controller('PushMessageHistoryController', ['$scope', 'resolvedPushMessages',
    function ($scope, resolvedPushMessages) {

        $scope.sfPushMessages = resolvedPushMessages;

        //  $scope.pushMessage = [];

    }]);
```

- The PushMessageMainController
  Saves a pushMessage to Database -> $scope.saveMessage

```
bikeManApp.controller('PushMessageMainController', ['$scope', 'PushMessage', '$timeout',
    function ($scope, PushMessage, $timeout) {

        $scope.pmessage = null;
        $scope.createSuccess = false;

        $scope.create = function () {

            $scope.$broadcast('show-errors-check-validity');

            if ($scope.form.$invalid) {
                return;
            }

            PushMessage.save($scope.pmessage,
                function () {
                    $scope.createSuccess = true;
                    $scope.clear();
                    $timeout(function () {
                        $scope.createSuccess = false;
                    }, 1000);
                });
        };

        $scope.clear = function () {
            $scope.$broadcast('show-errors-reset');
            $scope.pmessage = null;
        };

    }]);

```

### 2.4 REST-Controller

The API-Logic can be found in package ``` de.rwth.idsg.bikeman.web.rest``` in the File ``` PushMessageResource.java```
For full API-Documentation see: [API-Doc](https://github.com/velocitymob/bikeman-root/wiki/Push-Messaging%3A-API-Doc)

```
@Slf4j
@RestController
@RequestMapping("/api/pushMessage")    // better solution
public class PushMessageResource {

    @Autowired private PushMessageService pushMessageService;

    @Timed
    @RequestMapping( method = RequestMethod.GET, produces = MediaType.APPLICATION_JSON_VALUE)
    public List<ViewPushMessageDTO> getPushMessageHistory() {
        return pushMessageService.getPushMessageHistory();
    }

    @Timed
    @RequestMapping(method = RequestMethod.POST)
    public void sendPushMessage(@Valid @RequestBody ViewPushMessageDTO pmessageDTO) throws Exception {
         pushMessageService.sendPushMessage(pmessageDTO);
    }

```

### 2.5 Service-Class

_For full Implementatin go to Code!_

```
@Service
@Transactional
@Lazy
public class PushMessageService extends FirebaseMessagingService {
 // EXTENDS FIREBASE SDK !!!!!!! With implemented classes
    private enum FindType {ALL, INIDLOGGED, INIDNOTLOGGED};


    @Autowired
    private PushMessageRepository pushMessageRepository;
    @Autowired
    private PersistentTokenRepository persistentTokenRepository;

    public List<ViewPushMessageDTO> getPushMessageHistory() {
        return pushMessageRepository.findAll();
    }

    private void savePushMessage(ViewPushMessageDTO dto) {
        pushMessageRepository.insertToDB(dto);
    }

    public  void deleteInstanceID(MapPushWithPersitentTokenDTO instanceDTO){
        pushMessageRepository.deleteInstanceID(instanceDTO.getInstanceID());
    }

    public void loadPersitentToken(MapPushWithPersitentTokenDTO instanceDTO){
        pushMessageRepository.loadPersistentToken(instanceDTO);
    }

    public void unloadPersitentToken(MapPushWithPersitentTokenDTO instanceDTO) {
        pushMessageRepository.unloadPersistentToken(instanceDTO);
    }

    public void changeSubscriptionStatus(MapPushWithPersitentTokenDTO instanceDTO, boolean subscribed) {
       ViewPushMessageTokenDTO myToken = pushMessageRepository.getInstanceToken(instanceDTO.getInstanceID());
       pushMessageRepository.changeSubscriptionStatus(myToken, subscribed);

    }


}
```

### 2.6 Repository

The Repository holds CRUD-operations on Database `de.rwth.idsg.bikeman.repository`

```
public interface PushMessageRepository  {
     enum FindType {ALL, INIDLOGGED, INIDNOTLOGGED};

    void insertToDB(ViewPushMessageDTO dto) throws DatabaseException;
    void insertToDB(ViewPushMessageTokenDTO myToken) throws DatabaseException;
    List<ViewPushMessageDTO> findAll() throws DatabaseException;
    BigInteger checkInstanceID(String instanceID);
    List<ViewPushMessageTokenDTO> getInstanceIDS(FindType findType) throws DatabaseException;
    ViewPushMessageTokenDTO getInstanceToken(String instanceID);
    void changeSubscriptionStatus(ViewPushMessageTokenDTO myToken, boolean subscribed);
    void unloadPersistentToken(MapPushWithPersitentTokenDTO instanceDTO);
    void deleteInstanceID(String instanceID);
    void loadPersistentToken(MapPushWithPersitentTokenDTO instanceDTO);

}


```

