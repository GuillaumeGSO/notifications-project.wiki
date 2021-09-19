# (WIP) This training project is a backend based on NestJS, Typegoose

It has 3 main modules:

* **company-data** module : simulates the company database with mocked data (stubs)
* **notification-data** module take care of the MongoDB connection (for now, it uses a MongoDB Atlas) but can be easyly replace by a local instance hosted in a docker container.
* **notifications** : the main module that contains controllers and services

**company-data** and **notification-data** are both used by the service layer of the **notification **module


## Controller
The controller only calls the notification module's service layer (NotificationService)

**POST send-notification usage**
payload exemple : 
```
{ 
   companyId : "123", 
   userId : "1", 
   notificationType : "leave-balance-reminder"
}
```
normal response example : 
```
[
    "New UI Notification leave-balance-reminder added for Bob WARWOSKY of MONSTER Inc"
]
TODO : convert in JSON ?
```
exception response example :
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

parameter : userId:string



### IDAOService
* **find_all_notification_type()** : returns string[]
* **get_company_by_id(company_id)** : returns a company object (Interface or ORM or DTO or Schema ?)
* **get_user_by_id(user_id)** : returns a user object

NOTE : try to call the database efficiently : 
* use cache ? (maybe not necessary with MongoDB ?)
* the IDAOService or a filter method in the NotificationService should only return users that has subscribed to a specific channel


### INotificationService
This service implements a strategy pattern to address the right channel according to the notification type

#### interface INotificationSender
method send(notification_type) (may need to add recipient in the parameter)

* **UINotificationSender** implements INotificationSender : send method implements the necessary code to add UINotification to the database is the recipient is subscribed to the "UI channel"

* **EmailNotificationSender** implements INotificationSender : send method implements a mocked-up email sending (console.log) if the recipient is subscribed to the "email channel"

#### **SenderClass** 
has a constructor that inject a INotificationSender as the "sender"
the send method simply call this.sender.send()

#### NotificationService 
implementation that call the senderClass and pass the right sender according to the context

Example : 
`case UINotification:
       sender = new SenderClass(new UINotificationSender)
       sender.send()
`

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

Suggested improvment : changing NotificationTypeEnum by a NotificationType that has a list of Channels (UI, Email, Whatapps etc...)
So the relationship between NotificationType and channel wouldn't be programmatic (parametrized in the DB instead)