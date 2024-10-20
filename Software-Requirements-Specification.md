Google Docs file for an easier collaboration:
https://docs.google.com/document/d/1HC_wkNmQNYquxO7OQqlBkaaj2gjitTSsnjoqjPu3bKo/edit

# Software Requirements Specification

## Introduction
The Community Management System is a platform that enables users to create and participate in communities, discover relevant information, and engage through features like upvoting, commenting, and posting. The core objective of the application is to foster communication among individuals who share similar interests.

### Purpose
This document outlines the functional and non-functional requirements for the development of the Community Management System. It serves as a comprehensive guide for developers, designers, and stakeholders, ensuring a clear understanding of the system’s features, functionalities, and performance expectations. Additionally, it establishes a basis for validation, testing, and future enhancements of the platform.

### Scope
This SRS includes descriptions of the product's functions, constraints, and interactions within its environment. It specifies both mobile and desktop requirements where applicable.


### Definitions
**Community:** A group of people that share the same interest <br> 
**Content:** Text-based or media type contribution <br>
**Creator:** Admin of a community. It can be the initial creator of the community or another assigned person by the first one. <br>
**Moderator:** A user assigned by the creator and responsible for the content in a community. <br>
**User:** A user that uses the platform. <br>
**Template:** A certain form of a post. It might contain mandatory and/or non-mandatory fields. <br>
**Profile:** Users can create a page for represents their information. <br>
**Standard Search:** Keyword-based search among communities or users. <br>
**Advanced Search:** Based on the template search. For example, to search posts in a specific community that has an image field. <br>
**Template:** A frame that is defined by the community creator to provide a structure to community members for creating posts. <be>

### Labels
[Mobile] - The requirement is for the Mobile version of the application only <br>
[Desktop] - The requirement is for the Desktop version of the application only <br>
[573] - Requirement inherited from the SWE 573 Course <br>
[574] - Requirement newly specified in SWE 574 Course <br>

**An example of requirement labelling:** <br>
UP.6. [573] When users click on the save button on the profile page, the profile is saved message is displayed. <br>


### Document Overview
* The General Descriptions section describes the system-to-be's general perspective with its functions and system constraints. Assumptions while designing requirements and system dependencies are defined here. 
* The Functional Requirements section contains design-relevant requirements based on system features.
* The attributes section defines the quality requirements.
* References can be found in the last chapter.

## General Descriptions

### Product Perspective


### Product Functions
* **Sign Up:** The user signs up with a valid email address and password.
* **Login:** User login to the platform with the signed-up email address and password.
* **Template creation:** The creator of the community can define one or multiple templates that can be used to share information in that community.
* **Content creation:** The user can create text-based or media-type content in an enrolled platform if it is allowed in a template in that community. 
* **Content management:** The user can see and vote for other users' content or delete his/her content.
* **Community creation:** The user can create a new public community with custom rules. 
* **Community management:** Each community has a creator. That role can be delegated to another user. The creator can select other users as moderators.
* **Following people:** Users can follow other users.
* **Enrollment in communities:** Users can enroll in public communities.
* **Private communities:** Users can create private communities and send invitations to other users.
* **Suggestions:** The platform suggests similar and popular communities and people based on the enrolled communities of the user. 
* **Commenting on posts:** The community members can add comments under posts.
* **Visiting communities:** A user can visit a community and see posts and comments without joining into it.
* **Standard Search:** A user can search other users, posts, and communities with keywords.
* **Advanced Search:** A user can search posts that have specific template fields. 
* **Profile Management:** A user can create a profile by providing personal information like, a username, short bio, photograph, and title(profession).

### Constraints
**User Privacy:** The user data must be protected securely. <br>
**Content Protection for Private Communities:** Content in the private communities must be only available for the community members. <br>
**Community Protection:** A user cannot post into a community as a visitor. <br>
**Template Protection:** A user cannot post into a community without filling in mandatory fields in the selected post template.  <br>
**GDPR Compliance:** The system must comply with GDPR regulations, including: <br>
- Obtaining explicit user consent for data collection and processing. <br>
- Providing clear information to users about their data rights, including access, correction, and deletion. <br>
- Ensuring that users accept GDPR terms during registration. <br>

### Assumptions & Dependencies
* The system is in line with the Personal Data Protection Authority laws.
* Moderators and creators monitor communities actively and efficiently. 

## Functional Requirements
### 1. User Registration:

