Assignment 3 is the initiation of the notification service of a submission request to the Admin in the Allocation Manager.

Please find files in the following link : 
https://github.com/nikchett/airavata/commit/393532ab087199e4b6022fd605970add1816193a

The current program takes a request id which is sent to the server. The server sends this request id to admin via email and then returns string response.

Steps to run - 
1.Clone the repo
2.cd /airavata/NotifySubmission/NotifySubmission/target
3. First start the server - java -cp Demo-1.0.jar com.notifySubmission.server.NotifySubmissionServer
4. Then start the client - java -cp Demo-1.0.jar com.notifySubmission.server.NotifySubmissionClient

Expected client output 
----------------------
Received 1
Request processed1001

Check if the email is sent 
username - demosga123@gmail.com
password - sgauser123

Presently, the parameters are hardcoded but will be dynamic in the future implementations. 

PR Request - https://github.com/apache/airavata/pull/125

 
