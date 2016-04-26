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

**Test Case Design By:** Furkan Kavukçu

**Test Case Design Date:** 26.04.2016

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)
* User  enters an unique and valid username.

* User  enters a password atleast 6 character.


### Steps


Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User enters signup page. | --- | Registration form is displayed. | --- | --- | ---
2 | User enters his username. | "aliTen" | --- | --- | --- | ---
3 | User enters his password. | "129as-c" | --- | --- | --- | ---
4 | User enters his e-mail. | "mustafa@boun.edu.tr" |  --- | --- | --- | ---
5 | User confirm his informations. | --- | Confirmation e-mail is sent to the user. | --- | --- | ---
6 | User uses confirmation link. | --- | New account is activated. | --- | --- | ---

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
* Users  enter their username and password to login to the system.

### Steps



Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User enters the web site. | --- | Home page of the web site is displayed | --- | --- | 
2 | User enters  sign in page. | --- | The signin page is displayed | --- | --- | 
3 | User enters his username. | "subCom" | --- | --- | --- | 
4 | User enters his password. | "32sk12" | --- | --- | --- | 
5 | User confirms his username and password. | --- | User is logged in as subCom | --- | --- | 

### Postcondition(s)
*The users entering 10 wrong password consecutively has to re-activate their accounts via a confirmation e-mail.

# Test Case ID : TC_AddCont
 
**Reference to Requirement : 1.1.4.1**

**Module Name :** //Place to relavent to test case

**Case Priority :** High

**Case Title :** Adding contribution 

**Test Case Design By:** Furkan Kavukçu

**Test Case Design Date:** 26.04.2016

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)
* User is logged in.
* Title (havalar ısındı) in this case is  used in a post mostly with recommended tags(weather,summer,hot) . 

### Steps


Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User enters create post page. | --- | Create Post page is displayed. | --- | --- | ---
2 | User enters title. | "Havalar ısındı" | --- | --- | --- | ---
3 | User enters a content. | "Havalar ısındı deyip şortla çıkıyoruz akşama yağmur yağıyor bu ne biçim iş." | --- | --- | --- | ---
4 | User adds related tags. | "#thugweather #summer " | System recommends tags "weather" "summer" "hot" according to title. | --- | --- | ---
5 | User submits his post. | --- | New post added to the system with related tags. Relation between tags become stronger and popularity of tags is rearranged.  | --- | --- | ---

### Postcondition(s)

* Post is able to seen under thugweather and summer titles as well.

# Test Case ID : TC_Sea
 
**Reference to Requirement :** 1.2.4

**Module Name :** //Place to relavent to test case

**Case Priority :** High

**Case Title :** A user searchs for a topic or keyword

**Test Case Design By:** // İsmet Koralay

**Test Case Design Date:** // 26.04.2016

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)
*User is registered and logged in.

### Steps

Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User finds and click the search bar | --- | Some of the most popular searches are displayed under the search bar | --- | --- | 
2 | User types a keyword | "Champions" | The most relevant searches are displayed below the search bar | --- | --- | 
3 | User chooses one of the relevants and click on it | "Champions League" | The Choice of user is displayed in the search bar | --- | --- |  
4 | User clicks search or press enter | --- | The page about the choise is displayed | --- | --- | 

# Test Case ID : TC_Vote
 
**Reference to Requirement : 1.1.4.3**

**Module Name :** //Place to relavent to test case

**Case Priority :** Low

**Case Title :** Voting a contribution

**Test Case Design By:** Furkan Kavukçu

**Test Case Design Date:** 26.04.2016

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)

* User is  logged in.
* Post exist in the system.
* User isn't vote the post before.

### Steps


Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User enters a content page. | --- | Content is displayed. | --- | --- | ---
2 | User gives his vote between 1 to 5. | --- | The vote added to the system and average vote of the current post is updated. | --- | --- | ---

### Postcondition(s)
* Vote of the user will be changed in the system if the user want to change his vote.

# Test Case ID : TC_Rec
 
**Reference to Requirement : 1.1.5.4**

**Module Name :** //Place to relavent to test case

**Case Priority :** Medium

**Case Title :** Show popular topics

**Test Case Design By:** Batuhan Demir

**Test Case Design Date:** 26.04.2016

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)

* Users must be logged in.

### Steps


Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User enters the main page. | --- | Main page is displayed and most popular topics in an hour is shown. | --- | --- | ---
### Postcondition(s)
* Popular topics should be seen by users.

# Test Case ID : TC_Rel
 
**Reference to Requirement : 1.1.5.3**

**Module Name :** //Place to relavent to test case

**Case Priority :** Low

**Case Title :** Relating existing tags

**Test Case Design By:** Batuhan Demir

**Test Case Design Date:** 26.04.2016

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)

* User is  logged in.
* Posts exist in the system.
* Posts have tags.

### Steps


Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User enters a discussion | Discussion has the tag "Yeni Anayasa" | Discussion is displayed. | --- | --- | ---
2 | User clicks the add relation area. | --- | An popup screen that asks user to enter related tags and recommends similar topics to him. | --- | --- | ---
3 | User either enters new tags or selects tags | Relate with the tag "1980 Anayasasi" | Topics are related with given tags and popup closes. | --- | --- | ---

### Postcondition(s)
* Tags are related and this effects recommendations.

# Test Case ID : TC_Report
 
**Reference to Requirement : 1.1.4.8**

**Module Name :** //Place to relavent to test case

**Case Priority :** Low

**Case Title :** Report a contribution

**Test Case Design By:** Batuhan Demir

**Test Case Design Date:** 26.04.2016

**Test Executed By:** //participant execute the test 

**Test Execution Date:** //when you add result of testcase to github

### Precondition(s)

* User is logged in.

### Steps


Step | Description | Test Data | Expected Result | Actual Result | Status | Notes
--- | --- | --- | --- | --- | --- | ---
1 | User enters a discussion |---| Discussion is displayed. | --- | --- | ---
2 | User sees an inappropriate content and clicks report the content area. | "U all looosers:DDD" | An popup form appears that asks user why this content is inappropriate with few possible reasons. | --- | --- | ---
3 | User selects reasons or types a reason himself and sends the form .| --- | Report form gets in the server and moderators see it. | --- | --- | ---

### Postcondition(s)
* A confirmation is shown to the user who reports.


