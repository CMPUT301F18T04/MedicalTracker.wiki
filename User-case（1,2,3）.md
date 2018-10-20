# Task Bases
#### the Id means User ID, the tester can choose anyone if it is not follow the rules, we will give your the mention because User ID must be unique can not repeat.
* As a patient I want to record my problems, each denoted with a title, date started, and a brief description.

|        |      |
|:-------|:------------|
| ID  | 01.01.01  | 
| Purpose  | record patients problems |
| Actor(s)| patient |
| Description  | the patients can change their title of problems, date information, the description of problems |
|Use Story| US 01.01.01 |
|Trigger|"+" button |
|Precondition| fill those black about title, data and description  |
|Postcondition| press add button |
|Basic Flow|  1.login the accounts or sign up to register the account <br/>    2.it goes the main manual and press "+" image   <br/> 3. it can input the title/ date/ brief description <br/>   4. successful press add button|

* As a patient, I want the maximum length of the task title to be at least 30 characters.

|        |      |
|:-------|:------------|
| ID  | 01.01.01  | 
| Purpose  | maximum characters in title |
| Actor(s)| patient |
| Description  | the task title can only have at least 30 characters |
|Use Story| US 01.01.02 |
|Trigger|"+" button (main page) |
|Precondition| fill those blank about title |
|Postcondition| press add button |
|Basic Flow|  1. press the "+" go into add information page  <br/>    2. input the message if it is outweigh 30 characters, it will show a over 30 characters in title blank  <br/> 3. when your write, it will successful and when you fill all information, and your press add  <br/>   4.if your press add button all the information will stored |

* As a patient, I want the maximum length of the task description to be at least 300 characters.

|        |      |
|:-------|:------------|
| ID  | 01.01.01  | 
| Purpose  | maximum characters in description |
| Actor(s)| patient |
| Description  | the limit of words in description can only have at least 30 characters |
|Use Story| US 01.01.03 |
|Trigger|"+" button (main page) |
|Precondition| fill those blank about description |
|Postcondition| press add button |
|Basic Flow|  1.  press the "+" go into add information page and press the multiple text view of description  <br/>    2.input the message if it is outweigh 300 characters, it will show a over 300 characters  <br/> 3.when your write, it will successful and when you fill all information, and your press add <br/>   4.if your press add button all the information will stored |

* As a patient, I want to view a list of my problems, with their titles, dates, and number of records.

|        |      |
|:-------|:------------|
| ID  | 01.01.01  | 
| Purpose  | list problem and show the history |
| Actor(s)| patient |
| Description  | show the problem history that includes their titles, dates, number of records |
|Use Story| US 01.02.01 |
|Trigger|add button |
|Precondition| check the information to press the line of each problem |
|Postcondition| none |
|Basic Flow|  1.  when your finished the add information step your can go back to history list  <br/>    2. in this list, it can show the title date in the thumbnail rows <br/> 3. in this main page, in the top right corner it has a button that is to check the number of records|

* As a patient, I want to edit the details for any one of my problems.

|        |      |
|:-------|:------------|
| ID  | 01.01.01  | 
| Purpose  | edit the problem to change data |
| Actor(s)| patient |
| Description  | edit details for list of the history problem |
|Use Story| US 01.03.01 |
|Trigger|edit button |
|Precondition| edit the information to press the line of each problem, it will show the edit button |
|Postcondition| none |
|Basic Flow|  1. press the rows of the problems history that you want to change   <br/>    2. it can show the edit button in the thumbnail rows <br/> 3. press the edit button and change the title or description that you want|

* As a patient, I want to delete a problem of mine.

|        |      |
|:-------|:------------|
| ID  | 01.01.01  | 
| Purpose  | delete the problem |
| Actor(s)| patient |
| Description  | delete a problem in history |
|Use Story| US 01.04.01 |
|Trigger|edit button |
|Precondition| edit the information to press the line of each problem, it will show the edit button |
|Postcondition| delete button |
|Basic Flow|  1. press the rows of the problems history that you want to change   <br/>    2. it can show the edit button in the thumbnail rows <br/> 3. press the edit button go to the edit page <br/>  4. there is delete button and press it. Then it will delete and go back to the main page.|

* As a patient I want to add records (photos, locations, comments) to problems.

|        |      |
|:-------|:------------|
| ID  | 01.01.01  | 
| Purpose  | add records in problems |
| Actor(s)| patient |
| Description  | add photo, location and comments in problems |
|Use Story| US 01.05.01 |
|Trigger|add record button |
|Precondition| edit the information to press the line of each problem, it will show the edit button |
|Postcondition| confirm button |
|Basic Flow|  1. in the edit page it has a record button   <br/>    2. press add and you can add the photo, location and comments in next page <br/>   3. press the confirm button to go back to the main page|

#### Record Details

* As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.

|        |      |
|:-------|:------------|
| ID  | 04.01.01  | 
| Purpose  | view all the records |
| Actor(s)| patient, care provider |
| Description  | review the records include the title, description and photo etc... |
|Use Story| US 02.01.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| confirm button |
|Basic Flow|  1. in the edit page it has a record button   <br/>    2. press record button it will go to the recod page in both patients or care provider <br/>   3. press the confirm button to go back to the main page|

* As a patient, I want to add records to problems.

|        |      |
|:-------|:------------|
| ID  | 04.01.01  | 
| Purpose  | add records |
| Actor(s)| patient |
| Description  | add the record in one problem |
|Use Story| US 02.02.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| confirm button |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can change the location ... if finished, press the confirm button to go back to the main page|

* As a patient, records can have a geo-location.

|        |      |
|:-------|:------------|
| ID  | 06.01.01  | 
| Purpose  | add records |
| Actor(s)| patient |
| Description  | getting a geo-location in adding the record |
|Use Story| US 02.03.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| confirm button |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can press location. <br/> 4. it will show a map, if the location is current, you can enter. <br/> 5.it will return to the record page and it will already added <br/> 6.when you finished, press the confirm button to go back to the main page|

* As a patient, records can have a body location.

|        |      |
|:-------|:------------|
| ID  | 08.01.01  | 
| Purpose  | add records about body location |
| Actor(s)| patient |
| Description  | add the record in their body location |
|Use Story| US 02.04.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| confirm button |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can add the body location to press body dolls <br/> 4. if finished, press the confirm button to go back to the main page|

* As a patient, records can have a title and comment.

|        |      |
|:-------|:------------|
| ID  | 09.01.01  | 
| Purpose  | add records about body location |
| Actor(s)| patient |
| Description  | add the record that include the title and comment |
|Use Story| US 02.05.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| confirm button |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can add the title and comment about your problem <br/> 4. if finished, press the confirm button to go back to the main page|

* As a patient, records can have a photo.

|        |      |
|:-------|:------------|
| ID  | 09.01.01  | 
| Purpose  | add records about body location |
| Actor(s)| patient |
| Description  | add the record that include the title and comment |
|Use Story| US 02.06.01 |
|Trigger|add record button |
|Precondition| record button in the top right of main page |
|Postcondition| confirm button |
|Basic Flow|  1. in the history thumbnail rows   <br/>    2. press record button it will go to the record page  <br/>   3. you can see a camera button and press it <br/> 4. it will go to take picture, you can press yes than go back to the record <br/> 5. it will go back to the record page and if your confirm, it will go to history and show it in the main page.|

* As care provider, I want to add new comment records to a problem for my patients.
