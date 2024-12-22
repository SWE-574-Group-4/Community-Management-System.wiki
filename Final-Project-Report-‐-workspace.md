
# SWE 574 Final Project Report
### 22.12.2024
### Group-4 / Communiche App
Github Repository URL: [https://github.com/SWE-574-Group-4/Community-Management-System](https://github.com/SWE-574-Group-4/Community-Management-System)  <br>
Git Tag URL:  https://github.com/SWE-574-Group-4/Community-Management-System/releases/tag/v0.9.0 <br>
Deployment URL:  https://communiche.vercel.app/home <br>

### Group-4 Members:
1. ATAKAN ÖZGÜNER	
1. BURAK COŞAR
1. CEMİLE ELİF TOP
1. SEHER İREM KURT
1. MEHMET EYÜPOĞLU
1. ONUR ALTINKURT	
1. RASHID GAITOV

## Honor Code
Related to the submission of all the project deliverables for the SWE574 Fall 2024
semester project reported in this report, we, as Group-4, declare that:

• All the material that we are submitting related to our project (including but not
limited to the project repository, the final project report, and supplementary documents)
have been exclusively prepared by Group-4.

Name: ATAKAN ÖZGÜNER	  
Signature:  
Name: BURAK COŞAR  
Signature:  
Name: CEMİLE ELİF TOP  
Signature:  
Name: SEHER İREM KURT  
Signature:  
Name: MEHMET EYÜPOĞLU  
Signature:  
Name: ONUR ALTINKURT	  
Signature:  
Name: RASHID GAITOV  
Signature:  


## Final Review
### Deliverables
1. Bug Fixes
2. Community Specific Badges
3. Recommendation System
4. Interest Selection
5. Followers & Following System
6. Testing

### 1: Bug Fixes
 - Status: Partially Completed
 - For the final milestone, since the demonstration, we have worked on several bugs that were reported before, during and right after milestone 2. Most of the known bugs are resolved, some bugs are labeled as wontfix as their priority are low and does not affect our core functionalities.

### 2: Community Specific Badges
 - Status: Completed
 - In this milestone, we have started and finalized our community specific badges, an addition to now enriched system-wide badges. This feature allows communities to have specific badges with specific descriptions and adjustable icons & color scheme. These new badges can be awarded directly, or new rulesets can be assigned to achieve them within communities.

### 3: Recommendation System
 - Status: Completed
 - We have aimed to improve user experience, by implementing a recommendation system that can help new users to integrate easily, and find the communities that they can enjoy being part of. Users can declare their interests using tags, and the recommendation system utilizes these tags to recommend matching communities.

### 4: Interest Selection
 - Status: Completed
 - Users can now select their interests from wide variety of possibilities, and can re-shape their Communiche experience. By introducing interest selection, it is now possible to recommend communities to related individuals.

### 5: Followers & Following System
 - Status: Completed
 - We have introduced the followers and following system, where users can follow each other, and easily access their follower & following lists from their profiles or dropdown menu from the navigation bar.

### 6: Testing

 - Status: Completed
 - In this final milestone, additional to the unit tests that we have covered, now User Tests are introduced. 

# TBD ADD USER TESTS DETAILS HERE

## DEMO USER INFORMATION - TBD
DO WE EVEN NEED SUCH INFORMTION?

## Project Details

### Status of Deployment

- Communiche App is deployed and can be accessed at: https://communiche.vercel.app/home
- Application components are dockerized and currently running on cloud instance.
### Project Overview

The **Communiche App** was conceptualized as a feature-rich platform designed to connect individuals with shared interests, enabling users to create and participate in communities, engage with posts, upvote, comment, and discover relevant information. The project aimed to deliver a system that integrates social, community-driven interactions with advanced features such as user profiles, community management, content creation and gamification features such as badges.

#### Objectives and Scope:
The system was designed to:

-   Foster user engagement through public and private communities with customizable templates and rules.
-   Provide advanced functionality like user-interactions such as comments, following and likes, additionally search, interest selections, personalized recommendations and badges.
-   Enable role-based management for creators and moderators, including tools for abuse reporting and badge assignment.

#### Deliverables

The final product successfully delivered all major planned features, meeting the functional and non-functional requirements outlined in the SRS. Key functionalities included:

1.  **User Features**: Registration, login, profile management, and the ability to follow/unfollow users.
2.  **Community Features**: Creation and management of public/private communities, role delegation, and advanced tagging for discoverability.
3.  **Content Interaction**: Users could create, vote, comment on, and manage posts with structured templates.
4.  **Search and Recommendations**: Search options, alongside with recommendation system that works according to user's interest selections.
5.  **Abuse Reporting**: A robust abuse reporting mechanism, with notifications for moderators and transparent resolution processes.
6.  **Badge and Achievement Systems**: Badges for user achievements and community-specific contributions, encouraging participation.
7.  **Cross-Platform Compatibility**: Seamless functionality on both mobile and desktop platforms.


### Software Requirements Specification

Software Requirements Specification can be accessed at [https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification)

### Design
You can find design related contents from the following:
Designs: [https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Designs](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Designs)
Mock Ups: [https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Mock-Ups](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Mock-Ups)

### Status of the Project
Status of Each Requirement:

### Table of Requirements:

### 1. User Registration:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 1.1.[Mobile] [Desktop] [573] Requirement: The unregistered user shall be able to register to the system easily with the main credentials: username and password. | Completed |             |
| 1.2.[Mobile] [Desktop] [574] Requirement: The new user shall see and accept GDPR rules. | Completed |             |
| 1.3.[Mobile] [Desktop] [573] Requirement: The new user shall see an invalid credentials message if he/she attempts to sign up with invalid credentials. | Completed |             |
| 1.4.[Mobile] [Desktop] [573] Requirement: The new user shall be able to enter other optional information like age, gender, country, email, phone, short bio. | Completed |             |
| 1.5.[Mobile] [Desktop] [574] Requirement: The user shall be able to select topics of his/her interests. | Completed |             |

---

### 2. User Login:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 2.1. Requirement: The user shall log in with a valid username and password. | Completed |             |
| 2.2. Requirement: The user shall see an invalid credentials message if he/she attempts to log in with invalid credentials. | Completed |             |
| 2.3. Requirement: The user shall logout once they want to shut down the system. | Completed |             |

---

### 3. Main Page:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 3.1. [Mobile] [Desktop] [574] Requirement: The user shall see activities of all public communities. | Completed |             |
| 3.2. [Mobile] [Desktop] [574] Requirement: The user shall see the hot topics from communities. | Completed |             |
| 3.3. [Mobile] [Desktop] [574] Requirement: The user shall search for other users by their name by clicking search button. | Completed |             |
| 3.5. [Mobile] [Desktop] [574] Requirement: The user shall search for communities by their name by clicking search button. | Completed |             |
| 3.6. [Mobile] [Desktop] [574] Requirement: The user shall search for posts by advanced search by clicking search button. | Partially | The post search with intervals is not present|
| 3.7. [Mobile] [Desktop] [574] Requirement: The user shall see suggested communities. | Completed |             |
| 3.8. [Mobile] [Desktop] [574] Requirement: The user shall do advanced search by templates, txt, geolocation, number, video, audio, file. | Not completed |The users may do a simple search for all the mentioned fields. The template search is nor present|
| 3.9. [Mobile] [Desktop] [574] Requirement: The user shall see recent communities on the right side bar. | Completed |             |

---

### 4. Search Page:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 4.1. Requirement [Mobile] [Desktop] [574]: The user shall search for posts, communities, and users by advanced search by clicking the search button, selecting the type of the fields, and filling in the selected fields. | Completed |             |
| 4.2. Requirement [Mobile] [Desktop] [574]: The user shall do the advanced search for posts by templates by their text, textarea, date, geolocation, number, image, video, audio, and file. | Not completed |             |
| 4.3. Requirement [Mobile] [Desktop] [574]: The user shall filter communities based on their labels and tags. | Not completed |             |

---

### 5. Content Creation:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 5.1.[Mobile] [Desktop] [573] Requirement: The user shall share text-based content when he/she is enrolled in a community that has a template that enables text-based content share. | Completed |             |
| 5.2. [Mobile] [Desktop] [573] Requirement: The user shall share video-based content when he/she is enrolled in a community that has a template that enables video-based content share. | Completed |             |
| 5.3.[Mobile] [Desktop] [573] Requirement: The user shall share audio-based content when he/she is enrolled in a community that has a template that enables audio-based content share. | Completed |             |
| 5.4.[Mobile] [Desktop] [573] Requirement: The user shall share image-based content when he/she is enrolled in a community that has a template that enables image-based content share. | Completed |             |
| 5.5.[Mobile] [Desktop] [573] Requirement: The user shall share geolocation when he/she is enrolled in a community that has a template that enables geolocation content share. | Completed |             |
| 5.6.[Mobile] [Desktop] [573] Requirement: The user shall share date-time content when he/she is enrolled in a community that has a template that enables date-time-based content share. | Completed |             |
| 5.7.[Mobile] [Desktop] [573] Requirement: If a user clicks on the share button without filling all the mandatory fields the system shall display an error message. | Completed |             |
| 5.8. [Mobile] [Desktop] [574] Requirement: The user shall select a label and a tag for each post they create. | Completed |             |

---

### 6. Content Management:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 6.1. [Mobile] [Desktop] [573] Requirement: The user shall see the content of a community when he/she enrolls in it. | Completed |             |
| 6.2. [Mobile] [Desktop] [573] Requirement: The user shall vote for content in a community when he/she enrolls in it. | Completed |             |
| 6.3. [Mobile] [Desktop] [573] Requirement: The user shall react to content with emojis in a community when he/she enrolls in it. | Completed |             |
| 6.4. [Mobile] [Desktop] [573] Requirement: The enrolled user shall comment on posts in that community. | Completed |             |
| 6.5. [Mobile] [Desktop] [573] Requirement: The enrolled user shall be able to post content. | Completed |             |
| 6.6. [Mobile] [Desktop] [574] Requirement: The user shall see the post label and tag. | Completed |             |

---

### 7. Community Creation:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 7.1. Requirement[Mobile] [Desktop] [573]: A user shall create a community with the following information: community name, short description, community picture, rules, creation date. | Completed |             |
| 7.2. Requirement[Mobile] [Desktop] [573]: A community creator shall create custom community rules. | Completed |             |
| 7.3. Requirement[Mobile] [Desktop] [573]: A community creator shall create post templates with mandatory and non-mandatory fields. | Completed |             |
| 7.4. Requirement[Mobile] [Desktop] [573]: The user shall be able to accept/decline invitations. | Completed |             |
| 7.5. Requirement[Mobile] [Desktop] [573]: The community must have either public or private. | Completed |             |
| 7.6. Requirement[Mobile] [Desktop] [573]: Private communities shall display title, description. | Completed |             |
| 7.7. Requirement[Mobile] [Desktop] [574]: The system shall allow the community creator to set initial community tags or categories for better discoverability. | Completed |             |
| 7.8. Requirement[Mobile] [Desktop] [573]: The user shall be able to create a community without creating a post template. The post template creation process shall be optional. | Completed |             |
| 7.9. Requirement[Mobile] [Desktop] [573]: If a user starts to create a post template and decides to cancel, they shall be able to discard the template and navigate back to the Create Community page without saving any changes. | Completed |             |
| 7.10. Requirement[Mobile] [Desktop] [573]: The community creator shall select a label and tag related to that label. | Completed |             |

---


### 8. Community Management:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 8.1. [Desktop][Mobile][574] Requirement: The community creator shall delegate the creator role to another user. | Completed |             |
| 8.2. [Desktop][Mobile][574] Requirement: The community creator shall select moderators. | Completed |             |
| 8.3. [Desktop][Mobile][574] Requirement: The community creator and moderators shall accept invitations. | Completed |             |
| 8.4. [Desktop][Mobile][574] Requirement: The community creator and moderators shall invite other users. | Completed |             |
| 8.5. [Desktop][Mobile][574] Requirement: The community creator shall assign a topic to the community. | Completed |             |
| 8.6. [Desktop][Mobile][574] Requirement: The community creator shall remove a user. | Completed |             |
| 8.7. [Desktop][Mobile][574] Requirement: The moderator shall remove a user. | Completed |             |

---

### 9. Following People:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 9.1. Requirement: [Desktop][Mobile][573] The user shall follow other users. | Completed |             |
| 9.2. Requirement: [Desktop][Mobile][574] The user shall be able to view a list of users they are following and followers. | Completed |             |
| 9.3. Requirement: [Desktop][Mobile][574] The user shall be able to unfollow users they no longer want to follow. | Completed |  It was working last deployment. Not working after the final deployment           |
| 9.4. Requirement: [Desktop][Mobile][574] The user shall be able to follow other users on the platform. | Completed |             |

---

### 10. Enrollment and Leaving Communities:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 10.1. [Desktop][Mobile][573] Requirement: A user shall enroll in a public community. | Completed |             |
| 10.2. [Desktop][Mobile][573] Requirement: A user shall see the custom rules of a community. | Completed |             |
| 10.3. [Desktop][Mobile][573] Requirement: A user shall see activities when he/she is enrolled in a community. | Completed |             |
| 10.4. [Desktop][Mobile][573] Requirement: A user shall quit a community. | Completed |             |
| 10.5. [Desktop][Mobile][573] Requirement: A user shall see activities when he/she visits a public community without enrolling. | Completed |             |
| 10.6. [Desktop][Mobile][573] Requirement: A user shall see labels and tags of communities. | Completed |             |

---

### 11. Private Communities:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 11.2. Requirement: The creator of a private community shall invite other users to private communities. | Completed |             |
| 11.3. Requirement: A user shall receive an invitation when he/she is invited into a private community. | Completed |             |
| 11.4. Requirement: A user shall have access to the private community when he/she accepts the private community invitation. | Completed |             |
| 11.5. Requirement: A user shall reject a private community invitation. | Completed |             |

---

### 12. Suggestions:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 12.1. Requirement: The system shall provide suggested people based on user participation. | Completed |             |
| 12.2. Requirement: The system shall provide suggested communities based on user participation. | Completed |             |

---

### 13. User Profiles:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 13.1. Requirement: The user shall create a profile by providing a bio, photo, birthdate, location and title. | Completed |             |
| 13.2. Requirement: The user shall edit a profile. | Completed |             |
| 13.3. Requirement: The user shall list the communities that is being enrolled. | Completed |             |
| 13.4. Requirement: The user shall list the invitations of communities that s/he is a moderator/creator. | Completed |             |

---

### 14. Recommendations:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 14.1. Requirement: [Mobile][Desktop][574] The system shall recommend communities, posts, and users to users based on their activity and preferences. | Completed |             |

---

### 15. Badges:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 15.1.1. Requirement [Desktop][Mobile][574]: The system shall provide system-wide badges that users can earn by completing actions or reaching milestones applicable across the entire platform. | Completed |             |
| 15.1.2. Requirement [Desktop][Mobile][574]: The system shall support predefined levels or tiers for system-wide badges to represent increasing levels of achievement. | Completed |             |
| 15.1.3. Requirement [Desktop][Mobile][574]: The system shall display system-wide badges on the user’s profile in a section labelled “Badges.” | Completed |             |
| 15.2.1. Requirement [Desktop][Mobile][574]: The system shall allow community admins to create and customize community-specific badges, with options to define badge name, icon, and criteria. | Completed |             |
| 15.2.2. Requirement [Desktop][Mobile][574]: The system shall allow community admins to edit or retire badges to keep badge criteria and availability up to date with community guidelines. | Completed |             |
| 15.2.3. Requirement [Desktop][Mobile][574]: Community-specific badges shall be applicable to the whole community or specific users chosen by the community admin. | Completed |             |

---

### 16. Activity Summary:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 16.1. Requirement [Desktop][Mobile][574]: While the user is offline on the system for a week or more, he/she shall see an activity summary. | Completed |             |
| 16.2. Requirement [Desktop][Mobile][574]: The user shall see the activity summary as a pop-up on the home page. | Completed |             |
| 16.3. Requirement [Desktop][Mobile][574]: The user shall see the activity summary for a timeline from his/her last login to the day he/she logged in again. | Completed |             |
| 16.4. Requirement [Desktop][Mobile][574]: The activity summary shall have the popular posts in the communities where the user is a participant. | Completed |             |
| 16.5. Requirement [Desktop][Mobile][574]: The activity summary shall have the new users in the communities where the user is a participant. | Completed |             |
| 16.6. Requirement [Desktop][Mobile][574]: The activity summary shall have the new communities that the user might be interested in based on the current recommendation system. | Completed |             |
| 16.7. Requirement [Desktop][Mobile][574]: The user shall see the activity summary on the home page. | Completed |             |

---

### 17. Abuse Report:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 17.1. [Mobile][Desktop][574] Requirement: Members of a community shall be able to report abuse. | Completed |             |
| 17.2. [Mobile][Desktop][574] Requirement: The user with an admin role shall see the complaints of abuse and misconduct reported by the members on the dashboard. | Completed |             |
| 17.3. [Mobile][Desktop][574] Requirement: The system shall notify moderators when an abuse report is filled. | Completed |             |
| 17.4. [Mobile][Desktop][574] Requirement: The user shall report abuse on posts, comments, and messages. | Completed |             |

---

### 18. GDPR Compliance:

| Requirement      | Status       | Explanation |
|-----------------------------|--------------|-------------|
| 18.1. The system shall obtain explicit consent from users for all data collection and processing activities and shall allow users to withdraw consent at any time, as required by GDPR. | Completed |             |
| 18.2. The system shall clearly inform users about the types of data collected, purposes of data processing, and user rights through a Privacy Policy accessible on all platforms, in compliance with GDPR. | Completed |             |
| 18.3. The system shall provide mechanisms for users to access, correct, and delete their personal data, in accordance with GDPR rights. | Completed |             |
| 18.4. The system shall implement data minimization by collecting only the data necessary for its intended purposes and limiting data storage duration based on a defined retention policy. | Completed |             |
   |

### System Manual

Requirements & Installation Instructions can be found here on repository README : [https://github.com/SWE-574-Group-4/Community-Management-System/blob/dev/README.md](https://github.com/SWE-574-Group-4/Community-Management-System/blob/dev/README.md)

Mobile Installation Instructions can be found here: [https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Mobile-Installation-Instructions](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Mobile-Installation-Instructions)

### Test Results
Unit Test Results can be found here: [https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Unit-Test-Results](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Unit-Test-Results)
User Test Results can be found here: **TBD ADD URL**

### Individual Contributions


### Demo Video