**Description:** Users should be able to sign up for the system. <br>
#### High-Level Requirements
**1.1. Requirement:[Mobile] [Desktop] [573]** The unregistered user shall be able to register to the system easily with the main credentials: username and password <br>
**1.2. Requirement:[Mobile] [Desktop] [574]** The new user shall see and accept KVKK rules. <br>
**1.3. Requirement:[Mobile] [Desktop] [573]** The new user shall see an invalid credentials message if he/she attempts to sign up with invalid credentials. <br>
**1.4. Requirement:[Mobile] [Desktop] [573]** The new user shall be able to enter other optional information like age, gender, country, email, phone, short bio. <br>
**1.5. Requirement [Mobile] [Desktop] [574]: The user shall be able to select topics of his/her interests** <br>
#### Detailed Requirements of User Registration (UR)
- **UR.1.[Mobile] [Desktop] [573]** When an unregistered user navigates to the application URL the system shall display the login page. 
- **UR.2.[Mobile] [Desktop] [573]** When an unsigned user navigates to the login page the page shall display the sign up button. 
- **UR.3.[Mobile] [Desktop] [573]** When a user clicks on the "Sign Up" button the system shall navigate to the sign-up page.
- **UR.4.[Mobile] [Desktop] [574]** When a user is on the sign-up page, they shall sign up by entering the username and password, checking the accept KVKK rules checkbox, and clicking on the sign-up button.
- **UR.5.[Mobile] [Desktop] [573]** When a user is on the sign-up page, if they provide an existing email address the system shall display a warning message as "This email address is already registered."
- **UR.6.[Mobile] [Desktop] [573]** When a user is on the sign-up page, if they do not provide an email address the system shall display a warning message as "The email address is missing."
- **UR.7.[Mobile] [Desktop] [573]** When a user is on the sign-up page, if they do not provide a password the system shall display a warning message as "The password address is missing."
- **UR.8.[Mobile] [Desktop] [573]** When a user is on the sign-up page, if they provide a non-English character in the email address the system shall display a warning message as "Invalid character."
- **UR.9.[Mobile] [Desktop] [573]** When a user on the sign-up page, if they provide a non-English character in the password the system shall display a warning message as "Invalid character."
- **UR.10.[Mobile] [Desktop] [574]** When a user is on the sign-up page, if they do not accept the GDPR rules by checking the accept GDPR rules checkbox the system shall display a warning message as "You must read and accept GDPR rules to proceed with the sign up.”
- **UR.11.[Mobile] [Desktop] [574]** When a user signs up successfully, the system shall navigate to the login screen.
- **UR.12.[Mobile] [Desktop] [574]** When a user create an account, the user shall be able to delete the account.
- **UR.13.[Mobile] [Desktop] [574]** When a user signs up successfully, the system shall navigate to the interests selection page.
- **UR.14.[Mobile] [Desktop] [574]** The system shall store the user’s selected interests after registration.


### 2. User Login:

**Description:** Registered users must be able to log in to the system. <br>
#### High-Level Requirements
**2.1. Requirement:** The user shall log in with a valid username and password. <br>
**2.2. Requirement:** The user shall see an invalid credentials message if he/she attempts to log in with invalid credentials. <br>
**2.3. Requirement:** The user shall logout once they want to shut down the system. <br>

#### Detailed Requirements of User Login (UL)
- **UL.1.** When a user is on the login page, they shall sign in by entering the username and password and clicking on the sign-in button.
- **UL.2.** When a user is on the login page, if they provide an invalid username, the system shall display a warning message as "This email address is not registered."
- **UL.3.** When a user is on the login page, if they provide an invalid password the system shall display a warning message as "This password is not correct."
- **UL.4.** When a user is on the login page, if they do not provide an email address the system shall display a warning message as "The email address is missing."
- **UL.5.** When a user is on the login page, if they do not provide a password the system shall display a warning message as "The password address is missing."
- **UL.6.** When a user logs in successfully, the system shall navigate to the main screen.

### 3. Main Page:

**Description:** Registered users must be able to see the activities of communities and following users on the main page. <br>
#### High-Level Requirements
**3.1. [Mobile] [Desktop] [574]Requirement:** The user shall see activities of all public communities. <br>
**3.2. [Mobile] [Desktop] [574]Requirement:** The user shall see the hot topics from communities. <br>
**3.3. [Mobile] [Desktop] [574]Requirement:** The user shall search for other users by their name by clicking search button. <br>
**3.5. [Mobile] [Desktop] [574]Requirement:** The user shall search for communities by their name by clicking search button. <br>
**3.6. [Mobile] [Desktop] [574]Requirement:** The user shall search for posts by advanced search by clicking search button. <br>
**3.7. [Mobile] [Desktop] [574]Requirement:** The user shall see suggested communities. <br>
**3.8. [Mobile] [Desktop] [574]Requirement:** The user shall do advanced search by templates, txt, geolocation, number, video, audio, file. <br>
**[Mobile] [Desktop] [574]3.9. Requirement:** The user shall see recent communities on the right side bar. <br>
#### Detailed Requirements of Main Page (MP)
- **MP.1.[Mobile] [Desktop] [574]** When the user is on the main page, they shall see hot topics of communities, recent communities, home, create community, post, communities and search button. 
- **MP.2.[Mobile] [Desktop] [574]** When the user is on the search page, the user searches for a keyword by typing the keyword on the search box, and clicking on the search button. 
- **MP.3.[Mobile] [Desktop] [574]** When the user is on the search page and the user searches for a keyword, the system shall list all the posts and users (names) that have that keyword.  
- **MP.4.[Mobile] [Desktop] [574]** When the user is on the search page, the user shall extend the advanced search sidebar by clicking on the advanced search button.
- **MP.5.[Mobile] [Desktop] [574]** While the users are on a community page they shall search for posts with specific template items by clicking on the advanced search button and selecting the template items that will be searched.
- **MP.6.[Mobile] [Desktop] [574]** While the users are on a community page, they shall search for posts with specific template items and keywords by clicking on the advanced search button, selecting the template items that is to be searched and typing the keywords for items.



### 4. Search Page:

**Description:** The user can perform basic or advanced search for communities, posts, and users. <br>

