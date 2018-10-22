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
| Purpose  | record patients problems |
| Actor(s)| patient |
| Description  | the patients can change their title of problems, date information, the description of problems |
|Use Story| US 01.01.01 |
|Trigger|"+" button |
|Precondition| fill those black about title, data and description  |
|Postcondition| Data gets stored in the App |
|Basic Flow|  1.login the accounts or sign up to register the account <br/>    2.it goes the main manual and press "+" image   <br/> 3. it can input the title/ date/ brief description <br/>   4. successful press add button|

* As a patient, I want the maximum length of the task title to be at least 30 characters.

|        |      |
|:-------|:------------|
| ID  | 1.2  | 
| Purpose  | maximum characters in title |
| Actor(s)| patient |
| Description  | the task title can only have at least 30 characters |
|Use Story| US 01.01.02 |
|Trigger|button and over the limit  |
|Precondition| fill those blank about title |
|Postcondition| None |
|Basic Flow|  1. press the "+" go into add information page  <br/>    2. input the message if it is outweigh 30 characters, it will show a over 30 characters in title blank  <br/> 3. when your write, it will successful and when you fill all information, and your press add  <br/>   4.if your press add button all the information will stored |

* As a patient, I want the maximum length of the task description to be at least 300 characters.

|        |      |
|:-------|:------------|
| ID  | 1.3  | 
| Purpose  | maximum characters in description |
| Actor(s)| patient |
| Description  | the limit of words in description can only have at least 30 characters |
|Use Story| US 01.01.03 |
|Trigger|button and over the limit |
|Precondition| fill those blank about description |
|Postcondition| None |
|Basic Flow|  1.  press the "+" go into add information page and press the multiple text view of description  <br/>    2.input the message if it is outweigh 300 characters, it will show a over 300 characters  <br/> 3.when your write, it will successful and when you fill all information, and your press add <br/>   4.if your press add button all the information will stored |

* As a patient, I want to view a list of my problems, with their titles, dates, and number of records.

|        |      |
|:-------|:------------|
| ID  | 1.4  | 
| Purpose  | list problem and show the history |
| Actor(s)| patient |
| Description  | show the problem history that includes their titles, dates, number of records |
|Use Story| US 01.02.01 |
|Trigger|add button |
|Precondition| check the information to press the line of each problem |
|Postcondition| None |
|Basic Flow|  1.  when your finished the add information step your can go back to history list  <br/>    2. in this list, it can show the title date in the thumbnail rows <br/> 3. in this main page, in the top right corner it has a button that is to check the number of records|

* As a patient, I want to edit the details for any one of my problems.

|        |      |
|:-------|:------------|
| ID  | 1.5  | 
| Purpose  | edit the problem to change data |
| Actor(s)| patient |
| Description  | edit details for list of the history problem |
|Use Story| US 01.03.01 |
|Trigger|edit button |
|Precondition| edit the information to press the line of each problem, it will show the edit button |
|Postcondition| new changes gets stored in App |
|Basic Flow|  1. press the rows of the problems history that you want to change   <br/>    2. it can show the edit button in the thumbnail rows <br/> 3. press the edit button and change the title or description that you want|

* As a patient, I want to delete a problem of mine.

|        |      |
|:-------|:------------|
| ID  | 1.6  | 
| Purpose  | delete the problem |
| Actor(s)| patient |
| Description  | delete a problem in history |
|Use Story| US 01.04.01 |
|Trigger|edit button |
|Precondition| edit the information to press the line of each problem, it will show the edit button |
|Postcondition| data gets wiped from the App |
|Basic Flow|  1. press the rows of the problems history that you want to change   <br/>    2. it can show the edit button in the thumbnail rows <br/> 3. press the edit button go to the edit page <br/>  4. there is delete button and press it. Then it will delete and go back to the main page.|

* As a patient I want to add records (photos, locations, comments) to problems.

