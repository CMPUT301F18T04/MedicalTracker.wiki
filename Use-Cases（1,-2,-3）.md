* This page is for describing (using detailed textual use cases) the tasks for using the application.
* This page presents use case for Task Basics, Record Details and User Profile.
<br/>

#### ID is an unique id we have assigned to each use case and use story is the use story that the use case is related to.
<br/>

**1. Task Bases**

* As a patient I want to record my problems, each denoted with a title, date started, and a brief description.

|        |      |
|:-------|:------------|
| ID  | 1.1  | 
| Name  | Record patients problems |
| Actor(s)| Patient |
| Description  | The patients can change their title of problems, date information, the description of problems |
|User Story| US 01.01.01 |
|Trigger|The user has an account |
|Precondition| The user is a patient  |
|Postcondition| Data gets stored in the App|
|Basic Flow|  1. The user chooses the record problem option <br/>    2.The choice takes the user to another page to record   <br/> |
|Exception| None  |

* As a patient, I want the maximum length of the task title to be at least 30 characters.

|        |      |
|:-------|:------------|
| ID  | 1.2  | 
| Name  | Maximum characters in title |
| Actor(s)| Patient |
| Description  | The task title can only have at least 30 characters |
|User Story| US 01.01.02 |
|Trigger| The user chooses to enter over 30 characters for title  |
|Precondition| Title is entered |
|Postcondition| Title within the limit is stored in the App  |
|Basic Flow|  1. The user fills in title  <br/> |
|Exception| Error message occurs if it is over 30 characters|

* As a patient, I want the maximum length of the task description to be at least 300 characters.

|        |      |
|:-------|:------------|
| ID  | 1.3  | 
| Name  | Maximum characters in description |
| Actor(s)| Patient |
| Description  | The limit of words in description can only have at least 30 characters |
|User Story| US 01.01.03 |
|Trigger| The user chooses to enter over 300 characters for description   |
|Precondition| Description is entered |
|Postcondition| None |
|Basic Flow|  1. The user fills in description  <br/>   2. Error message occurs if it is over 300 characters <br/>  |
|Exception| Error message occurs if it is over 300 characters|

* As a patient, I want to view a list of my problems, with their titles, dates, and number of records.

|        |      |
|:-------|:------------|
| ID  | 1.4  | 
| Name  | List problem and show the history |
| Actor(s)| Patient |
| Description  | Show the problem history that includes their titles, dates, number of records |
|User Story| US 01.02.01 |
|Trigger| None |
|Precondition| The user is a patient |
|Postcondition| None |
|Basic Flow|  1. The list is displayed on the main page  <br/>  2. pressing the list, return to a more information page|
|Exception| None|

* As a patient, I want to edit the details for any one of my problems.

|        |      |
|:-------|:------------|
| ID  | 1.5  | 
| Name  | Edit the problem to change data |
| Actor(s)| Patient |
| Description  | Edit details for list of the history problem |
|User Story| US 01.03.01 |
|Trigger|The user chooses to edit details of a problem|
|Precondition| There exists a problem to edit |
|Postcondition| New changes gets stored in App |
|Basic Flow|  1. The user chooses a problem to edit   <br/>    2. pressing the list for a longtime, it has edit option|
|Exception| None|

* As a patient, I want to delete a problem of mine.

|        |      |
|:-------|:------------|
| ID  | 1.6  | 
| Name  | delete the problem |
| Actor(s)| patient |
| Description  | delete a problem in history |
|User Story| US 01.04.01 |
|Trigger| The user chooses to delete a problem |
|Precondition| There is a problem to delete |
|Postcondition| Data gets wiped from the App |
|Basic Flow|  1. The user press the problem in the list for a longtime   <br/>    2. Then,it has edit or delete button  <br/> 3. press delete, it will show a information to mentioned if you want delete  <br/>  4. press yes|
|Exception| None|

* As a patient I want to add records (photos, locations, comments) to problems.

|        |      |
|:-------|:------------|
| ID  | 1.7  | 
| Name  | Add records in problems |
| Actor(s)| Patient |
| Description  | Add photo, location and comments in problems |
|User Story| US 01.05.01 |
|Trigger|The user chooses to add records |
|Precondition| The user is a patient|
|Postcondition| New data gets stored in the App |
|Basic Flow|  1. The user chooses the add records option   <br/>    2. The choice will take the user to another page <br/>   3. The user then enters information about the new record|
|Exception| Error message occurs if the problem does not exist|
<br/>

**2. Record Details**

* As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.

|        |      |
|:-------|:------------|
| ID  | 2.1  | 
| Name  | View all the records |
| Actor(s)| Patient, Care provider |
| Description  | Review the records include the title, description and photo etc... |
|User Story| US 02.01.01 |
|Trigger| The user chooses to view records |
|Precondition| There is a record to view |
|Postcondition| None |
|Basic Flow|  1. The user chooses a records to view  <br/>    2. The choice will take the user to a detailed view page |
|Exception| None|

