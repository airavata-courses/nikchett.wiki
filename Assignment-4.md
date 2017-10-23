This assignment is for the implementation of the notification system of the allocation manager.
Allocation Manager is a feature that allows allocation of resources on request by the user and    management of the allocations.
 The Allocation consists of three types of roles –
 User – Requests for an allocation.
 Admin – Initiates and manages the review process, 
 Reviewer – Reviews the allocation request submitted by the user.  	
 Notification Module handles the following functions
Send notification/email to admin, reviewers about a new process.
Notify updates of the requests to the users.

Example: A user puts in a new request. The request is sent to the Notification Module. The Request Processer will fetch the admin details and send email to the Admin. Once the admin , sets the review process, the notification module will check for the reviewer details and will notify the reviewers.

Things done so far : 
* Multi module maven project with the following components. Notification-Manager Project ( Branch allocation-manager- Go to modules -> allocation-notification-manager)
The API Module (Notification-Receiver) accepts and forwards the request to the Request Processor.
The source folder contains two packages:
org.apache.airavata.allocation.manager.notification.api - The request is exchanged using Apache Thrift
org.apache.airavata.allocation.manager.notification.receiver -  The request is exchanged using RabbitMq (This will be worked on in the future.)
The request is communicated using RabbitMq.

*The Request Processor Module  - (Notificafication-Authenticator) interacts with the database to find the details of the request fetches the details of the users, admin or reviewers associated with the request sends the mailing list to the Email Sender Module.The interaction with the database is using Thrift RPC. The models and the service interfaces are created using Thrift.

* The Email Sender Module (Notification-Sender) will send the emails to the authorized receivers. Currently its displaying a static string. The module will use Apache Commons to send emails and this module is currently being worked on to implement email sending mechanisms similar to Apache Airavata's email sending system.

To set up - refer to pull request - https://github.com/apache/airavata/pull/125/files

Link to the latest commit for source files - https://github.com/nikchett/airavata/commit/6dcf486e9f6a5537ca066bef05b3ec44e330e1f6

**For set up you will need the following installed:**
**Apache Maven , Eclipse , RabbitMq, Thrift**

Steps for running -
* Checkout the allocation-manager in the forked repository. Go to modules -> allocation-notification-manager
* - Import the Notification-Manager project in the allocation-notification-manager as a Existing Maven project in eclipse.
* To run the project, go the org.apache.airavata.allocation.manager.notification.receiver package in the Notification-Receiver module. 
* Currently the sender and receiver files are in one location which will be changed later. Run the NotificationSender.java and NotificationReceiver.java programs.




