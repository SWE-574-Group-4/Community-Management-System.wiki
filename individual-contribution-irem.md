## Member: İrem
### Responsibilities:
Development, User Acceptance Testing, Bug Fixing, Mock ups, Documentation, Bug issue creation & validation, Bug reporting

### Main contributions:
* [Community rules](https://github.com/SWE-574-Group-4/Community-Management-System/issues/176)
* [User Following](https://github.com/SWE-574-Group-4/Community-Management-System/issues/107)
* [User search does not work](https://github.com/SWE-574-Group-4/Community-Management-System/issues/58)
* [Remove Post page is displayed empty](https://github.com/SWE-574-Group-4/Community-Management-System/issues/61)

### Non-code-related significant issues:
* User acceptance test case creation and run with deployed system
* Bug reporting of final system
* Requirements creation (https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification)
* Creation of Abuse Report mockup
* Creating issues with acceptance criteria after finding bugs as a team.
* Creation of labels 

### User Following/Unfollowing Mechanism
Description: Users should be able to follow other users on the platform.
**The related requirements:**<br>
* High-Level Requirements:
* 9.1: The user shall follow other users. (Status: Completed)
* 9.2: The user shall be able to view a list of users they are following and followers. (Status: Completed)
* Explanation: It was working during the last deployment but stopped functioning after the final deployment.
* 9.3: The user shall be able to unfollow users they no longer want to follow. (Status: Completed)
* 9.4: The user shall be able to follow other users on the platform. (Status: Completed)
* Detailed Requirements for Following People (FP):
* FP.1.1: While the user is viewing a community post, they shall click on the username to navigate to the user profile page. (Status: Completed)
* FP.1.2: While the user is viewing a comment under a post, they shall click on the username in the comment to navigate to the user profile page. (Status: Completed)
* FP.1.3: While the user is viewing the search results, they shall click on the username in the result to navigate to the user profile page. (Status: Completed)
* FP.1.4: While the user is viewing another user's profile page, they shall click on the "Follow" button to follow that user. (Status: Completed)
* FP.1.5: While the user is viewing another user's profile page, the system shall change the "Follow" button to "Following" when the user successfully follows that profile. (Status: Completed)
* FP.1.6: While the user is viewing another user's profile page, if the profile is private, the system shall display a "Request Sent" message after the user clicks the follow button, and they shall not see the "Following" status until the request is approved. (Status: Not Completed)
* Explanation: Private profile functionality is not implemented.
* FP.1.7: While the user is viewing their profile page, they shall be able to click on a "Following" tab to see a list of users they are following. (Status: Not Completed)
* FP.1.8: While the user is viewing their profile page, they shall be able to click on a "Followers" tab to see a list of users who are following them. (Status: Not Completed)
* FP.1.9: While the user is viewing another user's profile page, they shall click on the "Unfollow" button to unfollow that user. (Status: Completed)
* FP.1.10: While the user is viewing another user's profile page, the system shall change the "Following" button to "Follow" when the user successfully unfollows that profile. (Status: Completed)

**The related issue URLs:**<br>
* [User Following](https://github.com/SWE-574-Group-4/Community-Management-System/issues/107)

**The URL to the relevant content (code):**<br>
* [PR #195](https://github.com/SWE-574-Group-4/Community-Management-System/issues/195)
* [Add is_followed field to UserResponseType and ProfileType](https://github.com/SWE-574-Group-4/Community-Management-System/pull/138)
* [Add followers and followings functionality with UI components #175](https://github.com/SWE-574-Group-4/Community-Management-System/pull/175)

**Code explanations:** <br>
* Issue description: The user following/unfollowing system in this project helps users easily manage their social connections. Users can follow or unfollow others and see lists of their followers and followings.
* Backend system: The backend, built with Django REST Framework, provides APIs to handle follow actions, check follow status, and retrieve follower and following lists. It uses models and serializers to organize the data. 

*Frontend System: The frontend, made with React and TypeScript, includes a FollowButton component that updates dynamically and shows error messages if something goes wrong.
Click username to reach follow button.
![Screenshot 2024-12-22 at 20 29 12](https://github.com/user-attachments/assets/e5e09cb4-8bc8-461c-a2b8-fc24c43b3e25)
 Click follow button to follow user
![Screenshot 2024-12-22 at 20 29 39](https://github.com/user-attachments/assets/cfe8c2f9-fc8e-49dc-a0b3-2b525bd8ce2f)
Click unfollow button to unfollow user
![Screenshot 2024-12-22 at 20 30 49](https://github.com/user-attachments/assets/1c781090-eed3-4c11-b584-d2c2f3cb6972)
Go to my following section from profile page by clicking from right top corner
![Screenshot 2024-12-22 at 20 31 40](https://github.com/user-attachments/assets/332e656b-79bb-46a3-b9a6-31f5f5218ce6)
My following list.
![Screenshot 2024-12-22 at 20 32 28](https://github.com/user-attachments/assets/023b2fcb-67b8-44cb-bf76-a3d249ba21f7)
You see My following list from settings bu clicking the related tab
![Screenshot 2024-12-22 at 20 34 09](https://github.com/user-attachments/assets/7fe0959c-76d4-4d2e-9b99-c96ef627f80f)
I have created Followers section as well work as following system.
![Screenshot 2024-12-22 at 20 37 15](https://github.com/user-attachments/assets/c4a3e272-84e0-4be2-acdd-98d78d29ede9)


**2. Community rules:** Community rule feature is necessary before creating a community for a safe community. It is created and edited by community owner/moderator <br>
**The related requirements:**<br>
* 7.2. Requirement[Mobile] [Desktop] [573]: A community creator shall create custom community rules. Completed
* ComC.10.[Mobile] [Desktop] [573]: While the users are on the Create Community page, they shall enter the community rules into the community rules text field by using English letters and numbers.
* ComC.11.[Mobile] [Desktop] [573]: While the users are on the Create Community page If they enter a text that has anything else than English letters or numbers in the community rules field, the save button shall remain unclickable and greyed out. NotCompleted
* ComC.12.[Mobile] [Desktop] [573]: While the users are on the Create Community page, they shall click on the save button to save that template after they define at least one template and community rules. HalfCompleted (Community rules part is completed.)
* ComC.14.[Mobile] [Desktop] [573]: While the users are on the Create Community page If they do not define at least one template and community rules, the save button shall remain unclickable and greyed out. NotCompleted

**The related issue URLs:**<br>
* [Community rules](https://github.com/SWE-574-Group-4/Community-Management-System/issues/176)
**The URL to the relevant content (code):**<br>
* [176 add community description and rules field #181](https://github.com/SWE-574-Group-4/Community-Management-System/pull/181)

**Code explanations:**<br>
he Rules feature in this React project shows community rules in a simple and clear way. It gets the rules from the backend and displays them in a nice card format. It uses React tools like useState to store the rules and useEffect to fetch the latest rules when needed.
In backend, I needed to change model file by adding rule section, because the backend database must store the rules for each community. Also, I added rule in serializer too. Adding the rule in the serializer was necessary to convert the rule data from the database into a format that the API can send to the frontend.

### Demo 
Create rules while creating community
(Sc
![Screenshot 2024-12-22 at 20 44 36](https://github.com/user-attachments/assets/a6f5f041-ed51-4606-ab5c-0208d241b2a0)
reenshots)
Rules is seen in community box in the feed and also details tab in community page.
![Screenshot 2024-12-22 
![Screenshot 2024-12-22 at 20 46 17](https://github.com/user-attachments/assets/52cb526c-9340-46a1-9b5a-92e184cbcbce)
at 20 45 51](https://github.com/user-attachments/assets/b9d469f7-bfb4-443f-9df9-0add902e58a9)

Rules can be seen from Rules tab as well:
![Screenshot 2024-12-22 at 20 47 15](https://github.com/user-attachments/assets/d7be6ab4-3afc-4f14-8d00-cd65723e1baf)


### Pull Requests (MAJOR)
* [176 add community description and rules field #181](https://github.com/SWE-574-Group-4/Community-Management-System/pull/181)
* [Add is_followed field to UserResponseType and ProfileType](https://github.com/SWE-574-Group-4/Community-Management-System/pull/138)
* [Add followers and followings functionality with UI components #175](https://github.com/SWE-574-Group-4/Community-Management-System/pull/175)
* [User search does not work](https://github.com/SWE-574-Group-4/Community-Management-System/pull/128)
* [Remove page on navbar](https://github.com/SWE-574-Group-4/Community-Management-System/pull/123)

### Table of Issues:
| Issue Title       | URL                          | Type (Created/Assigned) |
|-------------------|------------------------------|--------------|
| Community rules | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/176 )  | Created & Assigned      |
| User Following  | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/107 )  | Created & Assigned      |
| User search does not work   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/58 )  | Created & Assigned    |
| Remove Post page is displayed empty | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/61 )  | Created & Assigned    |
| User Acceptance Test Case Creation | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/192)  | Created & Assigned    |

### Other:
* I performed User Acceptance test: [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/192)
* I created requirements of the system.
* I created mockups screen of Abuse Reporting
* I reported bug with issues
* I created issues for bugs that team is found from the last years' app