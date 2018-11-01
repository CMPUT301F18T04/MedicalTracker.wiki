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
|Trigger|The user chooses to record problem |
|Precondition| The patients has a problem in his body and they have their account  |
|Postcondition| Data gets stored in the accounts |
|Basic Flow|  1. Patients login their accounts <br/>    2.it goes the main manual and chooses add image   <br/> 3. Patient can input the title/ date/ brief description about their problem <br/>   4. Patient confirms and the problem is stored in an database.|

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
|Postcondition| None  |
|Basic Flow|  1. The user fills in title  <br/>   2. Error message occurs if it is over 30 characters <br/> |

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
|Basic Flow|  1. The list is displayed on the main page|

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
|Basic Flow|  1. The user chooses a problem to edit   <br/>    2. The choice will take the user to a different page for editing|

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
|Basic Flow|  1. The user chooses a problem to delete   <br/>    2. Confirm the deletion|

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

* As a patient, records can have a geo-location.

|        |      |
|:-------|:------------|
| ID  | 2.3  | 
| Name  | Add records |
| Actor(s)| Patient |
| Description  | Getting a geo-location in adding the record |
|User Story| US 02.03.01 |
|Trigger| The user chooses to have a geo-location for a record |
|Precondition| The patient already filled the problem information and wants to add their location |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the history thumbnail rows   <br/>    2. Press record button it will go to the record page  <br/>   3. You can press location. <br/> 4. It will show a map(same as google map), if the location is not correct, you can enter a correct location by hand-type. <br/> 5.It will return to the record page and it will already added <br/> 6.When you finished, press the confirm button to go back to the main page|

* As a patient, records can have a body location.

|        |      |
|:-------|:------------|
| ID  | 2.4  | 
| Name  | Add records about body location |
| Actor(s)| Patient |
| Description  | Add the record in their body location |
|User Story| US 02.04.01 |
|Trigger|Add record button |
|Precondition| Record button in the top right of main page |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the history thumbnail rows   <br/>    2. Press record button it will go to the record page  <br/>   3. You can add the body location to press body dolls <br/> 4. If finished, press the confirm button to go back to the main page|

* As a patient, records can have a title and comment.

|        |      |
|:-------|:------------|
| ID  | 2.5  | 
| Name  | Add records about body location |
| Actor(s)| Patient |
| Description  | Add the record that include the title and comment |
|User Story| US 02.05.01 |
|Trigger| Add record button |
|Precondition| Record button in the top right of main page |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the history thumbnail rows   <br/>    2. Press record button it will go to the record page  <br/>   3. You can add the title and comment about your problem <br/> 4. If finished, press the confirm button to go back to the main page|

* As a patient, records can have a photo.

|        |      |
|:-------|:------------|
| ID  | 2.6  | 
| Name  | Add records about body location |
| Actor(s)| Patient |
| Description  | Add the record that include the title and comment |
|User Story| US 02.06.01 |
|Trigger| Add record button |
|Precondition| Record button in the top right of main page |
|Postcondition| New photo gets stored in App |
|Basic Flow|  1. In the history thumbnail rows   <br/>    2. Press record button it will go to the record page  <br/>   3. You can see a camera button and press it <br/> 4. It will go to take picture, you can press yes than go back to the record <br/> 5. It will go back to the record page and if your confirm, it will go to history and show it in the main page.|

* As care provider, I want to add new comment records to a problem for my patients.

|        |      |
|:-------|:------------|
| ID  | 2.7  | 
| Name  | Add records about body location |
| Actor(s)| Care provider |
| Description  | Add the new comment record for patients |
|User Story| US 02.07.01 |
|Trigger| Add button |
|Precondition| In the history thumbnail rows |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the history thumbnail rows, you can see a add button   <br/>    2. Press add button it will go to the add information page  <br/>   3. You can see all the information about the patients <br/> 4. It has a comment multiple text view, you can add comments in here <br/> 5. When you finished, press confirm button and Then go back to the main page.|