#### High-Level Requirements
**4.1. Requirement [Mobile] [Desktop] [574]:** The user shall search for posts, communities, and users by advanced search by clicking the search button, selecting the type of the fields, and filling in the selected fields. <br>
**4.2. Requirement [Mobile] [Desktop] [574]:** The user shall do the advanced search for posts by templates by their text, textarea, date, geolocation, number, image, video, audio, and file. <br>
**4.3. Requirement [Mobile] [Desktop] [574]:** The user shall filter communities based on their labels and tags. <br>

#### Detailed Requirements for Search Page (SP)
- **SP.1 [Mobile] [Desktop] [573]:** When the user is on the search page and the user searches for a keyword, the system shall list all the posts that have that keyword.
- **SP.2 [Mobile] [Desktop] [574]:** When the user is on the search page, the user shall select the type of search as community, post, and user.
- **SP.3 [Mobile] [Desktop] [574]:** While the users are on a community page, they shall search for posts with specific template items by selecting the content type as the post and the template item types that will be searched.
- **SP.4 [Mobile] [Desktop] [574]:** While the users are on a community page they shall search for posts with specific template items by selecting the type of content as a post, selecting template item types, and typing search keywords.
- **SP.5 [Mobile] [Desktop] [574]:** While the users are on a community page they shall search for communities by selecting the type of content as a community and typing search keywords.
- **SP.6 [Mobile] [Desktop] [574]:** While the users are on a community page they shall search for users by selecting the type of content as a user and typing search keywords.
- **SP.7 [Mobile] [Desktop] [574]:** The user clicks on the filter to see available topics.
- **SP.8 [Mobile] [Desktop] [574]:** The user filters communities when clicking on the filter button and selecting a label and/or a tag.



### 5. Content Creation:

**Description:** Users should be able to create text-based or media-type content within enrolled communities. <br>
#### High-Level Requirements
**5.1.[Mobile] [Desktop] [573] Requirement:** The user shall share text-based content when he/she is enrolled in a community that has a template that enables text-based content share. <br>
**5.2. [Mobile] [Desktop] [573]Requirement:** The user shall share video-based content when he/she is enrolled in a community that has a template that enables video-based content share. <br>
**5.3.[Mobile] [Desktop] [573] Requirement:** The user shall share audio-based content when he/she is enrolled in a community that has a template that enables audio-based content share. <br>
**5.4.[Mobile] [Desktop] [573] Requirement:** The user shall share image-based content when he/she is enrolled in a community that has a template that enables image-based content share. <br>
**5.5.[Mobile] [Desktop] [573] Requirement:** The user shall share geolocation when he/she is enrolled in a community that has a template that enables geolocation content share. <br>
**5.6.[Mobile] [Desktop] [573] Requirement:** The user shall share date-time content when he/she is enrolled in a community that has a template that enables date-time-based content share. <br>
**5.7.[Mobile] [Desktop] [573] Requirement:** If a user clicks on the share button without filling all the mandatory fields the system shall display an error message. <br>
**5.8. [Mobile] [Desktop] [574]Requirement:** The user shall select a label and a tag for each post they create. <br>

#### Detailed Requirements for Content Creation (CC)
- **CC.1.[Mobile] [Desktop] [573]** While there is a text input field the user shall enter a text in lower case.
- **CC.2.[Mobile] [Desktop] [573]** While there is a text input field the user shall enter a text in upper case.
- **CC.3.[Mobile] [Desktop] [573]** While there is a link input field the user shall enter a link input.
- **CC.4.[Mobile] [Desktop] [573]** While there is a date-time input field the user shall enter a date-time input including year, month, day, hour, minute, second, and time zone.
- **CC.5.[Mobile] [Desktop] [573]** While there is a video input field the user shall enter a video input by clicking on select video button and selecting video in MP4 format on the local computer.
- **CC.6.[Mobile] [Desktop] [573]** While there is an audio input field the user shall enter an audio input by clicking on the select audio button and selecting audio in MP3 format on the local computer.
- **CC.7.[Mobile] [Desktop] [573]** While there is an image input field the user shall enter an image input by clicking on the select image button and selecting the image in PNG format on the local computer.
- **CC.8.[Mobile] [Desktop] [573]** When the user fills in all the mandatory fields and clicks on the create post button, the system shall create a post in that community.
- **CC.9.[Mobile] [Desktop] [573]** If the user does not fill in at least one mandatory field and clicks on the create post button, the system shall display an error message as "All mandatory fields must be filled."
- **CC.10.[Mobile] [Desktop] [573]** The system shall display mandatory fields with red.
- **CC.11.[Mobile] [Desktop] [574]** The user shall select a label first and a tag later related to that label for each post s/he created.

### 6. Content Management:

**Description:** Users must have the ability to manage their content. <br>

