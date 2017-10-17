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

The assignment 4 implements a multi module maven project with the following components.
The API Module accepts and forwards the request to the Request Processor. - The request is communicated using RabbitMq.

The Request Processor Module  -
interacts with the database to find the details of the request
fetches the details of the users, admin or reviewers associated with the request 
sends the mailing list to the Email Sender Module.

The interaction with the database is using Thrift RPC. The models and the service interfaces are created using Thrift.

The Email Sender Module sends the emails to the authorized receivers.

To set up - refer to pull request - https://github.com/apache/airavata/pull/125/files

For set up you will need the following installed:
Apache Maven , Eclipse , RabbitMq

Use the NotificationManager as the directory. 
In the Notification-API run the client.java and server.java files. 
Verify if the mail is sent to  username - demosga123@gmail.com password - sgauser123

link to the latest commit -https://github.com/nikchett/airavata/commit/75dfe83a0da174a9f02edeeea2adc1bfa9423eb3