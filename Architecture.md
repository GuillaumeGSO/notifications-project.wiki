# (WIP)

### Layers
**Controller**
POST send-notification     GET get-ui-notifications

**Services**
INotificationService

**DAO**
Mocked Company / User DB     MongoDB UI Notifications

### Controller
**POST send-notification**
payload exemple : { company_id : "123", user_id : "1", notification_type : "leave_balance_reminder"}
notification types allowed : "leave-balance-reminder", "monthly-payslip", "happy_birthday" --> find notification_type in the database
call the INotificationSender.send() service with the all the parameters
Exceptions : ?

**GET get-ui-notifications**
parameter : user-id:string
call the IDaoService.getUINotification(user-id) and returns a list of type UI-Notification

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