#### High-Level Requirements
**6.1. [Mobile] [Desktop] [573]Requirement:** The user shall see the content of a community when he/she enrolls in it. <br>
**6.2. [Mobile] [Desktop] [573]Requirement:** The user shall vote for content in a community when he/she enrolls in it. <br>
**6.3. [Mobile] [Desktop] [573]Requirement:** The user shall react to content with emojis in a community when he/she enrolls in it. <br>
**6.4. [Mobile] [Desktop] [573]Requirement:** The enrolled user shall comment on posts in that community. <br>
**6.5. [Mobile] [Desktop] [573] Requirement:** The enrolled user shall be able to post content. <br>
**6.6. [Mobile] [Desktop] [574] Requirement:** The user shall see the post label and tag. <br>
#### Detailed Requirements for Content Management (CM)
- **CM.1.[Mobile] [Desktop] [573]:** While the users are on the community page, shall see posts in that community in ascending order by their creation and update date.
- **CM.2.[Mobile] [Desktop] [573]:** A user in a community shall click on the upvote button and increase the number of upvotes for that post.
- **CM.3.[Mobile] [Desktop] [573]:** A user in a community shall click on the downvote button and increase the number of downvotes for that post.
- **CM.4.[Mobile] [Desktop] [573]:** A user in a community shall click on the react button and select an emoji to create a reaction with that emoji or increase the number of emoji reactions with that emoji.
- **CM.5.[Mobile] [Desktop] [573]:** A user in a community shall enter a text consisting of English letters and numbers a comment to the comment fields and click on the comment button.
- **CM.6.[Mobile] [Desktop] [573]:** If a user does not enter a text into the comment section, the comment button shall remain unclickable and greyed out.
- **CM.7.[Mobile] [Desktop] [573]:** If a user enters a text that has anything else than English letters and numbers in the comment field, the comment button shall remain unclickable and greyed out.

### 7. Community Creation:

**Description:** Users should be able to create new communities with custom rules. <br>
#### High-Level Requirements
**7.1. Requirement[Mobile] [Desktop] [573]:** A user shall create a community with the following information: community name, short description, community picture, rules, creation date <br>
**7.2. Requirement[Mobile] [Desktop] [573]:** A community creator shall create custom community rules. <br>
**7.3. Requirement[Mobile] [Desktop] [573]:** A community creator shall create post templates with mandatory and non-mandatory fields. <br>
**7.4. Requirement[Mobile] [Desktop] [573]:** The user shall be able to accept/decline invitations. <br>
**7.5. Requirement[Mobile] [Desktop] [573]:** The community must have either public or private. <br>
**7.6. Requirement[Mobile] [Desktop] [573]:** Private communities shall display title, description. <br>
**7.7. Requirement[Mobile] [Desktop] [574]:** The system shall allow the community creator to set initial community tags or categories for better discoverability. <br>
**7.8. Requirement[Mobile] [Desktop] [573]:** The user shall be able to create a community without creating a post template. The post template creation process shall be optional. <br>
**7.9. Requirement[Mobile] [Desktop] [573]:**  If a user starts to create a post template and decides to cancel, they shall be able to discard the template and navigate back to the Create Community page without saving any changes. <br>
**7.10. Requirement[Mobile] [Desktop] [573]:** The community creator shall select a label and tag related to that label. <br>

#### Detailed Requirements of Community Creation (ComC)
- **ComC.1.[Mobile] [Desktop] [573]:** While the users are on the main page, they shall click on the create community button to create a community.
- **ComC.2.[Mobile] [Desktop] [573]:** While the users are on the Create Community page, they shall select the community privacy as private or public by using the privacy switch.
- **ComC.3.[Mobile] [Desktop] [573]:** While the users are on the Create Community page, they shall click on the add template button to add a template to that community.
- **ComC.4.[Mobile] [Desktop] [573]:** While the users are on the Create Community page, when they click on the add template button the system shall navigate to the create template page.
- **ComC.5.[Mobile] [Desktop] [573]:** While the users are on the Create Template page, they shall click on the add field button to add a field to that template.
- **ComC.6.[Mobile] [Desktop] [573]:** When on the add field section, The user shall select the field type from the dropdown menu.
- **ComC.7.[Mobile] [Desktop] [573]:** When on the add field section, The user shall check the mandatory checkbox to make that field mandatory.
- **ComC.8.[Mobile] [Desktop] [573]:** While the users are on the Create Template page, they shall click on the save button to save that template after they define at least one field.
- **ComC.9.[Mobile] [Desktop] [573]:** While the users are on the Create Template page, when they click on the save button the system shall navigate to the Create Community page.
-**ComC.10.[Mobile] [Desktop] [573]:** While the users are on the Create Community page, they shall enter the community rules into the community rules text field by using English letters and numbers.
- **ComC.11.[Mobile] [Desktop] [573]:** While the users are on the Create Community page If they enter a text that has anything else than English letters or numbers in the community rules field, the save button shall remain unclickable and greyed out.
- **ComC.12.[Mobile] [Desktop] [573]:** While the users are on the Create Community page, they shall click on the save button to save that template after they define at least one template and community rules.
- **ComC.13.[Mobile] [Desktop] [573]:** While the users are on the Create Community page, when they click on the save button the system shall navigate to that community page.
- **ComC.14.[Mobile] [Desktop] [573]:** While the users are on the Create Community page If they do not define at least one template and community rules, the save button shall remain unclickable and greyed out.
- **ComC.15.[Mobile] [Desktop] [574]:**  While the users are on the Create Community page, they shall have the option to set community tags using a tag input field.
- **ComC.16.[Mobile] [Desktop] [574]:** While the users are on the Create Community page, the "Add Template" button shall be optional, and users shall be able to proceed with creating the community without clicking on it.
- **ComC.17.[Mobile] [Desktop] [574]:** While the users are on the Create Template page, they shall see a “Cancel” button, which, when clicked, shall navigate them back to the Create Community page without saving any template information.
- **ComC.18.[Mobile] [Desktop] [574]:** The community creator shall select labels to see tags related to that label while s/he creates a community.  

