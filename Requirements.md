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

# <a name="1-functional-requirements"></a> 1. Functional Requirements  
## <a name="11-user-requirements"></a> 1.1. User Requirements  
### <a name="111-sign-up"></a> 1.1.1. Sign Up  
* **1.1.1.1.** Users shall be able to start the sign up process by providing an e-mail and password.
* **1.1.1.2.** Users should be able to start the sign up process by using their Google accounts.
* **1.1.1.3.** Users who initiated the sign up process shall be able to receive a verification e-mail.
* **1.1.1.4.** Users who used Google account for sign up should be able to skip the verification step.
* **1.1.1.5.** Users who verified their e-mail address shall select a user name for their profile to complete the sign up process.

### <a name="112-sign-in"></a> 1.1.2. Sign In  
* **1.1.2.1.** Registered users shall be able to sign in via username/password or e-mail/password.
* **1.1.2.2.** Registered users who signed up by their Google account should be able to sign in via their Google account.

### <a name="113-guest-users"></a> 1.1.3. Guest Users  
* **1.1.3.1.** Guest users shall be able to search for **accessible** communities and profiles.
* **1.1.3.2.** Guest users shall be able to view the **public content** of communities and profiles.

### <a name="114-registered-users"></a> 1.1.4. Registered Users  
* <a name="1141-common-features"></a> **1.1.4.1. Common Features**  
  * **1.1.4.1.1.** Registered users shall inherit the Guest users' requirements specified in requirement 1.1.3.
  * **1.1.4.1.2.** Registered users should be able to specify the level of privacy of their profiles.
  * **1.1.4.1.3.** Registered users shall be able to delete their profiles.
  * **1.1.4.1.4.** Registered users shall be able to join public communities.
  * **1.1.4.1.5.** Registered users shall be able to send request for joining private communities to the community admins.
  * **1.1.4.1.6.** Registered users shall be able to leave communities that they have joined before.
  * **1.1.4.1.7.** Registered users shall be able to send direct messages to the profiles they are following.
  * **1.1.4.1.8.** Registered users shall be able to send direct message request to the profiles they are not following.
  * **1.1.4.1.9.** Registered users shall be able to edit their profile page.
  * **1.1.4.1.10.** Registered users should be able to send invitations to their friends.

* <a name="1142-community-member"></a> **1.1.4.2. Community Member**  
  * **1.1.4.2.1.** Community members should be able to contribute to content in a Community within the predetermined ranges that Community Creator has ruled:
    * Creating Posts
    * Creating Events
    * Commenting
    * Tagging a different Post
    * Tagging a different Community
    * Posting Questions
    * Engaging Discussions
    * Responding
    * Attaching material
  * **1.1.4.2.2.** Community members shall be able to specify participation status to Events
  * **1.1.4.2.3.** Community members shall be able to view Community Posts and Events
  * **1.1.4.2.4.** Community members shall be able to view Community's other members.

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