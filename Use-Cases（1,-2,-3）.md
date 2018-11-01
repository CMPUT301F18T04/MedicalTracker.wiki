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
| Purpose  | Record patients problems |
| Actor(s)| Patient |
| Description  | The patients can change their title of problems, date information, the description of problems |
|Use Story| US 01.01.01 |
|Trigger|"+" button |
|Precondition| The patients has a problem in his body and they have their account  |
|Postcondition| Data gets stored in the accounts |
|Basic Flow|  1. Patients login their accounts <br/>    2.it goes the main manual and press "+" image   <br/> 3. Patient can input the title/ date/ brief description about their problem <br/>   4. Patient press the apply button, the problem will be stored in a account.|

* As a patient, I want the maximum length of the task title to be at least 30 characters.

|        |      |
|:-------|:------------|
| ID  | 1.2  | 
| Purpose  | Maximum characters in title |
| Actor(s)| Patient |
| Description  | The task title can only have at least 30 characters |
|Use Story| US 01.01.02 |
|Trigger| Fill the blank about title  |
|Precondition| The patient knows their task of the title |
|Postcondition| Return the maximum character if the patient filled illegal  |
|Basic Flow|  1. In the adding record page, the patients can fill the black of the title  <br/>    2. Input the message if it is outweigh 30 characters, it will show a over 30 characters in title blank  <br/> 3. Successful if all the information is legally |

* As a patient, I want the maximum length of the task description to be at least 300 characters.

|        |      |
|:-------|:------------|
| ID  | 1.3  | 
| Purpose  | Maximum characters in description |
| Actor(s)| Patient |
| Description  | The limit of words in description can only have at least 30 characters |
|Use Story| US 01.01.03 |
|Trigger| Fill the blank about description |
|Precondition| The patients know how to describe the description of their problem |
|Postcondition| Return the maximum character if the patients filled blank illegally |
|Basic Flow|  1. In the adding record page, the patients can fill the black of the description about their problem <br/>    2.input the message if it is outweigh 300 characters, it will show a over 300 characters  <br/> 3. Successful if all the information is legally  |

* As a patient, I want to view a list of my problems, with their titles, dates, and number of records.

|        |      |
|:-------|:------------|
| ID  | 1.4  | 
| Purpose  | List problem and show the history |
| Actor(s)| Patient |
| Description  | Show the problem history that includes their titles, dates, number of records |
|Use Story| US 01.02.01 |
|Trigger| Press add button |
|Precondition| Check specific information on a problem |
|Postcondition| On processing |
|Basic Flow|  1. The patients must finished their problem  <br/>    2. It go back to the history and patient can check the title and date in the thumbnail rows <br/> 3. Getting more information can press the record button <br/> 4. In this main page, the top right corner it has a button that is to check the number of records|

* As a patient, I want to edit the details for any one of my problems.

|        |      |
|:-------|:------------|
| ID  | 1.5  | 
| Purpose  | Edit the problem to change data |
| Actor(s)| Patient |
| Description  | Edit details for list of the history problem |
|Use Story| US 01.03.01 |
|Trigger|Edit button |
|Precondition| Edit the information to press the line of each problem, it will show the edit button |
|Postcondition| new changes gets stored in App |
|Basic Flow|  1. Press the rows of the problems history that you want to change   <br/>    2. It can show the edit button in the thumbnail rows <br/> 3. Press the edit button and change the title or description that you want|

* As a patient, I want to delete a problem of mine.

|        |      |
|:-------|:------------|
| ID  | 1.6  | 
| Purpose  | delete the problem |
| Actor(s)| patient |
| Description  | delete a problem in history |
|Use Story| US 01.04.01 |
|Trigger| Delete button |
|Precondition| The patient already have all information about their problem |
|Postcondition| Data gets wiped from the App |
|Basic Flow|  1. Press the rows of the problems history that you want to change   <br/>    2. It can show the delete button in the thumbnail rows <br/> 3. Press the delete button to delete the problem <br/>  4. Successful, the problem is gone.|

* As a patient I want to add records (photos, locations, comments) to problems.

