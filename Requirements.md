# Table of Contents
* [Glossary](https://github.com/bounswe/bounswe2022group8/wiki/Requirements#glossary)
* [1. Functional Requirements](https://github.com/bounswe/bounswe2022group8/wiki/Requirements#1-functional-requirements)
     * [1.1 User Requirements](https://github.com/bounswe/bounswe2022group8/wiki/Requirements#11-user-requirements)
       * 1.1.1. Registration/Login 
       * 1.1.2. Guest Users 
       * 1.1.3. Profile Management
       * 1.1.4. User Interaction
       * 1.1.5. Copyright Infringement
       * 1.1.6. Exhibitions
       * 1.1.7. Annotations
     * [1.2 System Requirements](https://github.com/bounswe/bounswe2022group8/wiki/Requirements#12-system-requirements)
       * 1.2.1. Notification
       * 1.2.2. Search
       * 1.2.3. Recommendation System
       * 1.2.4. Bidding System
       * 1.2.5. Verification
       * 1.2.6. Location
       * 1.2.7. Annotation
       * 1.2.8. Level System
* [2. Non-Functional Requirements](https://github.com/bounswe/bounswe2022group8/wiki/Requirements#2-non-functional-requirements)
   * 2.1. Portability
   * 2.2. Performance
   * 2.3. Accessibility
   * 2.4. Availability
   * 2.5. Privacy
   * 2.6. Security
   * 2.7. Annotations
   * 2.8. Capacity
# Glossary 
* **User**: A person who opens and uses the application or website. A user can be registered or unregistered. 
* **Unregistered User/Guest User**: A user who opens and uses the application or website without signing in. It can also be referred to as a _level 0_ user. 
* **Registered User**: A registered user is the user of the application or website who has previously registered. It can also be referred to as a _level 1_ user. Registered User extends the Guest User, meaning that a registered user can perform all the functionalities provided for a guest user.
* **Active User**: An active user is a registered user who can additionally sell an art item, receive an offer for an art item, create a custom tag, submit a ticket to a moderator regarding a copyright issue and demand copyright for an art item. It can also be referred to as a _level 2_ user. Active User extends the Registered User, meaning that an active user can perform all the functionalities provided for a registered user.
* **Moderator**: A user that has access to most of the functionalities of the platform, who also controls other users' actions. Moderator extends the Active User, meaning that technically a moderator can perform all the functionalities provided for an active user. Moderator and admin can be used interchangeably for the project although we sticked to the term, moderator.
* **Copyright**: A type of intellectual property that protects the work of the creator, and gives its owner the permission to copy and distribute the work.
* **Copyright ticket:** A copyright infringement ticket, which can be created and received by users of the platform. 
* **Art Item**: A visual piece of art belonging to a specific user, possibly having copyright.
* **Semantic search**: Data searching technique in a which a search query aims to not only find keywords, but to determine the intent and contextual meaning of the the words a person is using for search.
* **Semantic tag**: A string which can be used to identify an art item, exhibition or search for semantically related art items.
* **Tag**: A string which can be used to identify an art item.
* **Type**: A string that defines the category of the art item.
* **Title**: A distinguishing and descriptive name of an art item.
* **Description**: An entry, statement that gives details about the art item, written by the owner of the work.
* **Exhibition**: A special event containing a collection of art items belonging to either a single or multiple users. An exhibition can be hold either online or offline. An offline exhibition takes place in a physical location specified by the organizer of the exhibition, whereas an online exhibition takes place on the online platform.
* **Discussion**: Collection of comments and replies under an art item.
* **Interaction**: A quality of users, measured by the number of comments/shares on the platform.
* **Level**: Each user belongs to a specific level group, levels are based on the user's _interaction_ with the platform.
* **Popularity**: A quality of users, measured by the number of followers, owned copyrighted items, and partaken art exhibitions. 
* **Verified**: A specification granted to selected users based on the _popularity_ criteria in the platform.
* **User Interface**: User Interface (UI) is the space where interactions between users and the system occur.
* **Comment**: A written remark expressing an opinion or reaction under an art item.
* **Reply**: A written remark expressing an opinion or reaction as a response to a comment. A reply can be considered as a comment whose parent is a comment rather than an art item.
* **Homepage**: Introductory page for a user when he logs in to the system. It includes artworks of followed users, most popular artworks of the week, exhibitions and personalized recommendations based on the activity history.
* **Profile page**:  A page that gives information about the user. Profile page contains all the art items shared by the user.
* **Activity History**: A list containing all activity that a registered user made including posted art items, liked art items, comments, tag history, search history and location history. This list is the basis of personalized recommendations for a registered user.
* **Attendee**: A user who attends an online/offline exhibition.
* **Participant:** An abstract type of registered user, participating in an exhibition. Participants of an exhibition can either be a collaborator or an exhibition organizer.
* **Collaborator**: A user who works jointly with other collaborators in an exhibition.
* **Exhibition Organizer**: A user who organizes/publishes an online/offline exhibition. Exhibition organizer can change settings of the exhibition, invite other users as collaborators, and approve added art items . An exhibition organizer can hold the exhibition solo or collaboratively with other users, who will be called as _collaborators_.
* **Bid**: Class attached to an art item, specifying the attempt made to purchase the item by a registered user, provided that the item is for sale. Includes duration and amount.
* **Seller** : An active user that has made one of their art items open for sale.
* **Bidder** : A registered user that has made a bid on an art item that is for sale.
* **For sale**: A status of an art item, achieved on request of the active user owning that item, meaning that the item is accepting bids.
* **Username**: A string that allows registered users to log in their accounts. It will be publicly visible to other users and shall be unique.
* **Password**: A string that allows registered users to log in their accounts. It is essential for security and uniqueness of accounts.
* **Annotation**: A Web Resource. Typically, an Annotation has a single Body, which is a comment or other descriptive resource, and a single Target that the Body is somehow "about". The Annotation likely also has additional descriptive properties.
* **Notification**: A message that notifies a registered user when another registered user sent a message to the user, followed the user, commented on an art item of the user, liked an art item of the user, an art item of the user is sold or an art item removal is requested to the user. In accordance with the recommendation algorithm, the system may also send notifications to users.
* **Transaction**: Exchange of art item(s) and money based on trust between two active users. 
* **Ticket**: A request sent to a moderator for help with a problem with copyright or transaction issues by an active user. 
* **Message**: A piece of information that a registered user sends to another registered user through chatting system. When a message is sent, message receiver gets a notification. 
* **Chat**: User-to-user messaging interface that also keeps track of conversation history.
* **Follower**: A registered user following another registered user. A follower can see the latest art items posted by users she follows on her homepage.
* **Inappropriate Content**: Hate speech, predatory behavior, graphic violence, malicious attacks, and content that promotes harmful or dangerous behavior.
* **Geotagging**: Geotagging is the process of appending geographic coordinates to media based on the location of a mobile device. Geotags can be applied to photos, videos, websites, text messages, and QR codes, and could also include time stamps or other contextual information.
* **Bookmark**: Bookmarking is recording the address (URL) of a webpage to enable quick access in the future. Bookmarking an art item, exhibition or comment is storing the URLs of related entities for later reference.
* **Common password**: Common password refers to the passwords that are preferred quite commonly by the users - and therefore insecure. System checks if the provided password in the registration procedure is in the list of 20.000 common passwords from created by [Royce Williams](https://gist.github.com/roycewilliams/281ce539915a947a23db17137d91aeb7).

# Requirements

* **Note:** Here requirements are marked as (Completed), (In progress) or (Not started) according to the level of implementation. Some of the requirements have had updates and changes, for the latest version of the software requirements specification please refer [here](https://github.com/bounswe/bounswe2022group8/wiki/Realized-Requirements). 

# 1. Functional Requirements
 ### 1.1. User Requirements
   
<details>
<summary>1.1.1. Registration/Login</summary>

* 1.1.1.1. Users shall be able to register to the application providing their e-mail, username and password. (Completed) 
   * 1.1.1.1.1. Both e-mail and username shall be unique for each account. (Completed)
   * 1.1.1.1.2. Username of the user must start with a letter, cannot end with an underscore, must have at least 6 characters and can consist of letters, numbers or underscores. (Completed)
   * 1.1.1.1.3. Passwords of the user must have at least 10 characters, cannot be similar to his e-mail or username and cannot be a **common password**. (Completed)
* 1.1.1.2. Users shall be able to log in to the application using their credentials, (username or e-mail), and password. (Completed)
* 1.1.1.3. Logged-in users shall be able to safely log out. (Completed)
* 1.1.1.4. Registered users shall be able to reset their passwords when logged in from profile settings. (Completed)
* 1.1.1.5. Registered users shall be able to reset their password without being logged in to the application. In such cases, users shall receive a confirmation code to the e-mail accounts they provided in the registration. (Completed)
* 1.1.1.6. Users shall be able to safely delete their accounts. Deletion of an account leads to the removal of art items, comments and likes belonging to the deleted user from the platform. (Completed)
</details>

<details>
<summary>  1.1.2. Guest Users</summary>

* 1.1.2.1. Guest users shall be able to view the publicly visible art items on the platform. (Completed)
* 1.1.2.2. Guest users shall be able to zoom in to an art item to examine it more closely. (Completed)
* 1.1.2.3. Guest users shall be able to read the comments. (Completed)
* 1.1.2.4. Guest users shall be able to view other users' profiles. (Completed)
* 1.1.2.5. Guest users shall be able to get most popular art items and online/offline exhibitions of the week to the homepage. (Completed)
* 1.1.2.6. Guest users shall be able to use search engine of the platform. (refer to 1.2.2. for details) (Completed)

</details>

<details>
<summary> 1.1.3. Profile Management</summary>

* 1.1.3.1. Registered users shall be able to edit their personal information shown on their profile pages. (Completed)
     * 1.1.3.1.1. Registered users shall be able to add short descriptions about themselves on their profile pages. (Completed)
     * 1.1.3.1.2. Registered users shall be able to provide name, surname, age and location. (Completed)
     * 1.1.3.1.3. Registered users shall be able to upload/change their profile picture. (Completed)
* 1.1.3.2. Registered users shall be able to see their personal attributes provided by the platform according to their activities.
     * 1.1.3.2.1. Registered users shall be able to see their level based on their _interaction_ in the application. _Interaction_ shall be measured 
     according to the number of comments and shares they did on the platform. (In progress)
     * 1.1.3.2.2. Registered users shall be able to see their _popularity_ in the application. _Popularity_ metrics are listed in (1.2.5.1). (In progress)
* 1.1.3.3. Registered users shall be able to change settings on the profile.  (Completed, settings complete decided not to implement notifications)
     * 1.1.3.3.1. Registered users shall be able to mute or enable notifications. (Not started)
* 1.1.3.4. Active users shall be able to perform advanced operations on their profile page.
     * 1.1.3.4.1. Active users shall be able to create new tags for the art items. (In progress)
     * 1.1.3.4.2. Active users shall be able to apply for an account verification. (Not started)


</details>
   
<details>
<summary> 1.1.4. User Interaction </summary>

* 1.1.4.1. Registered users shall be able to follow other users. When a user follows other users, follower users shall be able to see the activities of the user followed, such as, art items and exhibitions on his homepage. (Completed)
* 1.1.4.2. Registered users shall be able to unfollow the users they have followed before. (Completed)
* 1.1.4.3. Registered users shall be able to upload and share art items. (Completed)
   * 1.1.4.3.1. Registered users shall be able to specify the type of the art item they upload. (Completed)
   * 1.1.4.3.3. Registered users shall be able to add a title to the art item they upload. (Completed)
   * 1.1.4.3.4. Registered users shall be able to add tag(s) to the art item they upload. (Completed)
   * 1.1.4.3.5. Registered users shall be able to add a description to the art item they upload. (Completed)
* 1.1.4.4. Registered users shall be able to like an art item. (Completed)
* 1.1.4.5. Registered users shall be able to make comments on art items. (Completed)
* 1.1.4.6. Registered users shall be able to like a comment. (In progress)
* 1.1.4.7. Registered users shall be able to reply to a comment. Reply is also considered as a comment. (In progress)
* 1.1.4.8. Registered users shall be able to edit their comments. Same functionality applies for replies. (In progress)
* 1.1.4.9. Registered users shall be able to attend an online exhibition as an attendee. (Completed)
* 1.1.4.10. Registered users shall be able to mark themselves as attendee to an offline exhibition by giving their location. (Not started)
* 1.1.4.11. Registered users shall be able to chat with other users. They shall be able to send and receive private messages. (Not started)
* 1.1.4.12. Registered users shall be able to bid on art items put for sale. (refer to 1.2.4.) (Completed)


 
</details>

<details>
<summary> 1.1.5. Copyright Infringement (Not started) </summary> 

* 1.1.5.1. Active users shall be able to demand copyright for an art item they created.
* 1.1.5.2. Active users shall be able to submit a copyright ticket to a moderator regarding a copyright issue.
* 1.1.5.3. A moderator shall be able to receive a copyright ticket from another user.
* 1.1.5.4. A moderator shall be able to ban a user if moderator(s) decided that a user constantly uploads art items that infringe copyrights or constantly uploads art items that are labeled as inappropriate content.
* 1.1.5.5. A moderator shall be able to remove an art item that was mentioned in the copyright ticket.
* 1.1.5.6. Registered users shall be able to write reports to a moderator about inappropriate content.

 
</details>

<details>
<summary> 1.1.6. Exhibitions </summary>

* 1.1.6.1. Registered users shall be able to organize online or offline exhibitions. (Completed)
    * 1.1.6.1.1. Exhibition organizers shall be able to add other users to the exhibition as collaborators. (Completed)
    * 1.1.6.1.2. Exhibition organizers shall be able to add art items to the online exhibition either by adding an existing art item from their 
gallery or uploading a new art item. (Completed)
    * 1.1.6.1.3. Exhibition organizers shall be able to send notifications to their followers about the exhibition (refer to 1.2.1.). (Not started) 
    * 1.1.6.1.4. Exhibition organizers shall be able to set the start and end date of the exhibition. (Completed)
    * 1.1.6.1.5. Exhibition organizers shall be able to tag the exhibition with the existing tags created by active users. (Not started) 
    * 1.1.6.1.6. Exhibition organizers shall be able to set title and description for the exhibition. (Completed)
    * 1.1.6.1.7. Exhibition organizers shall be able to approve/reject art items added to the exhibition by participants. (In progress, approval not necessary but they can edit though)
* 1.1.6.2. Registered users shall collaborate on an exhibition by accepting the invitation of exhibition organizers. (Partially Completed)
    * 1.1.6.2.1. Participants shall be able to add art items to the online exhibition either by adding an existing art item from their gallery or uploading a new art item. (Completed)
    * 1.1.6.2.2. Each art item added by a collaborator must be approved by an organizer in order to be visible (properly included) in the exhibition. (Not started) 
    * 1.1.6.2.3. In order to add someone as a collaborator, that user must be following the organizer. (Completed)
* 1.1.6.3. Registered users shall be able to attend an exhibition as an attendee. This type of involvement only grants viewing rights, no ability to make any changes. (Completed)
    * 1.1.6.3.1. Attendees of a physical exhibition shall be able to share their geographical location using geotagging on the platform. (Not started)

</details>

<details>
<summary> 1.1.7. Annotations </summary>

* 1.1.7.1. Registered users shall be able to annotate the text content with semantic tags, text or image. Text may be a URL that serves as a hyperlink.
   * 1.1.7.1.1. Registered users shall be able to annotate content in the comments/replies. (Completed)
   * 1.1.7.1.2  Registered users shall be able to annotate content in the descriptions of the art items. (Completed)
   * 1.1.7.1.3  Registered users shall be able to annotate content in the titles of the art items. (Completed)
   * 1.1.7.1.4. Registered users shall be able to annotate content in the descriptions of the online/offline exhibitions. (Not started)
   * 1.1.7.1.5. Registered users shall be able to annotate content in the titles of the online/offline exhibitions. (Not started)
   * 1.1.7.1.6. Registered users shall be able to change the body of the text annotations they have. (Completed)
   * 1.1.7.1.7. Registered users shall be able to delete their annotations. (Completed)
   * 1.1.7.1.8. Registered users shall be able to view text annotations made by other users. (Completed)
   * 1.1.7.1.9. Registered users shall be able to see when a text annotation is made by whom. (Completed)
* 1.1.7.2. Registered users shall be able to annotate the art items with text using rectangular boxes. (Completed)
   * 1.1.7.2.1. Registered users shall be able to change the body of the image annotations they have. (Completed)
   * 1.1.7.2.2. Registered users shall be able to delete their annotations. (Completed)
   * 1.1.7.2.3. Registered users shall be able to view image annotations made by other users. (Completed)
   * 1.1.7.2.4. Registered users shall be able to see when an image annotation is made by whom. (Completed)
   * 1.1.7.2.5. Registered users shall be able to hide image annotations to view the art item clearly. (Completed)

</details>

### 1.2. System Requirements
    
<details>
<summary> 1.2.1. Notification (Not started)</summary>

* 1.2.1.1. System shall send notifications to the users related to the exhibition functionality.
   * 1.2.1.1.1. Exhibition organizers shall be able to notify their followers via this platform about online/offline exhibitions they open.
   * 1.2.1.2.1. Users added by an exhibition organizer as a collaborator on the exhibition shall be notified with an invitation.
   * 1.2.1.3.1. Users holding an exhibition shall be notified when the collaborators add a new art item to the exhibition.
* 1.2.1.2. System shall send notifications to the users related to the bidding functionality.
   * 1.2.1.2.1. Seller shall be notified about offers they receive for the art items.
   * 1.2.1.2.2. Bidder shall be notified when the seller accepts the given offer.
   * 1.2.1.2.3. Bidder shall be notified when the seller declines the given offer.
   * 1.2.1.2.4. Users making an offer on an art item shall be notified when the art item receives a new offer.
* 1.2.1.3. Moderator shall be notified when a ticket about a problem or copyright is submitted by an active user.
* 1.2.1.4. Users shall be notified when one of their art items is removed due to copyright claims.
* 1.2.1.5. Users shall be notified when an error occurs during an action.

</details>

<details>
<summary> 1.2.2. Search </summary>

* 1.2.2.1. The system shall allow semantic search which provides/recommends any semantically related context based on the provided semantic tags. (In progress)
* 1.2.2.2. Text used in titles and the body of the descriptions shall be searchable semantically. (partially Completed)
* 1.2.2.3. The system shall support lexical search for users by their username, name and surname. (Completed)
* 1.2.2.4. The system shall support lexical search for art items by their title, description, owner's name, owner's surname, tag's name. (Completed)
* 1.2.2.5. The system shall support lexical search for offline exhibitions by their title and descriptions. (Completed)
* 1.2.2.6. The system shall support lexical search for online exhibitions by their title and descriptions. (Completed)
</details>

<details>
<summary> 1.2.3. Recommendation System </summary>

* 1.2.3.1. The platform shall track registered users’ activities and store the activity history. (Completed)
* 1.2.3.2. _Activity history_ shall consist of following activities of the registered user: art items to which he made a comment or under which he replied to a comment, art items he liked, art items under which he liked comments, users he follows, exhibitions he attended. (Completed)
* 1.2.3.3. _Activity history_ should include art items viewed by the user. (Completed)
* 1.2.3.4. The platform shall track the locations shared by the user using geotagging. (1.1.6.6.) (Not Started)
* 1.2.3.5. The platform shall recommend physical exhibitions according to the users’ interests based on their activity and geotag history. (Partially completed)
* 1.2.3.6. The platform shall recommend online exhibitions according to the users’ interests based on their activity. (Partially completed)
* 1.2.3.7. The platform shall recommend different art items based on the activity history of the registered user. Recommended art items shall be displayed on the homepage of the registered user. (Completed)
* 1.2.3.8. The platform shall recommend different users based on the activity history of the registered user. Recommended users shall be displayed on the homepage of the registered user. (Completed)

</details>

<details>
<summary> 1.2.4. Bidding System </summary>

* 1.2.4.1. The platform shall offer a bidding system to sell and buy art items via this platform, (for users meeting the criteria specified below). (Completed)
* 1.2.4.2. The system shall provide the regisered(level 1) users the option to open their (unsold) items for sale; by specifying minimum price and deadline. (Completed, no deadline but can close to sale whenever)
* 1.2.4.3. The system shall automatically close item to sale, when the deadline specified by the seller (active user) is reached. (Not started)
* 1.2.4.4. The system shall provide registered users the opportunity to open item for sale, in the item addition stage. (In progress)
* 1.2.4.5. Registered users shall be able to receive offers for their art items that are open for sale. (Completed)
* 1.2.4.6. Provided that the notifications are on, the owner shall receive a notification whenever they receive an offer for one of their art items. (In progress)
* 1.2.4.7. Provided that their notifications are on, registered users that have bid on a specific item, shall receive notifications, whenever that item receives an offer. (Not started)
* 1.2.4.8. The system shall provide the registered user with the opportunity to either accept or decline an offer for their art item. (Completed)
* 1.2.4.9. In the case that an offer is accepted for an art item, the item's status shall be changed to sold by the system. (Completed)
* 1.2.4.10. Registered users shall have the option to bid (make an offer) on art items, via specifying amount, provided that the item is open for sale and that the amount matches or exceeds the minimum price set by the seller. (Completed)
* 1.2.4.11. Provided that the notifications are on, a bidder shall receive a notification whenever one of their bids are rejected or accepted. (Not started)
* 1.2.4.12. In case of a conflict, the system shall provide both parties of the sale (seller and the bidder), with the ability to submit a ticket to a moderator specifying the problem. (Not started)
* 1.2.4.13. A moderator shall be able to receive tickets about sale conflicts. (Not started)
* 1.2.4.14. The system should keep records of all the bids on an item. (Completed)
* 1.2.4.15. The system should provide the seller with the ability to view a list of previous bids on a specific art item that is (or was) on sale, with sorting options according to date and price. (Completed, sorting acc. date)
* 1.2.4.16. The system shall provide sellers (registered user), with the ability to change the deadline and the minimum price for an art item that is for sale. (Completed)
* 1.2.4.17. The system should provide the seller and the buyer, a medium of communication via private messages (1.1.4.10). (Not started)
* 1.2.4.18. The transaction should take place out of the system as specified in the glossary and with the help of communication channels provided by the system (1.2.4.17). (Completed)
</details>

<details>
<summary> 1.2.5. Verification (Not started) </summary> 

* 1.2.5.1. _Popularity_ shall be measured according to the number of followers they have, number of copyrighted items, number of partaken art exhibitions and number of comments on their art item.
* 1.2.5.2. Active users shall be able to apply for an account verification.
* 1.2.5.3. Moderators shall be responsible for account verification requests. They shall accept the requests if the _popularity_ criteria is satisfied, otherwise they shall reject.  


</details>

<details>
<summary> 1.2.6. Location </summary> 

* 1.2.6.1. The system shall be able to keep a record of users' locations when they share by using geotagging. (Not started)
* 1.2.6.2. The system should be able to keep and process users' location history. (Not started)
* 1.2.6.3. The system should be able to keep and process location of the offline exhibition. (Completed)
</details>

<details>
<summary>  1.2.7. Annotation </summary>

* 1.2.7.1. The system shall provide an annotation system with text or images for users. (Completed)
* 1.2.7.2. Annotations must comply with the W3C Web Annotation Data Model and follow W3C standards. (Completed)
</details>
<details>
<summary>  1.2.8. Level System </summary>

* 1.2.8.1. System shall provide a level-based system to users according to their _interaction_ with the community. (Completed)
* 1.2.8.2. System shall measure the interaction of a user based on the _number of art items_ shared by the user and _number of comments_ made by him. (Completed)
* 1.2.8.3. Users shall obtain extra abilities according to their level (available actions are listed below, please refer to the related requirements articles for details) (Completed)
  * 1.2.8.3.1. Level 0, guest user, shall search and view comments, art items, and user profiles.  (Completed)
  * 1.2.8.3.2. Level 1, registered user, shall comment, post an art item, follow, like, send a private message, delete his/her art item, attend exhibition, hold exhibition, mark geographic location in exhibition, get recommendations based on activity, buy art item, demand verification and edit profile in addition to actions of guest user. (Partially Completed)
  * 1.2.8.3.3. Level 2, active user, shall add new custom tags, get copyright for art items, sell art items and submit a ticket to the system regarding a copyright issue in addition to actions of registered user. (Partially Completed, In progress)

</details>


# 2. Non-Functional Requirements
<details>
    <summary> 2.1. Portability</summary>
    
* 2.1.1. The system is mainly a web application with necessary API implementations. (Completed)
* 2.1.2. The system shall also have a native Android application that supports the same functionalities. (Completed)

</details>
<details>
    <summary> 2.2. Performance</summary>
    
* 2.2.1. The system shall respond to requests within 2 seconds. (Partially Completed)
* 2.2.2. The system should support up to 5000 requests per second. (Partially Completed)

</details>
<details>
    <summary> 2.3. Accessibility</summary>
    
* 2.3.1. The system shall be accessible on Android Platforms and web platforms. (Completed)
* 2.3.2. The system shall be compatible with popular Android Platforms and popular web platforms. (Completed)
* 2.3.3. The systems UI shall be accessible by any user regardless of any disability. (Completed as best as we could)
   * 2.3.3.1. The interface of the system should have clear layouts with distinct buttons, menus, and calls to action. (Completed)
   * 2.3.3.2. The interface should take maximum advantage of the available accessibility features such as leverage color, contrast, and visual hierarchy (Objective evaluation not possible).
   * 2.3.3.3. The interface should resize itself automatically according to the screen size of users' devices. (Completed)
   * 2.3.3.4. The interface should support accessibility options for colorblind users such as filters for different types of colorblindness. (Not started)

</details>
<details>
    <summary> 2.4. Availability</summary>

* 2.4.1. The project shall be available in English. (Completed)
* 2.4.2. The project shall support Chrome, Safari, Firefox browsers. (Completed)
* 2.4.3. The mobile application shall be available for Android KitKat and later (99.4%). (Completed)
* 2.4.4. The system shall have 99% of uptime. (Give or take)
* 2.4.5. In the case of an unexpected error, the system should recover in under 1 hour. (Sure)

</details>
<details>
    <summary> 2.5. Privacy</summary>

* 2.5.1. The project shall follow the rules defined by GDPR/KVKK. (Completed)
* 2.5.2. The system shall secure the private data of users, such as their contact information, according to the law of the protection of personal data. (Completed, to the best of implementors knowledge)
* 2.5.3. The copyright of artwork published should be protected. (Not started)
</details>
<details>
    <summary> 2.6. Security</summary>

* 2.6.1. User passwords shall be at least 10 characters long and cannot consist entirely of letters. (Completed)
* 2.6.2. User passwords shall be stored in a database using PBKDF2 algorithm with a SHA256 hash. (Completed)
* 2.6.3. The system shall run frequent and regular backups. (In progress)
* 2.6.4. The system should be secure against malicious attacks. (Sure, Safest place on the internet)
* 2.6.5. The website shall be able to work with up to date softwares. (Completed)
</details>

<details>
    <summary> 2.7. Annotations</summary>

* 2.7.1. Annotations shall comply with the [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) and follow [W3C 
standards](https://www.w3.org/standards/). (Completed)

</details>

<details>
    <summary> 2.8. Capacity </summary>

* 2.8.1. Each photo uploaded by a registered user, for an art item shall not exceed 10 MB in size. (Partially Completed, size limit for profile picture and compression on photos for web and mobile.)
* 2.8.2. One photo can be uploaded per art item. (Completed)

</details>

* **Note:** There were also some features implemented in the backend but not yet used in web frontend, those are marked as in progress. There were also some implemented in the web interface and not in mobile, for deatails plese refer to the milestone report and the application itself.