### 8. Community Management:

**Description:** Each community should have a creator, and that role should be manageable. <br>
#### High-Level Requirements
**8.1.[Desktop][Mobile][574] Requirement:** The community creator shall delegate the creator role to another user. <br>
**8.2.[Desktop][Mobile][574] Requirement:** The community creator shall select moderators. <br>
**8.3.[Desktop][Mobile][574] Requirement:** The community creator and moderators shall accept invitations. <br>
**8.4.[Desktop][Mobile][574] Requirement:** The community creator and moderators shall invite other users. <br>
**8.5. [Desktop][Mobile][574] Requirement:** The community creator shall assign a topic to the community.
**8.6. [Desktop][Mobile][574] Requirement:** The community creator shall remove a user.
**8.7. [Desktop][Mobile][574] Requirement:** The moderator shall remove a user.


#### Detailed Requirements of Community Management (ComM)
- **ComM.1[Desktop][Mobile][574]** When the community creators are on the community page, they shall click on the edit button to navigate to the edit roles page.
- **ComM.2[Desktop][Mobile][574]** When the community creators are on the edit community page, they shall select another user from the delegate creator dropdown and click on the delegate button to delegate the creator role to another user in that community. 
- **ComM.3[Desktop][Mobile][574]** When the community creators are on the edit roles, they shall select another user and click on the assign button to assign a new moderator.
- **ComM.4[Desktop][Mobile][574]** While the community creators are on the edit community page, they shall see the list of the current moderator(s).
- **ComM.5[Desktop][Mobile][574]** While community creators are on the community page when click on the reported content button, the system shall navigate to the reported content page and they shall see all the reported posts and comments.
- **ComM.6[Desktop][Mobile][574]** The community creator shall select a topic from the topic list when he/she creates a community.
- **ComM.7[Desktop][Mobile][574]** When an admin/moderator needs to remove a user, s/he shall remove the user from the community by entering his/her username in the search button, selecting the related user, and clicking on the remove button.

### 9. Following People:

**Description:** Users should be able to follow other users on the platform. <br>
#### High-Level Requirements
**9.1. Requirement:[Desktop][Mobile][573]** The user shall follow other users. <br>
**9.2.  Requirement: [Desktop][Mobile][574]**: The user shall be able to view a list of users they are following and followers. <br>
**9.3.  Requirement: [Desktop][Mobile][574]**: The user shall be able to unfollow users they no longer want to follow. <br>
**9.4.  Requirement: [Desktop][Mobile][574]**:The user shall be able to follow other users on the platform. <br>
#### Detailed Requirements of Following People (FP)
- **FP.1.1[Desktop][Mobile][574]**: While the user is viewing a community post, they shall click on the username to navigate to the user profile page.    
- **FP.1.2[Desktop][Mobile][574]**:While the user is viewing a comment under a post, they shall click on the username in the comment to navigate to the user profile page.    
- **FP.1.3[Desktop][Mobile][574]**: While the user is viewing the search results, they shall click on the username in the result to navigate to the user profile page.    
- **FP.1.4[Desktop][Mobile][574]**: While the user is viewing another user's profile page, they shall click on the "Follow" button to follow that user.    
- **FP.1.5[Desktop][Mobile][574]**: While the user is viewing another user's profile page, the system shall change the "Follow" button to "Following" when the user successfully follows that profile.
- **FP.1.6[Desktop][Mobile][574]**: While the user is viewing another user's profile page, if the profile is private, the system shall display a "Request Sent" message after the user clicks the follow button, and they shall not see the "Following" status until the request is approved.    
- **FP.1.7[Desktop][Mobile][574]**: While the user is viewing their profile page, they shall be able to click on a "Following" tab to see a list of users they are following.    
- **FP.1.8[Desktop][Mobile][574]**: While the user is viewing their profile page, they shall be able to click on a "Followers" tab to see a list of users who are following them.    
- **FP.1.9[Desktop][Mobile][574]**: While the user is viewing another user's profile page, they shall click on the "Unfollow" button to unfollow that user.    
- **FP.1.10[Desktop][Mobile][574]**: While the user is viewing another user's profile page, the system shall change the "Following" button to "Follow" when the user successfully unfollows that profile.


### 10. Enrollment and Leaving Communities:

**Description:** Users must be able to enroll and leave public communities. <br>

#### High-Level Requirements
**10.1. [Desktop][Mobile][573] Requirement:** A user shall enroll in a public community. <br>
**10.2. [Desktop][Mobile][573] Requirement:** A user shall see the custom rules of a community. <br>
**10.3. [Desktop][Mobile][573] Requirement:** A user shall see activities when he/she is enrolled in a community. <br>
**10.4. [Desktop][Mobile][573] Requirement:** A user shall quit a community. <br>
**10.5. [Desktop][Mobile][573] Requirement:** A user shall see activities when he/she visits a public community without enrolling. <br>
**10.6. [Desktop][Mobile][573] Requirement:** A user shall see labels and tags of communities. <br>