* As a patient, records have a timestamp.

|        |      |
|:-------|:------------|
| ID  | 2.8  | 
| Name  | Records has a timestamp |
| Actor(s)| Patients |
| Description  | Add record it will get a time automatically |
|User Story| US 02.08.01 |
|Trigger| Add button |
|Precondition| In the history thumbnail rows |
|Postcondition| Timestamp gets stored in App |
|Basic Flow|  1. In the history thumbnail rows, you can see a add record button   <br/>    2. Press add record button it will go to the record page  <br/>   3. You can see all the information of you <br/> 4. When you add or change the record it will automatically get a record time <br/> 5. When you finished, press confirm button and Then go back to the main page.|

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
|Basic Flow|  1.  When you take the photo in record page, press the camera button  <br/>    2. It will start to take photo, but in the top you can see a "?" signal  <br/>   3. Press "?", it will give some Hints to tell you some methods about how to take a clearly photo  <br/> 4. When you finished, press add button, then it will stored in App|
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
|Trigger| Login or signup |
|Precondition| The use is patient |
|Postcondition| None |
|Basic Flow|  1. When you has a account you can login   <br/>    2. If you do not have account press the signup  <br/>   3. During the signup, it has a lots of information that you need to fill <br/> 4. The user-id is unique and it is automatically check |

* As a patient, I want the minimum user-id to be at least 8 characters.

|        |      |
|:-------|:------------|
| ID  | 3.2  | 
| Name  | Check the limit of user-id |
| Actor(s)| Patients |
| Description  | The minimum user-id to be at least 8 characters |
|User Story| US 03.01.02 |
|Trigger| Signup |
|Precondition| The user is a patient |
|Postcondition| Button and over limit |
|Basic Flow|  1. When you signup the account, the new signup page include the user-id <br/>    2. When you fill the user-id, it will tell you if it is suitable. <br/>   3. If the value is not get 8 character, it will show that it is too low <br/> 4. When you fill all the information, press confirm the you will login |

* As a patient, I want the contact information to include an email address and a phone number.

|        |      |
|:-------|:------------|
| ID  | 3.3  | 
| Name  | Contact information |
| Actor(s)| Patients |
| Description  | Contact information to include an email address and a phone number |
|User Story| US 03.01.03 |
|Trigger| Login or signup |
|Precondition| Login or signup page |
|Postcondition| None |
|Basic Flow|  1. When you signup the accounts, it will show the fill information page   <br/>    2. In this page, you can fill all the information and the phone and email is required  <br/>   3. If you don't have those two, the system cannot confirm <br/> 4. When you finished, press confirm and it will login |

* As a patient, I want to edit the contact information in my profile.

|        |      |
|:-------|:------------|
| ID  | 3.4  | 
| Name  | Edit the contact information |
| Actor(s)| Patients |
| Description  | Edit the contact information in my profile |
|User Story| US 03.02.01 |
|Trigger| Profile |
|Precondition| The right sliding bar |
|Postcondition| New edits gets stored in App |
|Basic Flow|  1. In the right siding bar, it has a profile   <br/>    2. Press the profile, you can saw the information about you  <br/>   3. You can change it  <br/> 4. When you finish, press the confirm <br/> 5. It will save and go back to the main page. |

* As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

|        |      |
|:-------|:------------|
| ID  | 3.5  | 
| Name  | Retrieve information |
| Actor(s)| Patients, Care provider |
| Description  | People can retrieve their information in any time. |
|User Story| US 03.03.01 |
|Trigger| Profile |
|Precondition| A username is shown |
|Postcondition| None |
|Basic Flow|  1.  In the right siding bar, it has a profile   <br/>    2. Press the profile, you can saw the information about you and your doctor  <br/>   3. you can have change your information but you can not change the doctor information <br/> 4. You only have the power to see the information about your doctor that includes the email and name of your doctor <br/>  5. You also can go back to the main page|