* As a patient, I want to add records to problems.

|        |      |
|:-------|:------------|
| ID  | 2.2  | 
| Name  | Add records |
| Actor(s)| Patient |
| Description  | Add the record in one problem |
|User Story| US 02.02.01 |
|Trigger|The user chooses to add records |
|Precondition| The user is a patient |
|Postcondition| New data gets stored in the App |
|Basic Flow|  1. The user chooses the add record option   <br/>    2. The choice will take the user to another page to enter information  <br/> |
|Exception| Error message occurs if the problem does not exist|

* As a patient, records can have a geo-location.

|        |      |
|:-------|:------------|
| ID  | 2.3  | 
| Name  | Add records |
| Actor(s)| Patient |
| Description  | Getting a geo-location in adding the record |
|User Story| US 02.03.01 |
|Trigger| The user chooses to have a geo-location for a record |
|Precondition| There is a problem for adding location |
|Postcondition| New data gets stored in the App |
|Basic Flow|  1. The user adds a problem <br/>    2. The user chooses the add location option   <br/>|
|Exception|None|

* As a patient, records can have a body location.

|        |      |
|:-------|:------------|
| ID  | 2.4  | 
| Name  | Add records about body location |
| Actor(s)| Patient |
| Description  | Add the record in their body location |
|User Story| US 02.04.01 |
|Trigger|The user chooses to add body location |
|Precondition| There exists a record to add body location to |
|Postcondition| New data gets stored in the App |
|Basic Flow|  1. The user adds a record<br/>    2. The user chooses the add body location option  <br/>|
|Exception| None|

* As a patient, records can have a title and comment.

|        |      |
|:-------|:------------|
| ID  | 2.5  | 
| Name  | Add records about body location |
| Actor(s)| Patient |
| Description  | Add the record that include the title and comment |
|User Story| US 02.05.01 |
|Trigger| The user chooses to add records |
|Precondition| The user is a patient |
|Postcondition| New data gets stored in the App |
|Basic Flow|  The user chooses add record option|
|Exception| None|

* As a patient, records can have a photo.

|        |      |
|:-------|:------------|
| ID  | 2.6  | 
| Name  | Add records about body location |
| Actor(s)| Patient |
| Description  | Add the record that include the title and comment |
|User Story| US 02.06.01 |
|Trigger| The user chooses to add records |
|Precondition| The user is a patient |
|Postcondition| New photo gets stored in the App |
|Basic Flow|  1. The user chooses add record option <br/> 2. The user chooses upload a photo option|
|Exception| None|

* As care provider, I want to add new comment records to a problem for my patients.

|        |      |
|:-------|:------------|
| ID  | 2.7  | 
| Name  | Add records about body location |
| Actor(s)| Care provider |
| Description  | Add the new comment record for patients |
|User Story| US 02.07.01 |
|Trigger| The user wishes to add a comment  |
|Precondition| The user is a care-provider |
|Postcondition| New data gets stored in the App |
|Basic Flow|  1. The user checksout a record <br/> 2. The user chooses the add comment option|
|Exception| Error message occurs if the record does not exist|

* As a patient, records have a timestamp.

|        |      |
|:-------|:------------|
| ID  | 2.8  | 
| Name  | Records has a timestamp |
| Actor(s)| Patients |
| Description  | Add record it will get a time automatically |
|User Story| US 02.08.01 |
|Trigger| The user wishes to add a record |
|Precondition| A record is added by the user who is a patient |
|Postcondition| Timestamp gets stored in the App |
|Basic Flow|  The user chooses add record option|
|Exception| None|

* As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.

|        |      |
|:-------|:------------|
| ID  | 2.9  | 
| Name  | Get some method to make my photo |
| Actor(s)| Patients |
| Description  | Some method/Hints of helping User to take consistent photos in order to convenient for doctor to see |
|User Story| US 02.09.01 |
|Trigger| The mention "?" signal|
|Precondition| The patients already filled all other information about their problem |
|Postcondition| The photo saved in the App |
|Basic Flow|  1.  The user chooses photo taking option in the record page  <br/>    2. The user can then pull up gallery to show multiple photos for showing progression|
|Exception| None|
<br/>

**3. User Profile**

* As a patient, I want a profile with a unique userid and my contact information.

|        |      |
|:-------|:------------|
| ID  | 3.1  | 
| Name  | User-id is unique |
| Actor(s)| Patients |
| Description  | A profile with a unique user-id and my contact information in patients |
|User Story| US 03.01.01 |
|Trigger| The user signs up for an account|
|Precondition| The person wishes to become a user(patient) of the App |
|Postcondition| A unique id for that user is stored in the App |
|Basic Flow|  1. The user chooses to sign up for an account <br/> 2. The user successfully sign up for an account  |
|Exception| Error message occurs if the userid already exists|

* As a patient, I want the minimum user-id to be at least 8 characters.