|        |      |
|:-------|:------------|
| ID  | 1.7  | 
| Purpose  | add records in problems |
| Actor(s)| patient |
| Description  | add photo, location and comments in problems |
|Use Story| US 01.05.01 |
|Trigger|add record button |
|Precondition| edit the information to press the line of each problem, it will show the edit button |
|Postcondition| new data gets stored in App |
|Basic Flow|  1. in the edit page it has a record button   <br/>    2. press add and you can add the photo, location and comments in next page <br/>   3. press the confirm button to go back to the main page|
<br/>

**2. Record Details**

* As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.

|        |      |
|:-------|:------------|
| ID  | 2.1  | 
| Purpose  | view all the records |
| Actor(s)| patient, care provider |
| Description  | review the records include the title, description and photo etc... |
|Use Story| US 02.01.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| none |
|Basic Flow|  1. in the edit page it has a record button   <br/>    2. press record button it will go to the recod page in both patients or care provider <br/>   3. press the confirm button to go back to the main page|

* As a patient, I want to add records to problems.

|        |      |
|:-------|:------------|
| ID  | 2.2  | 
| Purpose  | add records |
| Actor(s)| patient |
| Description  | add the record in one problem |
|Use Story| US 02.02.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| new data gets stored in App |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can change the location ... if finished, press the confirm button to go back to the main page|

* As a patient, records can have a geo-location.

|        |      |
|:-------|:------------|
| ID  | 2.3  | 
| Purpose  | add records |
| Actor(s)| patient |
| Description  | getting a geo-location in adding the record |
|Use Story| US 02.03.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| new data gets stored in App |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can press location. <br/> 4. it will show a map, if the location is current, you can enter. <br/> 5.it will return to the record page and it will already added <br/> 6.when you finished, press the confirm button to go back to the main page|

* As a patient, records can have a body location.

|        |      |
|:-------|:------------|
| ID  | 2.4  | 
| Purpose  | add records about body location |
| Actor(s)| patient |
| Description  | add the record in their body location |
|Use Story| US 02.04.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| new data gets stored in App |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can add the body location to press body dolls <br/> 4. if finished, press the confirm button to go back to the main page|

* As a patient, records can have a title and comment.

|        |      |
|:-------|:------------|
| ID  | 2.5  | 
| Purpose  | add records about body location |
| Actor(s)| patient |
| Description  | add the record that include the title and comment |
|Use Story| US 02.05.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| new data gets stored in App |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can add the title and comment about your problem <br/> 4. if finished, press the confirm button to go back to the main page|

* As a patient, records can have a photo.

|        |      |
|:-------|:------------|
| ID  | 2.6  | 
| Purpose  | add records about body location |
| Actor(s)| patient |
| Description  | add the record that include the title and comment |
|Use Story| US 02.06.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| new photo gets stored in App |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can see a camera button and press it <br/> 4. it will go to take picture, you can press yes than go back to the record <br/> 5. it will go back to the record page and if your confirm, it will go to history and show it in the main page.|

* As care provider, I want to add new comment records to a problem for my patients.

|        |      |
|:-------|:------------|
| ID  | 2.7  | 
| Purpose  | add records about body location |
| Actor(s)| care provider |
| Description  | add the new comment record for patients |
|Use Story| US 02.07.01 |
|Trigger|add button |
|Precondition| in the history thumbnail rows |
|Postcondition| new data gets stored in App |
|Basic Flow|  1. in the history thumbnail rows, you can see a add button   <br/>    2. press add button it will go to the add information page  <br/>   3. you can see all the information about the patients <br/> 4. it has a comment multiple text view, you can add comments in here <br/> 5. when you finished, press confirm button and Then go back to the main page.|

* As a patient, records have a timestamp.

|        |      |
|:-------|:------------|
| ID  | 2.8  | 
| Purpose  | records has a timestamp |
| Actor(s)| patients |
| Description  | add record it will get a time automatically |
|Use Story| US 02.08.01 |
|Trigger|add button |
|Precondition| in the history thumbnail rows |
|Postcondition| timestamp gets stored in App |
|Basic Flow|  1. in the history thumbnail rows, you can see a add record button   <br/>    2. press add record button it will go to the record page  <br/>   3. you can see all the information of you <br/> 4. when you add or change the record it will automatically get a record time <br/> 5. when you finished, press confirm button and Then go back to the main page.|

