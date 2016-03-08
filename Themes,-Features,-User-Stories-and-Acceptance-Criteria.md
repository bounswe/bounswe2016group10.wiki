It is a crowdsourcing application for web and android(mobile) clients.

* Profile creating option for users. 
* Users can post by adding a topic tag(semantic tag). They can show relationships between topics, add sources and conversations.
* Topics are shown on a map so that users can see the content location.
* Users can ask questions, answer questions.
* Follow button for users and topics.(subject tracking)
* Users can rate other posts and contributions, add comments. They can add tags to the content.
* Recommendation about related topics specific to users.
* Localization for alternative languages.
* Visualization alternatives for different concepts / groupings

## THEME / *Feature* / User Stories / `Acceptance Criteria`
* **PROFILES**
    * **(US-1)** As a user I want to have a profile so that people can know about who I am
        * *Editing Profile*
            * **(US-1.1)** As a registered user I want to edit my profile so that I can update my personal information.
                * Editing Profile Image
                 * `If I am a registered user I can edit my profile.`
                 * `I can upload such format of images regardless of their sizes (.jpeg, .jpg, .png, .gif)`
                 * Editing Contacts and Personal Information
                     * `I can select my location from a geographical map for my location information`
        * *Deleting Profile*
            * **(US-1.2)** As a registered user I want to delete my profile aiming that not to use application/client anymore
            * **(US-1.3)** As a registered user I want to freeze my profile for some time so that i can come back later.
        * *Sharing My Profile*
            * **(US-1.4)** As a registered user I want to share my profile in social media so that people know about who I am as a ProjectNameUser
        * *Creating Profile*
            * **(US-1.5)** As a user I want to create a profile so that I have a summary about me for other users
                * `If I am an unregistered user olden than 12 years old, I can create a profile`
                * `Every user has to have a unique username.`
                * `Usernames shouldn't include any spaces.`
            * **(US-1.6)** As an introvert user I want to keep my profile completely open only to the my followers so that others cant't see my profile.  
    * **(US-2)** As a user I want to see other users' profiles so that I can know different kind of people
        * *Seeing Others' Profile Page*
            * **(US-2.1)**As a user I want to see any contributions of a user so that I can learn what are his/her interests.
            * **(US-2.2)**As a user I want to see followers and followings of him/her so that i can have an idea about friends.
            * **(US-2.3)**As a user I want to see mostly contributed topics of him/her so that i can learn interests.            
        * *Following Request*
            * **(US-2.4)**As a registered user I want to send a following request to a user so I can see his full profile and contributions in case of they are not public.
                * `If I am a registered user aiming to follow someone, I can send a following request to any user`
        * *Sending Message*
            * **(US-2.5)**As a registered user I want to send a message to any user so that I can concact with them
                * `Registered/Unregistered user messages with permissions here`
    * **(US-3)**As a registered user I want to share my profile in social medias so that they know about what I am doing
        * *Sharing Profile*
            * `User should do it easily by a share button.`
* **ADD CONTRIBUTION(CONTENT)**
    * **(US-4)**As a registered user I want to post a contribution so that people know about it
        * *Asking Questions*
            * **(US-4.1)**As a registered user I want to ask questions so that I can get answers from other users and get what I need
                * *Editing Question*
                    * **(US-4.1.1)**As a registered user I want to edit my question so that I can correct the content if I made a mistake while asking
                        * `I can not edit a question after it has been answered by a user `
        * *Answering Questions*
            * **(US-4.2)**As a registered user I want to answer a question so that I can help all users who are interested in the answer of it.
                * *Editing Answer*
                    * **(US-4.2.1)**As a registered user I want edit my answer anytime so that I can edit/remove/update my content in the answer in case of they have wrong, not up-to-date contents.
                        * `I can edit my anwers many times, involving to change the whole content of it`
       * *Sharing Content*
            * **(US-4.3)**As a user I want to share my contents on other platforms so that more people can follow my contents.
        
