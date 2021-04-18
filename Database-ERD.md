![Entity Relationship Diagram](https://i.ibb.co/nkgK6Kb/ERD.png)


***

## PERSON
* PK_Person_ID
* firstname
* lastname
* username
* password_hash
* email
* role

***

## TEMPLATE
* PK_Template_ID
* name
* temp_subject
* temp_body

***

## MESSAGE
* PK_Message_ID
* FK_Person_ID_from
  * (1:1) `PERSON` sends (0:M) `MESSAGE`
* FK_Template_ID
  * (0:1) `TEMPLATE` constructs (0:M) `MESSAGE`
* subject
* textbody
* datetime

***

## RECIPIENT
* PK_RecipientList_ID
* FK_Person_ID
  * (1:1) `PERSON` is (0:M) `RECIPIENT`
* FK_Message_ID
  * (1:1) `MESSAGE` has (0:M) `RECIPIENT`

***