* As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.

|        |      |
|:-------|:------------|
| ID  | 2.9  | 
| Purpose  | get some method to make my photo |
| Actor(s)| patients |
| Description  | some method of helping me take consistent photos in order to convenient for doctor to see |
|Use Story| US 02.09.01 |
|Trigger| the mention "?" signal|
|Precondition| in the top of the right side, it has a "?" signal |
|Postcondition| none |
|Basic Flow|  1.  when you take the photo in record page, press the camera button  <br/>    2. it will start to take photo, but when you finish in the top you can see a "?" signal  <br/>   3. that is tell you you can see some method to know how to take a photo to help the doctor see it clearly  <br/> 4. when you finished, press add button|
<br/>

**3. User Profile**

* As a patient, I want a profile with a unique userid and my contact information.

|        |      |
|:-------|:------------|
| ID  | 3.1  | 
| Purpose  | userid is unique |
| Actor(s)| patients |
| Description  | a profile with a unique userid and my contact information in patients |
|Use Story| US 03.01.01 |
|Trigger| login or signup |
|Precondition| the use is patient |
|Postcondition| none |
|Basic Flow|  1. when you has a account you can login   <br/>    2. if you donot have account press the signup  <br/>   3. during the signup, it has a lots of information that you need to fill <br/> 4. the userid is unique and it is automatically check |

* As a patient, I want the minimum userid to be at least 8 characters.

|        |      |
|:-------|:------------|
| ID  | 3.2  | 
| Purpose  | check the limit of userid |
| Actor(s)| patients |
| Description  | the minimum userid to be at least 8 characters |
|Use Story| US 03.01.02 |
|Trigger| signup |
|Precondition| the user is a patient |
|Postcondition| button and over limit |
|Basic Flow|  1. when you signup the account, the new signup page include the userid <br/>    2. when you fill the userid, it will tell you if it is suitable. <br/>   3. if the value is not get 8 character, it will show that it is too low <br/> 4. when you fill all the information, press confirm the you will login |

* As a patient, I want the contact information to include an email address and a phone number.

|        |      |
|:-------|:------------|
| ID  | 3.3  | 
| Purpose  | contact information |
| Actor(s)| patients |
| Description  | contact information to include an email address and a phone number |
|Use Story| US 03.01.03 |
|Trigger| login or signup |
|Precondition| login or signup page |
|Postcondition| none |
|Basic Flow|  1. when you signup the accounts, it will show the fill information page   <br/>    2. in this page, you can fill all the information and the phone and email is required  <br/>   3. if you don't have those two, the system cannot confirm <br/> 4. when you finished, press confirm and it will login |

* As a patient, I want to edit the contact information in my profile.

|        |      |
|:-------|:------------|
| ID  | 3.4  | 
| Purpose  | edit the contact information |
| Actor(s)| patients |
| Description  | edit the contact information in my profile |
|Use Story| US 03.02.01 |
|Trigger| profile |
|Precondition| the right sliding bar |
|Postcondition| new edits gets stored in App |
|Basic Flow|  1. in the right siding bar, it has a profile   <br/>    2. press the profile, you can saw the information about you  <br/>   3. and you can change it  <br/> 4. when you finish, press the confirm <br/> 5. it will save and go back to the main page. |

* As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

|        |      |
|:-------|:------------|
| ID  | 3.5  | 
| Purpose  | retrieve information |
| Actor(s)| patients, care provider |
| Description  | people can retrieve their information in any time. |
|Use Story| US 03.03.01 |
|Trigger| profile |
|Precondition| a username is shown |
|Postcondition| none |
|Basic Flow|  1.  in the right siding bar, it has a profile   <br/>    2. press the profile, you can saw the information about you  <br/>   3. you can have change the information that you want  <br/> 4. when you finish, press the confirm <br/> 5.  it will save and go back to the main page|