#### Detailed Requirements of Enrollment in Communities (EC)
- **EC.1. [Desktop][Mobile][573]:** A user shall see activities when he/she visits a public community without enrolling. When users are on the search results page they shall navigate to a community page as a visitor by clicking on a community name and they see the posts, comments to the posts, reactions to the posts, community members, and community rules in that community.
- **EC.2. [Desktop][Mobile][573]:** A user shall see activities when he/she visits a public community without enrolling. When users are on the community page, they shall see the community rules by clicking on the community rules button.
- **EC.3. [Desktop][Mobile][573]:** When users are on the community page, they shall quit the community rules by clicking on the quit community button.
- **EC.4. [Desktop][Mobile][574]:** A user shall see labels and tags of public communities on the home page, activity summary, and search results.
- **EC.5. [Desktop][Mobile][574]:** A user shall see labels and tags of private communities in the invitations lists.
- **EC.6. [Desktop][Mobile][574]:** A user shall see labels and tags of private communities on the home page, activity summary, and search results if the user is invited.


### 11. Private Communities:

**Description:** Users should be able to create private communities.<br>
#### High-Level Requirements
**11.2. Requirement:** The creator of a private community shall invite other users to private communities. <br>
**11.3. Requirement:** A user shall receive an invitation when he/she is invited into a private community. <br>
**11.4. Requirement:** A user shall have access to the private community when he/she accepts the private community invitation. <br>
**11.5. Requirement:** A user shall reject a private community invitation. <br>
#### Detailed Requirements of Private Communities (PC)
- **PC.1.** While creators are on the private community page they shall type usernames to invite users to the private communities. 
- **PC.2.** When creators are on the invitations button in private community page they shall accept the users to the private communities. 

### 12. Suggestions:

**Description:** The system should suggest similar and popular communities and people.<br>
#### High-Level Requirements
**12.1. Requirement:** The system shall provide suggested people based on user participation.<br>
**12.2. Requirement:** The system shall provide suggested communities based on user participation.<br>
#### Detailed Requirements of Suggestions (PC)
- **PC.1.** When users are on the main page, the system shall display 5 suggested communities on the left side under the suggested communities header.
- **PC.2.** When users are on the main page, the system shall display 10 suggested people on the left side under the suggested people header.
- **PC.3.** When users are on the main page, they shall navigate to that community page by clicking on a community name in the suggested communities on the left side under the suggested communities header.
- **PC.4.** When users are on the main page, they shall navigate to that user profile page by clicking on a user name in the suggested users on the left side under the suggested users header.
- **PC.5.** The system shall list 5 suggested communities as 3 randomly selected communities in 10 most popular communities and 2 randomly selected 20 least popular communities.
- **PC.6.** The system shall list 10 suggested users as 7 randomly selected users in the 100 most popular people and 3 randomly selected users of 1000 least popular users.

### 13. User Profiles:

**Description:** The users can create public profile pages.<br>
#### High-Level Requirements
**13.1. Requirement:** The user shall create a profile by providing a bio, photo, birthdate, location and title.<br>
**13.2. Requirement:** The user shall edit a profile. <br>
**13.3. Requirement:** The user shall list the communities that is being enrolled <br>
**13.4. Requirement:** The user shall list the invitations of communities that s/he is a moderator/creator. <br>

#### Detailed Requirements of User Profiles (UP)
- **UP.1.** When users are on the main page, they shall navigate to the profile page by clicking on the right top button.
- **UP.2.** When users are on the profile page, they shall click account button to define a short bio by using English letters and numbers.
- **UP.3.** When users are on the account page, and define a bio, if they enter text that has anything else than English letters or numbers in the community rules field, the save button shall remain unclickable and greyed out and the frame of the bio field is highlighted with red.
- **UP.4.** When users are on the account page, they shall state the county they are part of.
- **UP.5.** When users are on the account page, they shall enter birth date information.
- **UP.6.** When users are on the account page, they shall upload a profile picture (avatar) in PNG or JPG format from the local computer by clicking on the upload button and selecting an image. The image shall not exceed 2MB.
- **UP.7.** When users upload a profile picture, they shall be able to crop, adjust, and preview the image before saving.
- **UP.8.** When users are on the account page, they shall remove their current avatar by clicking a "Remove Avatar" button, which shall revert their profile picture to a default system avatar.
- **UP.9.** When users attempt to upload an image in a non-supported format (other than PNG or JPG) or exceeding the file size limit (2MB), the system shall display an error message, and the upload shall be rejected.
- **UP.10.** When users are on the account page and upload a new avatar, they shall be prompted to confirm changes by clicking a "Save" button or discard the changes by clicking a "Cancel" button.
- **UP.11.** When users are on the account page, they shall update their profile by changing their bio, title, and profile pictures and clicking on the save button.
- **UP.12.** When users are on the account page, they shall save their profile by clicking on the save button.
- **UP.13.** When users are on the invitation page, they shall list the user invitations to the communities that they manage.
- **UP.14.** When users are on the My Communities page, they shall list the communities that they are enrolled or manage.
- **UP.15.** When users are on the My Communities page, they shall leave the communities that they are enrolled.
- **UP.16.** When users are on the My Communities page, they shall visit the communities that they are enrolled or manage.
- **UP.17.** When users are on the My Communities page, they shall see the last activities of the communities that they are enrolled or manage.
- **UP.18.** When users are on the My Communities page, they shall see the number posts of of the communities that they are enrolled or manage.
- **UP.19.** When users are on the My Communities page, they shall see the number members of of the communities that they are enrolled or manage.