|        |      |
|:-------|:------------|
| ID  | 1.7  | 
| Purpose  | Add records in problems |
| Actor(s)| Patient |
| Description  | Add photo, location and comments in problems |
|Use Story| US 01.05.01 |
|Trigger|Add record button |
|Precondition| Edit the information to press the line of each problem, it will show the edit button |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the edit page it has a record button   <br/>    2. Press add and you can add the photo, location and comments in next page <br/>   3. Press the confirm button to go back to the main page|
<br/>

**2. Record Details**

* As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.

|        |      |
|:-------|:------------|
| ID  | 2.1  | 
| Purpose  | View all the records |
| Actor(s)| Patient, Care provider |
| Description  | Review the records include the title, description and photo etc... |
|Use Story| US 02.01.01 |
|Trigger| Add record button |
|Precondition| The patients already have their problem |
|Postcondition| none |
|Basic Flow|  1. In the history, a list of view show all the problem  <br/>    2. The patients or Care provider wants to review the detail can press the record button in thumbnail line <br/>   3. It will go to record page, that shows all detail problem information. |

* As a patient, I want to add records to problems.

|        |      |
|:-------|:------------|
| ID  | 2.2  | 
| Purpose  | Add records |
| Actor(s)| Patient |
| Description  | Add the record in one problem |
|Use Story| US 02.02.01 |
|Trigger|Add record button |
|Precondition| Record button in the top right of main page |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the history thumbnail rows   <br/>    2. Press record button it will go to the record page  <br/>   3. You can change the location ... if finished, press the confirm button to go back to the main page|

* As a patient, records can have a geo-location.

|        |      |
|:-------|:------------|
| ID  | 2.3  | 
| Purpose  | Add records |
| Actor(s)| Patient |
| Description  | Getting a geo-location in adding the record |
|Use Story| US 02.03.01 |
|Trigger| Add record button |
|Precondition| The patient already filled the problem information and wants to add their location |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the history thumbnail rows   <br/>    2. Press record button it will go to the record page  <br/>   3. You can press location. <br/> 4. It will show a map(same as google map), if the location is not correct, you can enter a correct location by hand-type. <br/> 5.It will return to the record page and it will already added <br/> 6.When you finished, press the confirm button to go back to the main page|

* As a patient, records can have a body location.

|        |      |
|:-------|:------------|
| ID  | 2.4  | 
| Purpose  | Add records about body location |
| Actor(s)| Patient |
| Description  | Add the record in their body location |
|Use Story| US 02.04.01 |
|Trigger|Add record button |
|Precondition| Record button in the top right of main page |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the history thumbnail rows   <br/>    2. Press record button it will go to the record page  <br/>   3. You can add the body location to press body dolls <br/> 4. If finished, press the confirm button to go back to the main page|

* As a patient, records can have a title and comment.

|        |      |
|:-------|:------------|
| ID  | 2.5  | 
| Purpose  | Add records about body location |
| Actor(s)| Patient |
| Description  | Add the record that include the title and comment |
|Use Story| US 02.05.01 |
|Trigger| Add record button |
|Precondition| Record button in the top right of main page |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the history thumbnail rows   <br/>    2. Press record button it will go to the record page  <br/>   3. You can add the title and comment about your problem <br/> 4. If finished, press the confirm button to go back to the main page|

* As a patient, records can have a photo.

|        |      |
|:-------|:------------|
| ID  | 2.6  | 
| Purpose  | Add records about body location |
| Actor(s)| Patient |
| Description  | Add the record that include the title and comment |
|Use Story| US 02.06.01 |
|Trigger| Add record button |
|Precondition| Record button in the top right of main page |
|Postcondition| New photo gets stored in App |
|Basic Flow|  1. In the history thumbnail rows   <br/>    2. Press record button it will go to the record page  <br/>   3. You can see a camera button and press it <br/> 4. It will go to take picture, you can press yes than go back to the record <br/> 5. It will go back to the record page and if your confirm, it will go to history and show it in the main page.|

* As care provider, I want to add new comment records to a problem for my patients.

|        |      |
|:-------|:------------|
| ID  | 2.7  | 
| Purpose  | Add records about body location |
| Actor(s)| Care provider |
| Description  | Add the new comment record for patients |
|Use Story| US 02.07.01 |
|Trigger| Add button |
|Precondition| In the history thumbnail rows |
|Postcondition| New data gets stored in App |
|Basic Flow|  1. In the history thumbnail rows, you can see a add button   <br/>    2. Press add button it will go to the add information page  <br/>   3. You can see all the information about the patients <br/> 4. It has a comment multiple text view, you can add comments in here <br/> 5. When you finished, press confirm button and Then go back to the main page.|

