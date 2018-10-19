* This page is for describing (using detailed textual use cases) the tasks for using the application.
* This page presents use case for Searching, Patients assigned and Care provider.
<br/>
<br/>

**Searching**
<br/>
* As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that contains all the keywords.

|        |      |
|:-------|:------------|
| ID  | 04.01.01  | 
| Purpose  | Search records based on keywords  |
| Actor(s)| patient, care provider |
| Description  |  Both Patient and care providers <br/> can use keywords to search <br/> through all records |
|Use Story| US 04.01.01 |
|Trigger|Search button |
|Precondition| The user enters keywords  |
|Postcondition| None |
|Basic Flow|  1. The user can enter keywords in search bar <br/>    2. The User presses the search button  <br/> 3. Screen returns a list of all records/problems containing the keywords|

<br/>
* As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular Geo-location.

|        |      |
|:-------|:------------|
| ID  | 04.02.01 |
| Purpose   | Search records based on geo-location |
| Actor(s)| patient, care provider |
| Description  |  Both Patient and care providers <br/> can geo-location to search <br/> through all records |
|Use Story| US 04.02.01 |
|Trigger| Search button    |
|Precondition|The user selects geo-location   |
|Postcondition| None |
|Basic Flow|  1. The user chooses Geo-location for searching <br/>    2. The User presses the search button  <br/> 3. Screen returns a list of all records/problems near that geo-location|

<br/>
* As a patient or care provider, I want to specify a set of keywords, and search for all problems or records that are near a particular body-location.

|        |      |
|:-------|:------------|
| ID  | 04.02.01 |
| Purpose  | Search records based on body-location |
| Actor(s)| patient, care provider |
| Description  |  Both Patient and care providers <br/> can Geo-location to search <br/> through all records |
|Use Story| US 04.02.01 |
|Trigger| Search button    |
|Precondition| The user selects body-location |
|Postcondition| None |
|Basic Flow|  1. The user chooses body-location for searching <br/>    2. The User presses the search button  <br/> 3. Screen returns a list of all records/problems near that body-location|
<br/>
<br/>

**Patient Assigned**
<br/>
* As a care provider, I want to view a list of patients I am assigned to.

|        |      |
|:-------|:------------|
| ID  | 06.01.01  |
| Purpose   |View patients   |
| Actor(s)| Care provider  |
| Description  | The user can view the list of patients assigned <br/> to him/her.  |
|Use Story| 06.01.01    |
|Trigger|  None   |
|Precondition| The user is a care provider  |
|Postcondition| None |
|Basic Flow| The list view of patients will displayed on the main page <br/> for care providers |
<br/>
<br/>

**Care Provider**
<br/>
* As a care provider, I want to add patients that I am assigned to.

|        |      |
|:-------|:------------|
| ID  | 07.01.01   |
| Purpose   | Add patients  |
| Actor(s)| Care provider  |
| Description  | The user can add patients assigned to him/her. |
|Use Story| 07.01.01    |
|Trigger| Add button    |
|Precondition| The user is a care provider  |
|Postcondition| The App updates the data of patients |
|Basic Flow|1. The user can click the "+" button on the top right corner to add patients <br/> 2. The click takes the use to another activity <br/> 3. The use can then select from a list of available patients |

<br/>
* As a care provider, I want to want to browse my patients problems.

|        |      |
|:-------|:------------|
| ID  | 07.01.01  |
| Purpose   | Browse problems  |
| Actor(s)| Care provider  |
| Description  | The user can browse all of patients' problems. |
|Use Story| 07.01.01    |
|Trigger| Patients'name click  |
|Precondition| The use is a care provider  |
|Postcondition| None |
|Basic Flow| 1. The user clicks on a patient's name <br/> 2. The click takes the user to another activity <br/> 3. The new activity displays a list of the selected patient's records/problems |

<br/>
* As a care provider, I want to add comment records to my patients' problems

|        |      |
|:-------|:------------|
| ID  | 07.01.01  |
| Purpose   | Add comments  |
| Actor(s)| Care provider  |
| Description  | The user can add comments to records of his/her patient. |
|Use Story| 07.01.01  |
|Trigger| 1. Patients'name click  <br/> 2. Record/Problem click   |
|Precondition| The use is a care provider   |
|Postcondition| The App stores the updated comments from user |
|Basic Flow| 1. The user clicks on a patient's name <br/> 2. The click takes the user to another activity <br/> 3. The new activity displays a list of the selected patient's records/problems <br/> 4. The user then clicks on a record/problem <br/> 5. The click takes the user to the detailed record page <br/> 6. The user clicks add comment button to add comments |
<br/>
<br/>