### 14. Recommendations:

**Description:** User gets community, post, and user recommendations so he/she can check new posts, users, and, communities.<br>

#### High-Level Requirements

* **14.1.[Mobile][Desktop][574] Requirement:** The system shall recommend communities, posts, and users to users based on their activity and preferences.

#### Detailed Requirements of Recommendations (R)

* **R.1.[Mobile][Desktop][574] Requirement:** The system shall use machine learning algorithms to analyze user data, such as followed communities, liked posts, and interactions with other users, to identify relevant recommendations.
* **R.2.[Mobile][Desktop][574] Requirement:** The system shall recommend communities that are similar to those the user follows or has interacted with in the past.
* **R.3.[Mobile][Desktop][574] Requirement:** The system shall recommend posts that are relevant to the user's interests based on their past activity and preferences.
* **R.4.[Mobile][Desktop][574] Requirement:** The system shall recommend users who have similar interests or are connected to the user's network.
* **R.5.[Mobile][Desktop][574] Requirement:** The system shall present recommendations in a clear and visually appealing format, such as a personalized feed or a dedicated recommendations section.
* **R.6.[Mobile][Desktop][574] Requirement:** The system shall allow users to customize their recommendations by adjusting preferences or filtering content.
* **R.7.[Mobile][Desktop][574] Requirement:** The system shall continuously update recommendations based on new user data and interactions.
* **R.8.[Mobile][Desktop][574] Requirement:** The system shall provide basic recommendations, such as popular posts, trending communities, and featured users, even for users with limited activity or data.
* **R.9.[Mobile][Desktop][574] Requirement:** The system shall ensure that basic recommendations are relevant and engaging to a wide range of users.
* **R.10.[Mobile][Desktop][574] Requirement:** The system shall periodically update basic recommendations to keep them fresh and relevant.


### 15. Badges:

**Description:** User earns badges based on their activities on the system. <br>

#### High-Level Requirements
**15.1. System-Wide Badges Requirements**
- **15.1.1 Requirement [Desktop][Mobile][574]:** The system shall provide system-wide badges that users can earn by completing actions or reaching milestones applicable across the entire platform. <br>
- **15.1.2 Requirement [Desktop][Mobile][574]:** The system shall support predefined levels or tiers for system-wide badges to represent increasing levels of achievement. <br>
- **15.1.3 Requirement [Desktop][Mobile][574]:** The system shall display system-wide badges on the user’s profile in a section labelled “Badges.” <br>

**15.2. Community-Specific Badges Requirements**
- **15.2.1 Requirement [Desktop][Mobile][574]:** The system shall allow community admins to create and customize community-specific badges, with options to define badge name, icon, and criteria. <br>
- **15.2.2 Requirement [Desktop][Mobile][574]:** The system shall allow community admins to edit or retire badges to keep badge criteria and availability up to date with community guidelines. <br>
- **15.2.3 Requirement [Desktop][Mobile][574]:** Community-specific badges shall be applicable to the whole community or specific users chosen by the community admin. <br>

#### Detailed Requirements for Badges (BD)
- **BD.1. System-Wide Badges**
  - **BD.1.1 [Desktop][Mobile][574]:** The system shall allow users to earn badges by completing actions such as posting content, receiving upvotes, or reaching milestones like anniversaries or user levels.
  - **BD.1.2 [Desktop][Mobile][574]:** The system shall provide predefined badges for system-wide achievements such as “Top Contributor,” “1-Year Member,” or “10,000 Upvotes Received.”
  - **BD.1.3 [Desktop][Mobile][574]:** The system shall display a visual representation of badges, including the badge icon and title, in the user’s profile.
  - **BD.1.4 [Desktop][Mobile][574]:** The system shall automatically update the user’s profile with the appropriate badge once a milestone or activity threshold is achieved.

- **BD.2. Community-Specific Badges**
  - **BD.2.1 [Desktop][Mobile][574]:** Community admins shall be able to access a badge management interface in the community settings.
  - **BD.2.2 [Desktop][Mobile][574]:** The badge management interface shall allow admins to create badges by specifying a badge name, icon, and the criteria for earning the badge (e.g., number of posts, membership duration).
  - **BD.2.3 [Desktop][Mobile][574]:** The system shall allow community admins to modify or retire badges from the badge management interface, ensuring the updates reflect in the community badge list immediately.
  - **BD.2.4 [Desktop][Mobile][574]:** Community admins shall have the option to manually assign badges to individual users or groups of users based on specific contributions or community involvement.



### 16. Activity Summary:

**Description:** An activity summary is created for users not logged in to the system for a while. <br>