|        |      |
|:-------|:------------|
| ID  | 3.2  | 
| Name  | Check the limit of user-id |
| Actor(s)| Patients |
| Description  | The minimum user-id to be at least 8 characters |
|User Story| US 03.01.02 |
|Trigger| The user is signing up for an account |
|Precondition| The user is a patient |
|Postcondition| Error message if it's over limit |
|Basic Flow| 1. The user chooses to sign up for an account <br/> 2. The user is in the process of entering user id|
|Exception| Error message occurs if the userid length is less than 8 characters|

* As a patient, I want the contact information to include an email address and a phone number.

|        |      |
|:-------|:------------|
| ID  | 3.3  | 
| Name  | Contact information |
| Actor(s)| Patients |
| Description  | Contact information to include an email address and a phone number |
|User Story| US 03.01.03 |
|Trigger| Login or signup |
|Precondition| The user is Logining in or signing up|
|Postcondition| None |
|Basic Flow|  1. The user is in the account detail page  <br/>    2. The App will command the user to enter email address and phone number in correct form   |
|Exception| None|

* As a patient, I want to edit the contact information in my profile.

|        |      |
|:-------|:------------|
| ID  | 3.4  | 
| Name  | Edit the contact information |
| Actor(s)| Patients |
| Description  | Edit the contact information in my profile |
|User Story| US 03.02.01 |
|Trigger| The user chooses to edit the contact information page |
|Precondition| The person must be a registered user of the App |
|Postcondition| New edits gets stored in the App |
|Basic Flow|  1. The user is in the account detail page  <br/>    2. The user changes the information that they wish to change <br/> 3. The user confirms all the changes |
|Exception| Error message occurs if the required fields are not filled in|

* As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

|        |      |
|:-------|:------------|
| ID  | 3.5  | 
| Name  | Retrieve information |
| Actor(s)| Patients, Care provider |
| Description  | People can retrieve their information in any time. |
|User Story| US 03.03.01 |
|Trigger| The user wishes to see the contact information of a user |
|Precondition| A username is shown |
|Postcondition| None |
|Basic Flow|  1.  The user looks for a user <br/> 2. The user can chooses the user that they wish to see the contact information of|
|Exception| None|

* As a patient or care provider, I do not want to have to ever use a password, remember a password, or have to care about a password. If I need security tokens or anything like that it must be hidden from me.

|        |      |
|:-------|:------------|
| ID  | 3.6  | 
| Name  | Login requirement |
| Actor(s)| Patients, Care provider |
| Description  | People can login by scanning the QR code instead of using a password|
|User Story| US 03.04.01 *new* |
|Trigger| The user wishes to login the app by using their username or scanning their QR code |
|Precondition| The account is the user's own account |
|Postcondition| None |
|Basic Flow|  1.  The user login on the previous machines by using their username <br/> 2. The user chooses new machine and scans the previous machine's QR code as security detection|
|Exception| None|


* As a patient or care provider, when I use a new device I want to be able to use the same profile.

|        |      |
|:-------|:------------|
| ID  | 3.7  | 
| Name  | Same profile form |
| Actor(s)| Patients, Care provider |
| Description  | User can see the same profile |
|User Story| US 03.05.01 *new* |
|Trigger| The user goes to slide bar with the option "profile" |
|Precondition| Must be a registered user of the App |
|Postcondition| None |
|Basic Flow|  1. The user goes to slide bar "Profile" option  <br/> 2. It has the same form, such as username, email, phone_number etc |
|Exception|None|


* As a patient, I want to be able to share a very short code, or something visually scannable by a photo camera, with a care provider so they can add my profile.

|        |      |
|:-------|:------------|
| ID  | 3.8  | 
| Name  | Share the QR code to doctor |
| Actor(s)| Patients, Care provider |
| Description  | User can share their QR code |
|User Story| US 03.06.01 *new* |
|Trigger| The user needs to add another user|
|Precondition| User of the App |
|Postcondition| The other user gets added to the current user's user list |
|Basic Flow|  1. In the side bar, it has a OR code option  <br/> 2. You can provide the QR code for doctor to scan <br/> 3. Doctor can use "+" to scan patient QR code|
|Exception| Error message if the QR code not exists or has already been scanned|

* As a patient, I want to be able to share a very short code, or something visually scannable by a photo camera, with myself so I can enable a new device to browse as me.

|        |      |
|:-------|:------------|
| ID  | 3.8  | 
| Name  | Share the QR code to new machine |
| Actor(s)| Patients, Care provider |
| Description  | User can share their QR code to login new machine |
|User Story| US 03.07.01 *new* |
|Trigger| The user needs to sign into a new device|
|Precondition| Login or signup on old machine |
|Postcondition| All the information gets transferred onto new device |
|Basic Flow|  1. Patient use old machine's QR code to login new machine   <br/> 2. Input the username Then it will need scan the old machine's QRcode |
|Exception| Error message if the QR code not exists or has already been scanned|
<br/>