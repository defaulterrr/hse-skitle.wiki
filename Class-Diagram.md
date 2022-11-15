## Class candidates (according to the SIAOUT criteria)

| Candidate  | Criteria | Stored Information | Operations |
| ------------- | ------------- | ------------- | ------------- |
| Master  | SIUT  |verification status | accept / decline task, read task |
| Client | SIUT  | address | create task, manage task |
| Task | SAOUT  | tag, description, price, photo, address, status | create, manage, update status |
| TaskSchedule | SIOU | date, task, master+client |  mark InProgress, mark Cancelled, mark Completed, notify appointment, createAppointment |
| Feedback | SIA  | text, rating | 
| UserAccount | ST| login, password, history, rating, name, registrationDate | createAccount, sendFeedback |
| MasterDataVerification | SIAO |  passportData, experience, master, verification status | verify |
| Moderator | IT | - | moderateTask, updateTask |
| TaskStatus | S | Created, InProgress, Fixed, Closed | - |
| Documents | S | Previous positions | - |
| Passport | S | Name, LastName, Date of Birth, PassportNumber| - |

In accordance with the SIAOUT criteria, the Feedback class did not score 4 points, so it was moved to the properties of the UserAccount class.
The same situation is for TaskStatus (moved to Task), Documents and Passport (moved to MasterDataVerification)

## Class Diagram
![image](https://user-images.githubusercontent.com/49614279/202013023-31a0c4e6-8b6b-4f4d-9fae-9ffa37789cdc.png)

#### Class UserAccount
The main account management class
contains information about the user, tasks with which he previously worked, the user's rating, as well as feedback that the user left.

#### Class Feedback
Stores feedback information and updates the user's rating.

#### Class Client && Master
Separation by roles into client and master, the client creates a task, forming a schedule element to which the master can connect through accepting the task. \
The client can change the task. \
The master has a verification status, and can also accept tasks and refuse them.

#### Class Scheduler
Managing the master and client meeting. \
Here, the task status changes depending on external manipulations, appointment appointments and meeting notifications.

#### Class Notifier
Responsible for notifying users about the meeting

#### Class Payment
Designed to manage payment transactions

#### Class Task
Storing information about the task, as well as creating it. 
#### Class Verificator
The verification process of the master in accordance with his documents, gives the master the verification status.
#### Class Moderator
Moderates a created/edited task, approves or declines it, as the result of approving creates TaskSchedule.

## Detailed behavior
![photo_2022-10-23_01-25-00](https://user-images.githubusercontent.com/113180456/197388762-9cb68d7b-14fa-4ca0-a793-0efe489cc8cc.jpg)

