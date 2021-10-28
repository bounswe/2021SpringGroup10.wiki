# Table of Contents
 * [Glossary](#glossary)
 * [1. Functional Requirements](#1-functional-requirements)
   * [1.1. User Requirements](#11-user-requirements)
     * [1.1.1. Sign Up](#111-sign-up)
     * [1.1.2. Sign In](#112-sign-in)
     * [1.1.3. Guest Users](#113-guest-users)
     * [1.1.4. Registered Users](#114-registered-users)
       * [1.1.4.1. Common Features](#1141-common-features)
       * [1.1.4.2. Community Admin](#1142-community-admin)
   * [1.2. System Requirements](#12-system-requirements)
     * [1.2.1. Recommendation](#121-recommendation)
     * [1.2.2. Notification](#122-notification)
     * [1.2.3. Authorization](#123-authorization)
     * [1.2.4. Community](#124-community)
     * [1.2.5. Searching/Filtering](#125-searching-filtering)
     * [1.2.6. Home Page](#126-home-page)
     * [1.2.7. Registered User](#127-registered-user)
     * [1.2.8. Tagging](#128-tagging)

 * [2. Non-Functional Requirements](#2-non-functional-requirements)
   * [2.1. Security](#21-security)
   * [2.2. Performance](#22-performance)
   * [2.3. Availability](#23-availability)
   * [2.4. Standards](#24-standards)
   * [2.5. Privacy](#25-privacy)

# <a name="glossary"></a> Glossary  
* **Admin:** The main rulers of the application. This position is only for application developer team.
* **Community:** A platform with some ideology around particular subject. It is the main communication channel to share created purposeful content. 
* **Community Admin:** Superior manager of a community. This person manages all the data of the community and the community members.
* **Community Creation Page:** 
* **Community Imperatives:** Compulsory fields that must take place in any of the community post types.
* **Community Post Types:** Varios post types in a community, either created and customized by community creator or given default(text and event).
* **Community Profile Page:** A dedicated page for every other community to show profile picture, manifest, list of subscribers, and timeline to users.
* **Content:** Anything published in a Community.
* **Default Post Types:** "Community Post Types" that exist without the effort of community creator, upon a creation of a community. Text and Event.
* **Engaging discussion:** Replying a comment.
* **Event:** A content which is an invitation and announcement for some activities.
* **Field:** A single piece of information that is part of a post or a template.
* **Follower:** A user who wants to see some other users content. To be a Follower, the user should be approved by the aimed user.
* **Guest User:** Person who is not registered to the application. This person still can use the application with some restrictions. 
* **Interactive fields:** Poll and Participation fields.
* **Main Feed:** A Registered User Spesific page which shows posts of followed users and subscribed communities.
* **Manifest:** Introduction text of a user or a community to give brief explanation about themselves to other users.
* **Non-Follower:** A user who does not follow the specified user.
* **Notification Center:** A page which accumulates recieved notifications regarding to a registered user.
* **Post:** A content which has predefined structures to bring out some experience a user acquired or cumulate some knowledge.
* **Post Type Creation Page:** A page which is used to create new post types from given **fields** as a part of **community profile page**.
* **Privacy Level 1:** Community is public and user is not a member of community.
* **Privacy Level 2:** Community is public and user is a member of community.
* **Privacy Level 3:** Community is private and user is not a member of community.
* **Privacy Level 4:** Community is private and user is a member of community.
* **Profile Page:** A personal page for every other user to show personal data(profile picture, biography, subscribed communities and timeline) to other users.
* **PSP (Purpose Spesific Post) Template:** Basic post template that could be configured to made a community default by community admin for members to use. Provided by the system.
* **Public Content:** Content which is visible to not only subscribers, but all users and guests.
* **Search Bar:** The bar that enables users to search for communities and registered users.
* **Subscription:** Action that a user can take. After the subscription, a user can reach all the content from subscribed community.
* **Timeline:** Posts that a user post to a public community.
* **Turning on notifications of a post:** The action of receiving notifications about any interactions related to the post.
* **User:** Person who registered to the application. This person can use all benefits of the application. For example he/she can create or join to a community while being able to keep contact with other users.  
---
# <a name="1-functional-requirements"></a> 1. Functional Requirements  
## <a name="11-user-requirements"></a> 1.1. User Requirements  
### <a name="111-sign-up"></a> 1.1.1. Sign Up  
* **1.1.1.1.** Users shall be able to start the sign up process by providing an user-name, e-mail and password in the sign up page. 
* **1.1.1.2.** The user shall provide unique user-name and e-mail in the sign up process. [NON FUNCTIONAL]
* **1.1.1.3.** Users shall be able to sign up using their google and facebook accounts.

### <a name="112-sign-in"></a> 1.1.2. Sign In  
* **1.1.2.1.** Registered users shall be able to sign in via username/password or e-mail/password in the sign in page.
* **1.1.2.2.** Registered users who signed in shall be able to sign out successfully when log out button clicked by registered user.
* **1.1.2.3.** Registered sers shall be able to sign in using their google and facebook accounts.

### <a name="113-guest-users"></a> 1.1.3. Guest Users  
* **1.1.3.1.** Guest users shall be able to search for communities and profiles.
* **1.1.3.2.** Guest users shall be able to view the **public content** of communities and profiles.

### <a name="114-registered-users"></a> 1.1.4. Registered Users  
* <a name="1141-common-features"></a> **1.1.4.1. Common Features**  
  * **1.1.4.1.1.** Registered users shall inherit the Guest users' requirements specified in requirement 1.1.3.
  * **1.1.4.1.2.** Registered users' **profile page** shall have profile picture, biography, list of subscribed communities and timeline.
  * **1.1.4.1.3.** Registered users shall be able to change their profile picture from their **profile page**.
  * **1.1.4.1.4.** Registered users shall be able to subscribe to public communities from the **community page**.
  * **1.1.4.1.5.** Registered users shall be able to send request to the community admins for subscribing private communities from the **community page**.
  * **1.1.4.1.6.** Registered users shall be able to leave communities that they have subscribed before from the **community page**.
  * **1.1.4.1.7.** Registered users shall be able to report the content they find inappropriate or offensive from the **post**.
  * **1.1.4.1.8.** Registered users shall be able to directly follow other registered users with public profile from their **profile page**.
  * **1.1.4.1.9.** Registered users shall be able to send request for following registered users with private profile from their **profile page**.
  * **1.1.4.1.10.** Registered users shall be able to unfollow a registered user from their **profile page**.
  * **1.1.4.1.11.** Registered users shall be able to accept or reject following requests from the **notification center**.
  * **1.1.4.1.12.** Registered users should be able to contribute to content in a Community within the predetermined ranges that **Community Admin** has ruled. (You can check the privacy levels (1,2,3,4) from glossary part.)):
    * **1.1.4.1.12.1.** Creating Posts from the **community profile page** via using a post type from **community post types**. (2,4)
    * **1.1.4.1.12.2.** Interact with **interactive fields** of the post from post. (1,2,4)
    * **1.1.4.1.12.3.** Commenting posts from post. (1,2,4)
    * **1.1.4.1.12.4.** Hitting the like button whichin the post. (1,2,4)
    * **1.1.4.1.12.5.** Replying to comments from the post. (1,2,4)
    * **1.1.4.1.12.6.** View Community Posts from **timelines** and **main feed**. (1,2,4)
    * **1.1.4.1.12.7.** View Community's other members from the **community profile page**. (1,2,4)
    * **1.1.4.1.12.8.** Registered users shall be able to turn on notifications of posts published in the community from the post. (1,2,4)
  * **1.1.4.1.13.** Registered users shall be able to set privacy option of the Community they create in the community creation process from **community creation page**.
  * **1.1.4.1.14.** Registered users shall be able to set community profile photo in the community creation process from **community creation page**.
  * **1.1.4.1.15.** Registered users shall be able to set **manifest** in the community creation process from **community creation page**.
  * **1.1.4.1.16.** Registered users shall be able to search and filter posts according to the specific post type and its fields in the "main feed".

* <a name="1142-community-admin"></a> **1.1.4.2. Community Admin**
  * **1.1.4.2.1.** Community admins shall inherit the Registered User's requirements specified in requirement part 1.1.4.1.
  * **1.1.4.2.2.** Community admins shall be able to set another subscriber of the community as a community admin from the community's subscriber list.
  * **1.1.4.2.3.** Community admins shall be able to warn Community Members because of hazardous posts from the post.
  * **1.1.4.2.4.** Community admins shall be able to remove Community Members from the Community from the community's subscriber list.
  * **1.1.4.2.5.** Community admins shall be able to edit the Community's community picture from the **community profile page**.
  * **1.1.4.2.6.** Community admins shall be able to edit the Community's community **manifest** from the **community profile page**.
  * **1.1.4.2.7.** Community admins shall be able to create post types using these fields from the **post type creation page**:
    * Plain text field.
    * Photo field.
    * Date-time field.
    * Location field.
    * Price field.
    * Participation field.
    * Document field.
    * Poll field.


## <a name="12-system-requirements"></a> 1.2. System Requirements  
### <a name="121-recommendation"></a> 1.2.1. Recommendation 
* **1.2.1.1.** System shall be able to recommend content and persons of interest.

### <a name="122-notification"></a> 1.2.2. Notification
* **1.2.2.1.** Users who turned on their notifications to a post shall be notified with the developments on that post.
* **1.2.2.2.** App should provide notifications to the notification center of the mobile device.

### <a name="123-authorization"></a> 1.2.3. Authorization
* **1.2.3.1.** The privacy levels of users who accept the invitations from community admins shall be set accordingly.
* **1.2.3.2.** The privacy levels of users who removed from the community will be set accordingly.
* **1.2.3.3.** The privacy levels of users will be set according to the privacy option of the community.

### <a name="124-community"></a> 1.2.4. Community
* **1.2.4.1.** Post histories of communities will be stored.
* **1.2.4.2.** Community creator is the default **Community Admin**.
* **1.2.4.3.** Communities' profile page shall have community picture, manifest, subscribed members list and timeline. 
* **1.2.4.4.** Communities have default post types named as **default post types**

### <a name="125-searching-filtering"></a> 1.2.5. Searching/Filtering
* **1.2.5.1.** Upon searching related communities, people and posts shall be indexed under the **search bar**.

### <a name="126-home-page"></a> 1.2.6. Home Page
* **1.2.6.1.** System shall provide search bar, tabs and community posts.
* **1.2.6.2.** System should provide community posts that users are registered and publicly posted contents of followed registered users.

### <a name="127-registered-user"></a> 1.2.7. Registered User
* **1.2.7.1.** Registered users' **profile page** should have default profile picture and empty biography when a user have signed up.

### <a name="128-tagging"></a> 1.2.8. Tagging
* **1.2.8.1** The semantics tagging shall be supported by wikidata.org

# <a name="2-non-functional-requirements"></a> 2. Non-Functional Requirements  
## <a name="21-security"></a> 2.1. Security
* **2.1.1** User passwords shall be encrypted or hashed
* **2.1.2** The system shall use https Protocol

### <a name="22-performance"></a> 2.2. Performance
* **2.2.1.** 2000 users shall be supported
* **2.2.2.** 50 requests shall be responded in a second
* **2.2.3.** 4 seconds shall be the maximum response time

### <a name="23-availability"></a> 2.3. Availability
* **2.3.1.** The product shall work as Web application in Google Chrome
* **2.3.2.** The product shall work as Android application in Android version 10 and later versions.
* **2.3.3.** The system should be available 95% of the time.
* **2.3.4.** In the case of failure, the system should recover in at most 2 hours.

### <a name="24-standarts"></a> 2.4. Standarts
* **2.4.1.** The system shall use the W3C activity stream standard 2.0 to implement subscriptions and notifications

### <a name="25-privacy"></a> 2.5. Privacy
* **2.5.1.** User data shall be protected with compliance to KVKK
* **2.5.2.** Users shall accept privacy policy and user terms before they start using the product
