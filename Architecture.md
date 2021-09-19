# (WIP) This training project is a backend based on NestJS, Typegoose

It has 3 main modules:

* **company-data** module : simulates the company database with mocked data (stubs)
* **notification-data** module take care of the MongoDB connection (for now, it uses a MongoDB Atlas) but can be easyly replace by a local instance hosted in a docker container.
* **notifications** : the main module that contains controllers and services

**company-data** and **notification-data** are both used by the service layer of the **notification **module


## Controller
The controller only calls the notification module's service layer (NotificationService)

**POST send-notification usage**
* Payload exemple : 
```
{ 
   companyId : "123", 
   userId : "1", 
   notificationType : "leave-balance-reminder"
}
```
* Normal response example : 
```
[
    "New UI Notification leave-balance-reminder added for Bob WARWOSKY of MONSTER Inc"
]

```
* Exception response example :
```
{
    "statusCode": 400,
    "message": [
        "companyId must be a string",
        "companyId should not be empty"
    ],
    "error": "Bad Request"
}
```
The createNotificationDto object contains class-validator decorators for validations :
* companyId is a mandatory string
* userId is a mandatory string
* notificationType is a mandatory string
* notificationType values allowed : "leave-balance-reminder", "monthly-payslip", "happy-birthday"
The validation process is set in main.ts using a ValidationPipe as global pipe.

**GET get-ui-notifications**

``` http:\\localhost:3000\notifications\10 ```

* Parameter : userId:string

* Response example : 
```
[ 
    {
        "_id": "6145842e25004eb947984bb6",
        "userId": "10",
        "type": "leave-balance-reminder",
        "content": "Please check your leave balance before end of the year",
        "__v": 0
    },
    {
        "_id": "6146ee78634179d861c8f82d",
        "userId": "10",
        "type": "happy-birthday",
        "content": "Happy birthday Bart !",
        "__v": 0
    }
]
```

### NotificationService
This service must be the only one usedby the controller. It controls the logic of the services

* Constructor (dependencies)
  * Company-data service
  * Notification-data service
* Methods

**send_notification(notif: CreateNotificationDto): string[]**

1. Retrieve the company data accessing the company-data DAO service
2. According to the type of notification, instanciates the right SenderProcessor implementation
3. run the SenderProcessor only method : run_event

**get_notifications_for_user(userId: string ): Promise<NotificationData[]**

1. Retrieve a list of notifications from MongoDB for the userId

### EventProcessor service
This contains all the processors that can be instanciated by the NotificationService according to notification type.
* **PayReadyEventProcessor**: instanciate and run the Email Strategy for all users that are subscribed to the email channel or those who belong to a company that subscribed email channel
* **EndOfYearEventProcessor**: instanciate and run the UI Notification Strategy with the same user conditions
* **BirthdayEventProcessor**: instanciate and run both Email and UI Notification Strategy with the same user conditions


***

### INotificationService
This service implements a strategy pattern to address the right channel according to the notification type

#### interface INotificationSender
method send(notification_type) (may need to add recipient in the parameter)

* **UINotificationSender** implements INotificationSender : send method implements the necessary code to add UINotification to the database is the recipient is subscribed to the "UI channel"

* **EmailNotificationSender** implements INotificationSender : send method implements a mocked-up email sending (console.log) if the recipient is subscribed to the "email channel"

#### **SenderClass** 
has a constructor that inject a INotificationSender as the "sender"
the send method simply call this.sender.send()




### Models
**Company**

* companyName: String
* ...
* [blahblah]
* ...
* users: Users [ ]
* subscribed_notification_types : NotificationTypeEnum [ ]


**Users**

* firstName: String
* ...
* [blahblah]
* ...
* subscribed_notification_types : NotificationTypeEnum [ ]

### How to add new NotificationType and/or Channels

