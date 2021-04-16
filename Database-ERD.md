![Entity Relationship Diagram](https://i.ibb.co/C0Np15w/ERD.png)


***

## PERSON
* PK_Person_ID
* firstname
* lastname
* username
* password_hash

***

## SUBSCRIBER
* PK_Subscriber_ID
* FK_Person_ID
* email

***

## EMPLOYEE
* PK_Employee_ID
* FK_Person_ID
* role

***

## MESSAGE
* PK_Message_ID
* subject
* textbody

***

## TEMPLATE
* PK_Template_ID
* FK_Message_ID

***

## NOTIFICATION
* PK_Notification_ID
* FK_Message_ID
* FK_Employee_ID
* datetime

***

## RECIPIENT
* PK_RecipientList_ID
* FK_Subscriber_ID
* FK_Notification_ID