#### High-Level Requirements
**16.1. Requirement [Desktop][Mobile][574]:** While the user is offline on the system for a week or more, he/she shall see an activity summary. <br>
**16.2. Requirement [Desktop][Mobile][574]:** The user shall see the activity summary as a pop-up on the home page. <br>
**16.3. Requirement [Desktop][Mobile][574]:** The user shall see the activity summary for a timeline from his/her last login to the day he/she logged in again. <br>
**16.4. Requirement [Desktop][Mobile][574]:** The activity summary shall have the popular posts in the communities where the user is a participant. <br>
**16.5. Requirement [Desktop][Mobile][574]:** The activity summary shall have the new users in the communities where the user is a participant. <br>
**16.6. Requirement [Desktop][Mobile][574]:** The activity summary shall have the new communities that the user might be interested in based on the current recommendation system. <br>
**16.7. Requirement [Desktop][Mobile][574]:** The user shall see the activity summary on the home page. <br>

#### Detailed Requirements for Activity Summary (AS)
- **AS.1 [Desktop][Mobile][574]:** When the user clicks on the community name in the activity summary, the user shall navigate to that community page.
- **AS.2 [Desktop][Mobile][574]:** When the user clicks on the community name in the activity summary, the user shall navigate to that community page.
- **AS.3 [Desktop][Mobile][574]:** When the user clicks on the user name in the activity summary, the user shall navigate to that user profile page.
- **AS.4 [Desktop][Mobile][574]:** When the user clicks on the post title in the activity summary, the user shall navigate to that post page where the post comments and reactions are available.


### 17. Abuse Report:
**Description:** An abuse report is created for members to report an abuse.<br>
#### High-Level Requirements
**17.1.[Mobile][Desktop][574] Requirement:** Members of a community shall be able to report abuse.<br>
**17.2.[Mobile][Desktop][574] Requirement:** The user with an admin role shall see the complaints of abuse and misconduct reported by the members on the dashboard. <br>
**17.3.[Mobile][Desktop][574] Requirement:** The system shall notify moderators when an abuse report is filled. <br>
**17.4.[Mobile][Desktop][574] Requirement:** The user shall report abuse on posts, comments, and messages.<br>
#### Detailed Requirements of Abuse Report(AR)
* **AR.1.[Mobile][Desktop][574] Requirement:** While a member is viewing content (posts, comments) in the community feed, they shall be able to report abuse.<br>
* **AR.2.[Mobile][Desktop][574] Requirement:** When a member sees abuse in a comment or post in a community, s/he shall report the abuse by clicking the "Report Abuse" button next to the comment or post.<br>
* **AR.3.[Mobile][Desktop] [574] Requirement:** When a user has an admin/moderator role, s/he shall be able to list the complaints of abuse by clicking the "Abuse Reports" button.<br>
* **AR.4.[Mobile][Desktop] [574] Requirement:** An admin/moderator shall remove the user if s/he validated the abuse.<br>
* **AR.6.[Mobile][Desktop][574] Requirement:** When a member is removed from a community after an abuse report, s/he shall get an informative message "You have been removed from community 'xxx' due an abuse."via platform notifications.<br>
* **AR.7.[Mobile][Desktop][574] Requirement:** When the user fills in an abuse report, the system shall immediately notify moderators via platform notifications.<br>
* **AR.8.[Mobile][Desktop][574] Requirement:** Users who report abuse shall receive a confirmation notification that their report has been submitted.<br>
* **AR.9.[Mobile][Desktop][574] Requirement:** The system shall notify the user once the report has been reviewed and a decision has been made by the moderators.

### 18. GDPR Compliance:

#### High-Level Requirements
**18.1.** The system shall obtain explicit consent from users for all data collection and processing activities and shall allow users to withdraw consent at any time, as required by GDPR. <br>
**18.2.** The system shall clearly inform users about the types of data collected, purposes of data processing, and user rights through a Privacy Policy accessible on all platforms, in compliance with GDPR. <br>
**18.3.** The system shall provide mechanisms for users to access, correct, and delete their personal data, in accordance with GDPR rights. <br>
**18.4.** The system shall implement data minimization by collecting only the data necessary for its intended purposes and limiting data storage duration based on a defined retention policy. <br>

#### Detailed Requirements of GDPR Compliance (GC)
- **UR.4. [Mobile] [Desktop] [574]:** When a user is on the sign-up page, they shall sign up by entering the username and password, checking the accept GDPR rules checkbox, and clicking on the sign-up button.
- **UR.10. [Mobile] [Desktop] [574]:** When a user is on the sign-up page, if they do not accept the GDPR rules by checking the accept GDPR rules checkbox the system shall display a warning message as “You must read and accept GDPR rules to proceed with the sign up.”
- **GC.1. [Mobile] [Desktop] [574]:** The application shall have a dedicated page for Communiche User Agreement, which includes website and user terms (such as Code of Conduct etc.).
- **GC.2. [Mobile] [Desktop] [574]:** The application shall have a dedicated page for Privacy Policy, where data retention policy is included.

## Attributes
* The system must ensure the secure storage and protection of user data, following Personal Data Protection Authority laws.
* Content within private communities must only be accessible to community members, ensuring strict privacy measures.
* The system must comply with relevant data protection laws and regulations.
* Active and efficient monitoring tools must be in place for both community moderators and creators to ensure content adherence to community rules.
* The system should be compatible with common web browsers to ensure accessibility across various platforms.

## References
> IEEE Guide for Software Requirements Specifications," in IEEE Std 830-1984, vol., no., pp.1-26, 10 Feb. 1984, doi: 10.1109/IEEESTD.1984.119205. keywords: {Software engineering;System analysis and design;software;requirements;specifications},