# Glossary 
* **User/Content Creator**: A person who opens and uses the application or website as logged in.
* **Guest**: A person who opens and uses the application or website without signing in.
* **Tag**: A string which can be used to identify an art item or search for semantically related art items.
* **Art Item**: A visual(?) piece of art belonging to a specific user, possibly having a copyright.
* **Exhibition**: A (3D?) page containing a collection of art items belonging to either a single or multiple users.
* **(Discussion) Forum**: A page where users discuss about specific art items and/or art related topics.
* **Verified**: A specification granted to selected users based on the artistic value criteria.
* **Level**: Each user belongs to a specific level group, levels are based on user's interaction with the platform and popularity.
* **Interaction**: A quality of users, measured by number of comments/shares on the platform.
* **Popularity**: A quality of users, measured by the number of followers, owned copyrighted items and partaken art exhibitions.
* **User Interface**: User Interface (UI) is the space where interactions between users and system occur.

# Requirements

# 1. Functional Requirements
<details>
    <summary> 1.1. User Requirements</summary>
    
* 1.1.1. Registration and Login
    * 1.1.1.1. Users shall be able to sign up the application using their first name, last name, e-mail, username and password. E-mail and username shall be unique for each account. 
    * 1.1.1.2. Users should be able to sign up with their Google accounts. 
    * 1.1.1.3. Users shall be able to login the application using their credentials, username and password.
    * 1.1.1.4. Users shall be able to safely log out.
    * 1.1.1.5. Users shall be able to reset their password when logged in.
    * 1.1.1.6. Users shall be able to reset their password without being logged in the application. In such cases, users shall receive a confirmation code to the e-mail accounts they provided in registration.
    * 1.1.1.7. Users shall be able to safely delete their accounts. Deletion procedure should give a limited amount of time for user to recover his account. Within this interval, data of the user activity shall be preserved. 

* 1.1.2. Guests
    * 1.1.2.1. Guests shall be able to examine the art items in the website, read the comments and discussion in the forum without having to create an account.
* 1.1.3. Profile Management
    * 1.1.3.1. Users shall be able to enrich their profile by providing a short description, location, profile picture, website link and Twitter link.
    * 1.1.3.2. Users shall be able to set which information is visible to public in their profile.
    * 1.1.3.3. Users shall be able to follow other users. They shall be able to see the users they follow and users they are followed by.
    * 1.1.3.4. Users shall be able to set their visibility to public or private anytime they want. Visibility determines if profile of a user can be seen by other users. Users with private profiles shall be able to benefit from other features of the application as users with public profiles.
    * 1.1.3.5. Users shall be able to see their activity history. Activity history shall include art items they clicked on to examine, liked or shared and posts they've read on discussion forums.
    * 1.1.3.6. Users shall be able to see their level based on their interaction in the application. Interaction shall be measured according to the number of comments and shares they did on the platform.
    * 1.1.3.7. Users shall be able to see their popularity metric based on the number of followers they have, copyrighted items and art exhibitions they hold.
    * 1.1.3.8. Users shall be able to recognized as a verified account if their **artistic values** are enough, on demand. (?)
    * 1.1.3.11. Users shall be able to mute or enable notifications.
    * 1.1.3.12. Users shall be able to create new tags.

    </details>

<details>
    <summary> 1.2. System Requirements</summary>
    
* 1.2.1. Notification
    * 1.2.1.1. Artists should notify its followers via this platform about physical exhibitions they open.
* 1.2.2. Search
    * 1.2.2.1. The system should allow semantic search which provides/recommends any semantically related context based on the provided semantic tags.
    * 1.2.2.2. Text used in titles and the body of the entries in the discussion forums can be searchable semantically.
* 1.2.3. Recommendation
    * 1.2.3.1. The platform should also track users’ activities, and based on the history, the platform may recommend similar artworks or artists of the users’ interests.
    * 1.2.3.2. The platform should recommend any other events of the users’ interests based on their geotag history.
* 1.2.4. Payment System
    * 1.2.4.1. The platform shall offer a bidding system for the copyrighted artworks by the demand of the owner, and thus, artists can sell their items via this platform.
    * 1.2.4.2  The system shall offer a payment system which enables artists to sell their works.
* 1.2.5. Verification 
    * 1.2.5.1  If the artist claim for verified account, the system should verify them based on its artistic values that contribute to the platform.
* 1.2.6. Location 
    * 1.2.6.1. The system shall be able to track users' location.
    * 1.2.6.2  The system should be able to keep and process users location history
* 1.2.7. Annotation
    * 1.2.7.1 The system shall provide an annotation system with text or image for users.
    * 1.2.7.2  Annotations must comply with the W3C Web Annotation Data Model and follow W3C standards.
* 1.2.8. Level System
    * 1.2.8.1 System shall provide a level-based system to users according to their interactions and popularity.
* 1.2.9. Copyright Requirements 
    * 1.2.9.1 The system should be able to issue copyright claims on demand.
    </details>

# 2. Non-Functional Requirements
<details>
    <summary> 2.1 Portability Requirements</summary>
    
* 2.1.1 The system is mainly a web application with necessary API implementations.
* 2.1.2 The system shall also have a native Android application that supports the same functionalities.

    </details>
<details>
    <summary> 2.2 Performance Requirements</summary>
    
* 2.2.1 The system shall respond to requests within 2 seconds (Except possibly at the payment stage).
* 2.2.2 The system should support up to 5000 requests per second.

    </details>
<details>
    <summary> 2.3 Accessibility Requirements</summary>
    
* 2.3.1 The system shall be accessible on Android Platforms and web platforms.
* 2.3.2 The system shall be compatible on popular Android Platforms and popular web platforms.
* 2.3.3 The system shall comply with (Web Content Accessibility Guidelines)[https://www.w3.org/WAI/standards-guidelines/] proposed by W3C.
* 2.3.4 The systems UI shall be accessible by any user regardless any disability.
    * 2.3.4.1. Interface of the system should have clear layouts with distinct buttons, menus, and calls to action.
    * 2.3.4.2. Interface should take maximum advantage of the available accessibility features such as leverage color, contrast and visual hierarchy.
    * 2.3.4.3. Interface should resize itself automatically according to screen size of users' device.
    * 2.3.4.4. Interface should support accessibility options for colorblind users such as filters for different types of colorblindness.

    </details>
