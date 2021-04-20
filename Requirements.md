# Table of Contents
 * [Glossary](#glossary)
 * [1. Functional Requirements](#1-functional-requirements)
   * [1.1. User Requirements](#11-user-requirements)
     * [1.1.1. Sign Up](#111-sign-up)
     * [1.1.2. Sign In](#112-sign-in)
     * [1.1.3. Guest Users](#113-guest-users)
     * [1.1.4. Registered Users](#114-registered-users)
       * [1.1.4.1. Common Features](#1141-common-features)
       * [1.1.4.2. Community Member](#1142-community-member)
       * [1.1.4.3. Community Admin](#1143-community-admin)
   * [1.2. System Requirements](#12-system-requirements)
     * [1.2.1. Recommendation](#121-recommendation)
     * [1.2.2. Notification](#122-notification)
     * [1.2.3. Authorization](#123-authorization)
     * [1.2.4. Community](#124-community)
     * [1.2.5. Searching/Filtering](#125-searching-filtering)
     * [1.2.6. Home Page](#126-home-page)
 * [2. Non-Functional Requirements](#2-non-functional-requirements)
   * [2.1. Security](#21-security)
   * [2.2. Performance](#22-performance)
   * [2.3. Availability](#23-availability)
   * [2.4. Standards](#24-standards)
   * [2.5. Privacy](#25-privacy)

# <a name="glossary"></a> Glossary  
* **Accessible:** Community/Profile that appearing in search results.
* **Admin:** The main rulers of the application. This position is only for application developer team.
* **Community:** A platform with some ideology around particular subject. It is the main communication channel to share created purposeful content. 
* **Community Admin:** Superior manager of a community. This person manages all the data of the community and the community members
* **Community Creator:** User who created a community. This user is able to modify his/her community and its members.
* **Community Data Type:** Community specific fields that are used in Community Post Types.
* **Community Member:** User who joined to a community to experience or joy. The user can reach to the content of the community.
* **Community Post Types:** Varios post types in a community, either created and customized by community creator or given default(text and event).
* **Community Imperatives:** Compulsory fields that must take place in any of the community post types.
* **Content:** Anything published in a Community.
* **Default Posts:** "Community Post Types" that exist without the effort of community creator, upon a creation of a community. Text and Event.
* **Direct Message:** Communication style that allows two users to chat privately.
* **Engaging discussion:** Replying a comment.
* **Event:** A content which is an invitation and announcement for some activities.
* **Field:** A single piece of information that is part of a post or a template.
* **Follower:** A user who wants to see some other users content. To be a Follower, the user should be approved by the aimed user.
* **Guest User:** Person who is not registered to the application. This person still can use the application with some restrictions. 
* **Manifest:** Introduction text of a user or a community to give brief explanation about themselves to other users.
* **Non-Follower:** A user who does not follow the specified user.
* **Post:** A content which has predefined structures to bring out some experience a user acquired or cumulate some knowledge.
* **Profile Page:** A personal page for every other user to show personal data to other users.
* **PSP (Purpose Spesific Post) Template:** Basic post template that could be configured to made a community default by creator for members to use. Provided by the system.
* **Public Content:** Content which is visible to not only subscribers, but all users and guests.
* **Subscription:** Action that a user can take. After the subscription, a user can reach all the content from subscribed community.
* **Turning on notifications of a post:** The action of receiving notifications about any interactions related to the post.
* **User:** Person who registered to the application. This person can use all benefits of the application. For example he/she can create or join to a community while being able to keep contact with other users.  
---
# <a name="1-functional-requirements"></a> 1. Functional Requirements  
## <a name="11-user-requirements"></a> 1.1. User Requirements  
### <a name="111-sign-up"></a> 1.1.1. Sign Up  
* **1.1.1.1.** Users shall be able to start the sign up process by providing an e-mail and password. The e-mail shall be unique.
* **1.1.1.2.** Users should be able to start the sign up process by using their Google accounts.
* **1.1.1.3.** Users who initiated the sign up process shall be able to receive a verification e-mail.
* **1.1.1.4.** Users who used Google account for sign up should be able to skip the verification step.
* **1.1.1.5.** Users who verified their e-mail address shall select a user name for their profile to complete the sign up process. User name shall be unique.

### <a name="112-sign-in"></a> 1.1.2. Sign In  
* **1.1.2.1.** Registered users shall be able to sign in via username/password or e-mail/password.
* **1.1.2.2.** Registered users who signed up by their Google account should be able to sign in via their Google account.
* **1.1.2.3.** Registered users who signed in shall be able to sign out successfully.

### <a name="113-guest-users"></a> 1.1.3. Guest Users  
* **1.1.3.1.** Guest users shall be able to search for **accessible** communities and profiles.
* **1.1.3.2.** Guest users shall be able to view the **public content** of communities and profiles.

### <a name="114-registered-users"></a> 1.1.4. Registered Users  
* <a name="1141-common-features"></a> **1.1.4.1. Common Features**  
  * **1.1.4.1.1.** Registered users shall inherit the Guest users' requirements specified in requirement 1.1.3.
  * **1.1.4.1.2.** Registered users should be able to specify the level of privacy of their profiles.
  * **1.1.4.1.3.** Registered users shall be able to delete their profiles.
  * **1.1.4.1.4.** Registered users shall be able to subscribe to public communities.
  * **1.1.4.1.5.** Registered users shall be able to send request for subscribing private communities to the community admins.
  * **1.1.4.1.6.** Registered users shall be able to leave communities that they have subscribed before.
  * **1.1.4.1.7.** Registered users shall be able to send direct messages to the profiles they are following.
  * **1.1.4.1.8.** Registered users shall be able to send direct message request to the profiles they are not following.
  * **1.1.4.1.9.** Registered users shall be able to edit their profile page.
  * **1.1.4.1.10.** Registered users should be able to send invitations to their friends.
  * **1.1.4.1.11.** Registered users shall be able to reset their password. The resetting process starts with a verification e-mail.
  * **1.1.4.1.12.** Registered users shall be able to report the content they find inappropriate or offensive.

* <a name="1142-community-member"></a> **1.1.4.2. Community Member**  
  * **1.1.4.2.1.** Community members should be able to contribute to content in a Community within the predetermined ranges that Community Creator has ruled:
    * Creating Posts
    * Creating Events
    * Attending Events
    * Commenting
    * Hitting the like button
    * Tagging a different Post
    * Tagging a different Community
    * Posting Questions
    * Engaging Discussions
    * Responding
    * Attaching material
  * **1.1.4.2.2.** Community members shall be able to specify participation status to Events
  * **1.1.4.2.3.** Community members shall be able to view Community Posts and Events
  * **1.1.4.2.4.** Community members shall be able to view Community's other members.
  * **1.1.4.2.5.** Community members shall be able to turn on notifications of posts published in the community.

* <a name="1143-community-admin"></a> **1.1.4.3. Community Admin**
  * **1.1.4.3.1** Community admins shall inherit the Community Member's requirements specified in requirement 1.1.4.2.
  * **1.1.4.3.2.** Community Creator is the default Community Admin.
  * **1.1.4.3.3.** Community admins shall be able to give authorization to the Community members.
  * **1.1.4.3.4.** Community admins shall be able to set privacy options of the Community.
  * **1.1.4.3.5.** Community admins shall be able to warn Community Members because of hazardous posts or events.
  * **1.1.4.3.6.** Community admins shall be able to remove Community Members from the Community because of hazardous posts or events.
  * **1.1.4.3.7.** Community admins shall have no limits in contributing the Community content.
  * **1.1.4.3.8.** Community admins shall be able to publish/edit the Community Manifest
  * **1.1.4.3.9.** Community admins shall be able to close the Community.
  * **1.1.4.3.10.** Community admins shall be able to create **Community Data Types**.
  * **1.1.4.3.11.** Community admins shall be able to create **Community Post Types** by using default and also created data types.

## <a name="12-system-requirements"></a> 1.2. System Requirements  
### <a name="121-recommendation"></a> 1.2.1. Recommendation 
* **1.2.1.1.** System shall be able to recommend content and persons of interest.

### <a name="122-notification"></a> 1.2.2. Notification
* **1.2.2.1.** Users subscribe to the post shall be notified with the developments on that post.
* **1.2.2.2.** App should provide notifications to the notification center of the mobile device.

### <a name="123-authorization"></a> 1.2.3. Authorization
* **1.2.3.1.** Users who accept the invitations shall re-authorized.
* **1.2.3.2.** Users removed from the community will be re-authorized according to the communities privacy options.
* **1.2.3.3.** According to the community privacy options users having the right to see the posts shall be authorized accordingly.

### <a name="124-community"></a> 1.2.4. Community
* **1.2.4.1.** Posts, shared by authorized members shall be displayed on the community timeline.
* **1.2.4.2.** Users shall be authorized according to the community creators decisions.
* **1.2.4.3.** Posts shall have comment section.
* **1.2.4.4.** Post histories of communities will be stored.

### <a name="125-searching-filtering"></a> 1.2.5. Searching/Filtering
* **1.2.5.1.** Upon searching related people and posts shall be indexed.
* **1.2.5.2.** Upon searching, search history will be displayed.


### <a name="126-home-page"></a> 1.2.6. Home Page
* **1.2.6.1.** System shall provide search bar, tabs and community posts.
* **1.2.6.2.** System should provide community posts that users are registered.


# <a name="2-non-functional-requirements"></a> 1. Non-Functional Requirements  
## <a name="21-security"></a> 2.1. Security
* **2.1.1** User passwords and messages shall be encrypted or hashed
* **2.1.2** The system shall use https Protocol
* **2.1.3** Registration shall require either mobile or mail activation to avoid fake accounts and trolls

### <a name="22-performance"></a> 2.2. Performance
* **2.2.1.** ## users shall be supported
* **2.2.2.** ## requests shall be responded
* **2.2.3.** ## shall be the maximum response time

### <a name="23-availability"></a> 2.3. Availability
The product shall work as both:
* Web application
* Android app

### <a name="24-standarts"></a> 2.4. Standarts
* **2.4.1.** The system shall use the W3C activity stream standard 2.0 to implement subscriptions and notifications
* **2.4.2.** The semantics tagging shall be supported by wikidata.org

### <a name="25-privacy"></a> 2.5. Privacy
* **2.5.1.** User data shall be protected with compliance to KVKK
* **2.5.2.** Users shall accept privacy policy and user terms before they start using the product
