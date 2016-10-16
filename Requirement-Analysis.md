# 1. FUNCTIONAL REQUIREMENTS
 * **1.1. USER REQUIREMENTS**
   * 1.1.1 Signup
     * 1.1.1.1. The system shall require new users who wish to register to fill a signup form and submit it.
     * 1.1.1.2. Each user shall have a unique and valid username.
     * 1.1.1.3. Each user shall have a  password.
  * 1.1.2. Login
    * 1.1.2.1. The users shall enter their username and password to login to the system.
  * 1.1.3. Profile
    * 1.1.3.1 The users shall be able to add personal information to their profiles.
    * 1.1.3.2 The users should be able to invite friends via e-mail,facebook,twitter.
  * 1.1.4. Contribution
    * 1.1.4.1. The users shall be able to contribute content to the system.
    * 1.1.4.2. The users shall be able to search contents.
    * 1.1.4.3. The users shall be able to vote contents.
    * 1.1.4.4. Voting contributions shall be able to done positively or negatively. 
    * 1.1.4.5. The users shall be able to comment to contents.
    * 1.1.4.6. The users shall be able to add comments to existing topics.
    * 1.1.4.7. The users shall be able to report a story as spam, advertisement etc. to help remove it.
  * 1.1.5. Tagging
    * 1.1.5.1. The users shall be able to tag their contributions.
    * 1.1.5.2. The users shall be able to follow tags.
    * 1.1.5.3. The users shall be able to relate tags.
    * 1.1.5.4. The users shall be able to see the most popular tags in an hour. 
 * **1.2. SYSTEM REQUIREMENTS**
  * 1.2.1. User Interface
    * 1.2.1.1. The system shall have a graphical diagram that contains topic names and their relations.
    * 1.2.1.2. Each topic in the diagram shall be able to change size according to their popularity.
    * 1.2.1.3. Diagram shall show relation by a link between connected topics.
    * 1.2.1.4. Relation links shall change thickness basd on the power of relation between topics.   

  * 1.2.4. Search
    * 1.2.4.1. The system shall allow users and guests to search contributions.
    * 1.2.4.2. The system shall provide users advanced filtering. 
    * 1.2.4.3. The system shall do the search by semanticly over titles, comments, tags, links, and profile names.
  * 1.2.5. Content
    * 1.2.5.1. Contents shall be able to be searched by tags
    * 1.2.5.2. Contents shall be able to be answered.
    * 1.2.5.3. Contents shall be able to be sharable by all users and guests.
    * 1.2.5.5. Contents shall be able to votable.
    * 1.2.5.6. Contents shall be able to contain exterior links.
    * 1.2.5.7. Contents shall be uneditable after it is posted.
    * 1.2.5.8. The system shall keep statistics of contents.
    * 1.2.5.9. The system shall evaluate contributions with respect to like/dislike and correctness.
  * 1.2.6. Recommendation 
    * 1.2.6.1. The system shall recommend contributions to user.
    * 1.2.6.2. The system shall recommend tags to user.
    * 1.2.6.3. The system shall recommend new topics/tags determined from contents provided, when user wants to add new content.
 * **1.3. TAG MAPPING REQUIREMENTS**
   * 1.3.1. The system shall be able to relate all contributions with respect to their tags
   * 1.3.2. The system shall be able to display populartiy of tags.
   * 1.3.3. The system shall be able to display relation between tags.
 * **1.4. ADMINISTRATOR REQUIREMENTS**
   * 1.4.1. The system should allow administrators to delete contents.
   * 1.4.2. The system should allow administrators to ban user accounts.

# 2. NONFUNCTIONAL REQUIREMENTS

 * 2.1. SECURITY
   * 2.1.1. The system shall have a SSL secured connection.
   * 2.1.2. The system shall encrypt passwords.
   * 2.1.3. The system shall be able to support HTTP protocols.
 * 2.2. PERFORMANCE
   * 2.2.1. The system shall respond to requests within 1 second.
   * 2.2.2. The system shall have a storage capacity up to 150 TB.
   * 2.2.4. The system shall work 7 days 24 hours except the maintenance periods
 * 2.3. RELIABILITY
   * 2.3.1. The system shall recover its last state that it was at the moment of crash.
   * 2.3.2. The system shall handle excessive storage usage. 
 * 2.4. AVAILABILITY
   * 2.4.1.The users shall be able to enter the system from a smart phone, tablet or pc.
   * 2.4.2 The website should support most recent versions of Google Chrome, Mozilla Firefox, Opera, Internet Explorer, Safari browsers.
 * 2.5. MAINTAINABILITY
   * 2.5.1. The system shall have low complexity of base code (always less than N^3)
 * 2.6. DATABASE
    * 2.6.1. The database system shall be able to use MySQL.
    * 2.6.2. The database system shall be able to store up to 150 TB data.
    * 2.6.3. The database system shall have administators.
    * 2.6.4. Relations in the database should be updated as soon as database tables changed.
    * 2.6.5. Database tables should be consistent and simple.





# GLOSSARY:
 
* **System**: Software that can be used through the web or mobile applications 
* **User (Registered User)** : A user who uses the system by login to the system with a registered account
* **Guest (Unregistered User)**: A user who uses the system without login in
* **Admin**: The person who is able to administrate the system
* **Content**: This is something expressible that may include text, links, images, sounds and videos.
* **Topic**: Any meaningfull subject gathering entries referring to this subject together i.e. fenerbahçe, sports.
* **Entry**: A post object created by the user and added to the system under a certain topic which can be related with other topics by topic references. 
* **Topic Reference**:  Headers of topics referring/linking to a topic.
* **Profile**: An interface or storage part in which the users’ information are stored and represented
* **Relation**: An instance of entries of two different topics in which entries refer the other topic using topic references. Relations include comments under entries because of that comments are sub items of an entry. i.e. entries hanving both fenerbahçe and beşiktaş topic references creates a relation.
* **Relation Name**: Relation name, in other words predicate, is the name of any relation between two relations if any name is set for. i.e. fenerbahçe and beşiktaş topics can have a relation name sey "soccer team" or "super league".
* **Contribution**: Any content provided by the user to the system: comment, entry, topic reference, web link, vote
* **Vote**: Action of liking a content by a user
* **Comment**: Any context written by a user below an entry which can include text and web links.
* **Valid Username**: Unique username that has at least 8 characters .It must be consist of a-z, A-Z, 0-9 or symbols
* **Advance Filtering**: Search options according to date,location,and occupation of the person who created the case.
* **Website**: Web client part of the system