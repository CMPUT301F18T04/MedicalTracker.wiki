The User Cases: 
*the first table is to describe the task.
*the second table tells how to use it
# Task Bases

* As a patient I want to record my problems, each denoted with a title, date started, and a brief description.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 01.01.01|record problems|add button|press those text view|press "*" image|

|||
|----:|-----|
|Basic Flow|use method|
1|login the accounts or sign up to register the account|
2|it goes the main manual and press "+" image|
3|it can input the title/ date/ brief description|
4|successful press add button|

* As a patient, I want the maximum length of the task title to be at least 30 characters.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 01.01.02|maximum characters in title|text view|press those text view|check if it is outweigh 30 characters|

|||
|----:|-----|
|Basic Flow|use method|
1|press the text view of title|
2|input the message if it is outweigh 30 characters, it will show a over 30 characters|
3|when your write, it will successful and when you fill all information, and your press add|
4|if your press add button all the information will stored|

* As a patient, I want the maximum length of the task description to be at least 300 characters.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 01.01.03|maximum characters in description|multiple text view|press those text view|check if it is outweigh 300 characters|

|||
|----:|-----|
|Basic Flow|use method|
1|press the multiple text view of title|
2|input the message if it is outweigh 300 characters, it will show a over 300 characters|
3|when your write, it will successful and when you fill all information, and your press add|
4|if your press add button all the information will stored|

* As a patient, I want to view a list of my problems, with their titles, dates, and number of records.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 01.02.01|view the list|text list|login or finished sign up|"+"|

|||
|----:|-----|
|Basic Flow|use method|
1|you finished your first step to login or sign up the information|
2|you can go to the main manual, it has a text list history for patients|
3|you press the one history. it will show the view a list of patients problems, with their titles, dates, and number of records in other page.|

* As a patient, I want to edit the details for any one of my problems.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 01.03.01|edit details|"+"|history in main manual|add button|

|||
|----:|-----|
|Basic Flow|use method|
1|press "+" to go next page|
2|in this page add the new detail in it|
3|when your finished, you press apply|

* As a patient, I want to delete a problem of mine.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 01.04.01|delete problem|"+"|history manual|press delete button|

|||
|----:|-----|
|Basic Flow|use method|
1|in main manual, press the history it will shows a delete button|
2|you can delete the problems|
3|you only need to press the delete.|

* As a patient I want to add records (photos, locations, comments) to problems.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 01.05.01|record photo/location/comments|confirm button|add button|confirm button|

|||
|----:|-----|
|Basic Flow|use method|
1|when you finished the title description(add information page), you press add|
2|you can go to the put the photo or location or comment page|
3|in this page, you press the photo it will take your photo and if you do not want you can press the go back in android studio|
4|if you want to add comment, press the comment text view and write something|
5|if you want add location, pressing the location text view. you will see a map. It includes GPS|
6|you can change the location address to the correct because GPS is not always useful for your|


================================================================================================================================


#### Record Details

* As a patient or care provider, I want to view all the records for a given problem, including its title, description, photo, etc.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Record Details for patients|US 02.01.01|view record problems|"+"|main manual press "+"|add button|
|Record Details for doctor|US 02.01.01|see patients problems|press view list about patients history|main manual|go back|

|||
|----:|-----|
|Basic Flow for patients|use method|
1|they should login or sign up the accounts|
2|press the history list and click one line that patients want to see|
3|it has a edit button. press it|
4|it will go to a new page that has all information about the problem|
5|if they want to go back, they can go back to main manual|

|||
|----:|-----|
|Basic Flow for doctor|use method|
1|they should login or sign up the accounts|
2|press the history list and click one line that your patients problem your want to see|
3|it will come to another page that included all the information of your patients|
4|you also can edit the comment for them|
5|when you finish press the go back, it will go back to the main page|

* As a patient, I want to add records to problems.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Record Details|US 02.02.01|add records|"+"|main page|add information page|

|||
|----:|-----|
|Basic Flow|use method|
1|when your login or sign up your account, you press the "+" in the main page|
2|it will show a add information page, you can add brief description, title, photo etc|
3|if your finished, then press the add button|
4|it will saved and go back to main page and you can see a history in your main page|

