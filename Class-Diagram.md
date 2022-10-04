## Class candidates (according to the SIAOUT criteria)
![image](https://user-images.githubusercontent.com/49614279/193819527-f9222404-f084-41fb-a8a8-1c92a5b2b721.png) \
In accordance with the SIAOUT criteria, the Feedback class did not score 4 points, so it was moved to the properties of the UserAccount class.

## Class Diagram
![image](https://user-images.githubusercontent.com/49614279/193819378-86a0f1e3-c24b-41c6-87de-98665db574a6.png)

#### Class UserAccount
The main account management class
contains information about the user, tasks with which he previously worked, the user's rating, as well as feedback that the user left.

#### Class Client && Master
Separation by roles into client and master, the client creates a task, forming a schedule element to which the master can connect through accepting the task. \
The client can change the task. \
The master has a verification status, and can also accept tasks and refuse them.

#### Class TaskShedule
Managing the master and client meeting. \
Here, the task status changes depending on external manipulations, appointment appointments and meeting notifications.
#### Class Task
Storing information about the task, as well as creating it. 
#### Class MasterVerification
The verification process of the master in accordance with his documents, gives the master the verification status.