* As a patient, records have a timestamp.

|        |      |
|:-------|:------------|
| ID  | 2.8  | 
| Purpose  | Records has a timestamp |
| Actor(s)| Patients |
| Description  | Add record it will get a time automatically |
|Use Story| US 02.08.01 |
|Trigger| Add button |
|Precondition| In the history thumbnail rows |
|Postcondition| Timestamp gets stored in App |
|Basic Flow|  1. In the history thumbnail rows, you can see a add record button   <br/>    2. Press add record button it will go to the record page  <br/>   3. You can see all the information of you <br/> 4. When you add or change the record it will automatically get a record time <br/> 5. When you finished, press confirm button and Then go back to the main page.|

* As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.

|        |      |
|:-------|:------------|
| ID  | 2.9  | 
| Purpose  | Get some method to make my photo |
| Actor(s)| Patients |
| Description  | Some method/Hints of helping User to take consistent photos in order to convenient for doctor to see |
|Use Story| US 02.09.01 |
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
| Purpose  | User-id is unique |
| Actor(s)| Patients |
| Description  | A profile with a unique user-id and my contact information in patients |
|Use Story| US 03.01.01 |
|Trigger| Login or signup |
|Precondition| The use is patient |
|Postcondition| None |
|Basic Flow|  1. When you has a account you can login   <br/>    2. If you do not have account press the signup  <br/>   3. During the signup, it has a lots of information that you need to fill <br/> 4. The user-id is unique and it is automatically check |

* As a patient, I want the minimum user-id to be at least 8 characters.

|        |      |
|:-------|:------------|
| ID  | 3.2  | 
| Purpose  | Check the limit of user-id |
| Actor(s)| Patients |
| Description  | The minimum user-id to be at least 8 characters |
|Use Story| US 03.01.02 |
|Trigger| Signup |
|Precondition| The user is a patient |
|Postcondition| Button and over limit |
|Basic Flow|  1. When you signup the account, the new signup page include the user-id <br/>    2. When you fill the user-id, it will tell you if it is suitable. <br/>   3. If the value is not get 8 character, it will show that it is too low <br/> 4. When you fill all the information, press confirm the you will login |

* As a patient, I want the contact information to include an email address and a phone number.

|        |      |
|:-------|:------------|
| ID  | 3.3  | 
| Purpose  | Contact information |
| Actor(s)| Patients |
| Description  | Contact information to include an email address and a phone number |
|Use Story| US 03.01.03 |
|Trigger| Login or signup |
|Precondition| Login or signup page |
|Postcondition| None |
|Basic Flow|  1. When you signup the accounts, it will show the fill information page   <br/>    2. In this page, you can fill all the information and the phone and email is required  <br/>   3. If you don't have those two, the system cannot confirm <br/> 4. When you finished, press confirm and it will login |

* As a patient, I want to edit the contact information in my profile.

|        |      |
|:-------|:------------|
| ID  | 3.4  | 
| Purpose  | Edit the contact information |
| Actor(s)| Patients |
| Description  | Edit the contact information in my profile |
|Use Story| US 03.02.01 |
|Trigger| Profile |
|Precondition| The right sliding bar |
|Postcondition| New edits gets stored in App |
|Basic Flow|  1. In the right siding bar, it has a profile   <br/>    2. Press the profile, you can saw the information about you  <br/>   3. You can change it  <br/> 4. When you finish, press the confirm <br/> 5. It will save and go back to the main page. |

* As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

|        |      |
|:-------|:------------|
| ID  | 3.5  | 
| Purpose  | Retrieve information |
| Actor(s)| Patients, Care provider |
| Description  | People can retrieve their information in any time. |
|Use Story| US 03.03.01 |
|Trigger| Profile |
|Precondition| A username is shown |
|Postcondition| None |
|Basic Flow|  1.  In the right siding bar, it has a profile   <br/>    2. Press the profile, you can saw the information about you and your doctor  <br/>   3. you can have change your information but you can not change the doctor information <br/> 4. You only have the power to see the information about your doctor that includes the email and name of your doctor <br/>  5. You also can go back to the main page|
