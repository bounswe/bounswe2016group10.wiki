# FUNCTIONAL REQUIREMENTS
 * **USER REQUIREMENTS**
  * Signup
    * The system shall require new users to fill a signup form and submit it.
    * The users shall have a unique and valid username.
    * The users shall have a  password.
    * The users shall activate their profile via e-mail confirmation.
  * Login
    * The users shall enter their username and password to login to the system.
    * The users entering 10 wrong password consecutively has to re-activate their accounts via a confirmation e-mail.
  * Profile
    * The users shall be able to add personal information to their profiles.
  * Contribution
    * The users shall be able to contribute content to the system.
    * The users shall be able to search contents.
    * The users shall be able to vote.
    * Voting contributions shall be done both positively and negatively. 
  * Tagging
    * The users shall be able to tag their contributions.
    * The users shall be able to follow tags.
    * The users shall be able to relate tags.
    * The users shall be able to see the most popular tags in an hour. 
 * **SYSTEM REQUIREMENTS**
  * Database
    * The database system shall be able to use MySQL
    * The database system shall be able to store up to 150TB data
    * The database system shall have administators
    * User Interface
    * The system shall have a graphical user interface.
  * Localization
    * The system shall be able to respond to its users in their native language
    * The system shall be able to support the languages : English and Turkish
  * Standards Compliance
    * The system shall 
  * Search
    * The system shall allow users and guests to search contributions.
  * Contribution
    * All contributions shall be able to be searched by tags
    * All contributions shall be able to be answered.
    * All contributions shall be able to be sharable by all users and guests.
    * All contributions shall be able to be editable.
    * All contributions shall be able to votable.
    * The system shall keep statistics of contributions.
  * Recommendation 
    * The system shall recommend contributions to user.
    * The system shall recommend tags to user.
 * **TAG MAPPING REQUIREMENTS**
   * The system shall be able to relate all contents with respect to their tags
   * The system shall be able to 
 * **ADMINISTRATOR REQUIREMENTS**
   *The system shall allow administrators to delete contributions.
   *The system shall allow administrators to ban user accounts.

# NONFUNCTIONAL REQUIREMENTS

 * SECURITY
   * The system shall have a ddos protection.
 * PERFORMANCE
   * The system shall respond to requests within 1 second.
   * The system shall have a storage capacity up to 150 TB.
   * The system shall send an activation mail for registered users in 1 minute
 * RELIABILITY
   * The system shall recover its last state that it was at the moment of crash.
   * The system shall handle excessive storage usage. 
 * AVAILABILITY
   * The users shall be able to enter the system by using different platforms.
 * MAINTAINABILITY
   * The system shall have low complexity of base code (always less than N^3)





# GLOSSARY:
 
* **System**: Software that can be used through the web or mobile applications 
* **User (Registered User)** : A user who uses the system by login to the system with a registered account
* **Guest (Unregistered User)**: A user who uses the system without login in
* **Admin**: The person who is able to administrate the system
* **Tags**:  Headers of topics which are mostly content categories
* **Profile**: An interface or storage part in which the users’ information are stored and represented
* **Contribution**: Any content added to the system by the registered users
* **Vote**: Action of liking a content by a user