# Test Case ID : ...... // ID coming from the code
 
**Reference to Requirement :** // which requirement you use for this test case

**Module Name :** //Place to relavent to test case

**Case Priority :** //High/Medium/Low

**Case Title :** //what it should be tested

**Test Case Design By:** // participant design 

**Test Case Design Date:** // when you add design to github

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)
*//

*//

// if there is no precondition , delete that part 
### Dependency(s)
*//

*//

// if there is no precondition , delete that part 

### Steps

--- part, dont touch it

Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | explanation of test case | --- | if the system should give response to user write it in here | --- | --- | if necessary 
2 | explanation of test case | --- | if the system should give response to user write it in here | --- | --- | if necessary 

### Postcondition(s)
*//

*//

// if there is no precondition , delete that part 

# Test Case ID : TC_Reg
 
**Reference to Requirement : 1.1.1**

**Module Name :** //Place to relavent to test case

**Case Priority :** High

**Case Title :** Registration 

**Test Case Design By:** // participant design 

**Test Case Design Date:** // when you add design to github

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)
* User must have an unique and valid username.

* User must enter a password.

* User must activate their account via e-mail confirmation.



### Steps


Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User enters the site. | --- | --- | Home page is displayed. | --- | ---
2 | User clicks signup. | --- | Registration form is displayed. | --- | --- | ---
3 | User enters his username. | "aliTen" | --- | --- | --- | ---
4 | User enters his password. | "129as-c" | --- | --- | --- | ---
5 | User enters his e-mail. | --- | "mustafa@boun.edu.tr"  | --- | --- | ---
6 | User clicks ok. | --- | --- | Confirmation e-mail is sent to the user.| --- | ---
### Postcondition(s)
* User must activate his account via confirmation link.

# Test Case ID : TC_Log
 
**Reference to Requirement :** 1.1.2

**Module Name :** //Place to relavent to test case

**Case Priority :** High

**Case Title :** Login

**Test Case Design By:** İsmet Koralay

**Test Case Design Date:** 26.04.2016

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)
*The users shall enter their username and password to login to the system.


### Steps



Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User enters the web site | --- | Home page of the web site is displayed | --- | --- | if necessary 
2 | User click the sign in button | --- | The signin page is displayed | --- | --- | if necessary 
1 | User enters is username(or e-mail) and password | --- | if both username and password is correct his homepage is displayed if not "wrong username or password" is displayed and return to sign in page | --- | --- | if necessary 

### Postcondition(s)
*The users entering 10 wrong password consecutively has to re-activate their accounts via a confirmation e-mail.
