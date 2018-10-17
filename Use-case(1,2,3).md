The User Cases: 
*the first table is to describe the task.
*the second table tells how to use it
##### Task Bases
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


#### User Profile

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 03.01.01|unique userid and contact information|login email and phone number|login or sign up|apply button|

|||
|----:|-----|
|Basic Flow|use method|
1|we will use the email to login or sign up your account in order to become the unique file|
2|we also want your write your phone number(required)|
3|those two we will check if it is unique|

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 03.01.02| minimum userid|text view|login or signup|check the length is bigger than 8 character|

|||
|----:|-----|
|Basic Flow|use method|
1|when your login to check email if it is longer than 8 character, email must be longer|
2|when your not follow it, it will return error|
3|when your sign up, also we need to press the text view and check the email form.|
4|if all ok for it, go next.|

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 03.01.03|contact information|login or signup|login or signup|apply button|

|||
|----:|-----|
|Basic Flow|use method|
1|if you login, then you must already exist the email and phone|
2|in fact, all the information will fill in your sign up your new account|
3|when your sign up, you will appear the email is your account id and phone number is required|
4|when your finished, you press apply button|

|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases|US 03.02.01|edit contact information|login or signup|profile in main manual|apply button|

|||
|----:|-----|
|Basic Flow|use method|
1|when you login, it will go to the main manual|
2|you can find the profile and press it|
3|it will go back to register page and patients can change their message|
4|when you decided, you can press apply button|
US 03.03.01
As a patient or care provider, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.
|||||
|----:|----:|----:|-----|
|Use Case Name|User number|Purpose|Trigger|Precondition|Postcondition|	
|Task Bases for patients|US 03.03.01|retrieve information|profile|login or signup|main Manual profile|
|Task Bases for doctor|US 03.03.01|retrieve information|profile|login or signup|main manual profile|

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