* **SEARCH**
    * **(US-5)**As a user I want to search a content so that I can find what I look for
        * *Searching by Type of Content*
           * **(US-5.1)** As a user I want to search for contents having type of "news" so that I will only deal with the news related to that topic.
        * *Search by Usernames/Names*
            * **(US-5.2)**As a user I want to search users with their usernames so that I can find users which I know their usernames/names.
        * *Search by Locations*
            * **(US-5.3)**As a user I want to search users with their location so that I can find any users in a specific location mostly around me, my school/office/home.
                * `If I am a registered user who has his location updated in his profile, I can search all contributions around me and see their summary on a geographical map`
       * *Search by Interests*
            * **(US-5.4)** As a registered user I want to search users with their interests so that I can find users similar interests with mine.

* **CONTENT LOCATION MAPPING**
    * **(US-6)** As a registered user I want to see most recommended topics for me which are somehow related to a geographical location on the map so that I can see the content distribution on the map to decide where to make some action.

* **RATING CONTENT**
    * **(US-7)** As a registered user I want to rate the contributions so that I can show my opinion about that contribution.
       * *Good and Bad Ratings*
         * **(US-7.1)** As a registered user I want to rate contents both in good and bad ways so that I can evaluate it thoroughly.
    * **(US-8)** As a user I want to see number of views of posts so that I can see how popular is the post.

* **RECOMMENDATION OF USER/CONTENT/TAG**
    * **(US-9)** As a registered user I want to see recommendations about the contents so that I can find interesting contents for myself.
    * **(US-10)** As a registered user I want to see recommended users based on my follows so that I can find similar users.

* **LOCALIZATION OF APPLICATION/CLIENT**
    * **(US-11)** As a user I need to see the application/client in my native language so that I can understand it.

* **FOLLOWING**
    * **(US-12)** As a registered user I want to follow users and contents.
        * *Following Contents*
            * **(US-12.1)** As a registered user I want to follow contents so that I can see the status of them whenever I need
        * *Following Users*
            * **(US-12.2)** As a registered user I want to follow users so that I can access their contributions easily

* **SUBSCRIPTION FOR SYSTEM**
    * **(US-13)** As a user I want to subscribe to the system so that I can be notified about new features, updates of the system
        * *Cancelling Subscription*
            * **(US-13.1)** As a user I want to cancel my subscription whenever I want so that I do not get notifications from the system anymore.
                * `In order to subscribe to the system, being a registered user is enough for me`

* **SIGN UP**
    * **(US-14)** As a guest user I want to sign up to the system so that I can follow easily what's happening at the site.
        * ` User wants to sign up must be older than 12`
        * ` User has to give name, nickname, birth date and at least one contact info`
        * ` User must create a password which does not include nickname and part of birth date and, contains at least one uppercase letter and number` 
        * ` User has to read and accept the terms and conditions`
        * *Account Activation*
            * **(US-14.1)** As a new user I want to activate my account by getting an e-mail address I provided while signing up so that I know that my account is safe as long as I am the owner of that e-mail address.

* **LOGIN**
    * **(US-15)** As a registered user I want to login to the system via different devices so that I can learn the news at the site immediately.
        * `While logging in, I can see the final status of the login process with a response such as successful/wrong username-password/username-e-mail not found`
        * **(US-15.1)** As a registered user I want to see the link for forgotten password in the login page so that I can reach my profile even if I cannot remember my password.

* **ADMINISTRATING**
    * **(US-16)** As an administrator I want to see my jobs in different pages so that I can determine which part I will finish firstly.
        * *Content Controlling*
           * **(US-16.1)** As an administrator I want to delete any contribution which does not satisfy the rules of contributions described in terms and conditions
        * *Statistics*
           * **(US-16.2)** As a PersonaSalesman I want to track how many click the website recieves on the Internet easily so that I can keep my slides updated all the time.

* **CONTRIBUTION STATISTICS**
    * **(US-17)** As a registered user I want to know that how many people see my contribution so that I can figure out how many people are interested in my contributions.