* As a patient, records can have a geo-location.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Record Details|US 02.03.01|record geo-location|small photo imagine|add information page|all the photo information|

|||
|----:|-----|
|Basic Flow|use method|
1|when your are in the main page, press "+" to go to the add information page|
2|press the small photo imagine and it will shows a page|
3|it has a big photo, location line, a small people and confirm  button|
4|press the location line, it will show a map|
5|you can add the GPS location immediately|
6|or you can choose input your location and add it in order to fix the GDS location error|

* As a patient, records can have a body location.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Record Details|US 02.04.01|record body location|small body button|photo small imagine|confirm button|

|||
|----:|-----|
|Basic Flow|use method|
1|when you in the add information page, press the photo imagine|
2|it will go a new page that include a small body people|
3|press it and it will go to a new page include a human body|
4|choose the body position in here|
5|it will automatic show the other color not white|
6|then you confirm, it will go back to the big photo page and your choose the position will also show in this page|

* As a patient, records can have a title and comment.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Record Details|US 02.05.01|add title and comment|"+"|main manual "+"|apply button|

|||
|----:|-----|
|Basic Flow|use method|
1|when you login|
2||
3||
4||
5||
6||

* As a patient, records can have a photo.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Record Details|US 02.06.01|||||

|||
|----:|-----|
|Basic Flow|use method|
1||
2||
3||
4||
5||
6||

* As care provider, I want to add new comment records to a problem for my patients.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Record Details|US 02.07.01|||||

|||
|----:|-----|
|Basic Flow|use method|
1||
2||
3||
4||
5||
6||

* As a patient, records have a timestamp.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Record Details|US 02.08.01|||||

|||
|----:|-----|
|Basic Flow|use method|
1||
2||
3||
4||
5||
6||

* As a patient, I want some method of helping me take consistent photos, so that when I show the doctor any progression such as the growth of a mole is evident.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Record Details|US 02.09.01|||||

|||
|----:|-----|
|Basic Flow|use method|
1||
2||
3||
4||
5||
6||



================================================================================================================================


#### User Profile
* As a patient, I want a profile with a unique userid and my contact information.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|User Profile|US 03.01.01|unique userid and contact information|login email and phone number|login or sign up|apply button|

|||
|----:|-----|
|Basic Flow|use method|
1|we will use the email to login or sign up your account in order to become the unique file|
2|we also want your write your phone number(required)|
3|those two we will check if it is unique|

* As a patient, I want the minimum userid to be at least 8 characters.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|User Profile|US 03.01.02| minimum userid|text view|login or signup|check the length is bigger than 8 character|

|||
|----:|-----|
|Basic Flow|use method|
1|when your login to check email if it is longer than 8 character, email must be longer|
2|when your not follow it, it will return error|
3|when your sign up, also we need to press the text view and check the email form.|
4|if all ok for it, go next.|

* As a patient, I want the contact information to include an email address and a phone number.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|User Profile|US 03.01.03|contact information|login or signup|login or signup|apply button|

|||
|----:|-----|
|Basic Flow|use method|
1|if you login, then you must already exist the email and phone|
2|in fact, all the information will fill in your sign up your new account|
3|when your sign up, you will appear the email is your account id and phone number is required|
4|when your finished, you press apply button|

* As a patient, I want to edit the contact information in my profile.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|User Profile|US 03.02.01|edit contact information|login or signup|profile in main manual|apply button|

|||
|----:|-----|
|Basic Flow|use method|
1|when you login, it will go to the main manual|
2|you can find the profile and press it|
3|it will go back to register page and patients can change their message|
4|when you decided, you can press apply button|

* As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|User Profile for patients|US 03.03.01|retrieve information|profile|login or signup|main Manual profile|
|User Profile for doctor|US 03.03.01|retrieve information|profile|login or signup|main manual profile|

|||
|----:|-----|
|Basic Flow|use method|
1|for patient: as i mentioned in before, i will not explain|
2|for doctor: when you login, it will go to the main manual|
3|for doctor: you can find the profile and press it|
4|doctor: it will go back to register page and doctors can change their message|
5|doctor: when you decided, you can press apply button|
6|for doctor: the main manual, it has history of patients|
7| in the history, the doctor can see the patients information and they do not have power to change it.|