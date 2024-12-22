## Member: Cemile Elif Top
### Responsibilities:
Development, Test, Pull Request Review, Requirements, Project Planning, Documentation, Bug-Fixing

### Main contributions:
**1. System-Wide Badges:** User earns badges based on their activities on the system.<br>

**The related requirements:**<br>
* The system shall provide system-wide badges that users can earn by completing actions or reaching milestones applicable across the entire platform.
* The system shall support predefined levels or tiers for system-wide badges to represent increasing levels of achievement.
* The system shall display system-wide badges on the user’s profile in a section labelled “Badges.”
* The system shall allow users to earn badges by completing actions such as posting content, receiving upvotes, or reaching milestones like anniversaries or user levels.
* The system shall provide predefined badges for system-wide achievements such as “Top Contributor,” “1-Year Member,” or “10,000 Upvotes Received.”
* The system shall display a visual representation of badges, including the badge icon and title, in the user’s profile.
* The system shall automatically update the user’s profile with the appropriate badge once a milestone or activity threshold is achieved.

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/68

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/137

**Code explanations:** <br>
In the application, there are two type of badges: system-wide and community specific. The system-wide badges are defined by the system admin and they are applicable for all the users regardless of the communities. 
There are 8 different badges and each of them has three tiers like in the figure 1.
Community Specific badges are custom badges which are defined by the community admins. Their criteria must be satisfied within the community they created. To create a community Specific Badge, badge name, badge description, badge criteria and, badge ico are selected. User can select different badge criteria.
Badges are displayed in the Community Details page under the Badges tab. Like the system-wide badges.
Community-specific badges are defined in the CommunityBadge model. Each badge has attributes like name, description, criteria, background_color, and icon. The criteria attribute is a JSON field that specifies the conditions under which the badge is awarded. Badges are assigned to users through the UserCommunityBadge model. The assign_badge class method checks if the user already has the badge before creating a new UserCommunityBadge instance. Methods in the CommunityBadge model evaluate whether a user meets the criteria for a badge.

**2.Community-Specific Badges Requirements:** Custom badges for communities.<br>
**The related requirements:**<br>
* The system shall allow community admins to create and customize community-specific badges, with options to define badge name, icon, and criteria.
* Community admins shall be able to access a badge management interface in the community settings.
* The badge management interface shall allow admins to create badges by specifying a badge name, icon, and the criteria for earning the badge (e.g., number of posts, membership duration).

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/168
https://github.com/SWE-574-Group-4/Community-Management-System/issues/69

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/tree/168-community-specific-badges

**Code explanations:**<br>
Community badges are custom badges that are defined by the community admins. Their criteria must be satisfied within the community they created. To create a community-specific badge, badge name, badge description, badge criteria, and, badge ico are selected. Badges are displayed in the Community Details page under the Badges tab. Like the system-wide badges.
Community-specific badges are defined in the CommunityBadge model. Each badge has attributes like name, description, criteria, background_color, and icon. The criteria attribute is a JSON field that specifies the conditions under which the badge is awarded. Badges are assigned to users through the UserCommunityBadge model. The assign_badge class method checks if the user already has the badge before creating a new UserCommunityBadge instance. Methods in the CommunityBadge model evaluate whether a user meets the criteria for a badge.

**3.Notifications:**  Users receive an in-app notification when they earn a new system-wide badge.<br>

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/68

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/137

**Code explanations:**<br>
In the user profile, there is a My Notification Section (please check figure 2).
In this section, the user can see the notifications received with the date. Whenever a new system-wide or community-specific badge is earned, a new notification is received. 
The Notification model is defined in the models.py file. It includes fields such as user, message, is_read, and created_at.Notifications are created using the Notification.objects.create method. For example, when a user earns a new badge, a notification is created to inform the user about this achievement. The send_in_app_notification function is used to create notifications for badge achievements. The Notifications component in the frontend handles fetching and displaying notifications.

**4.Bug Fix:**  Private communities are visible to all users:<br>
**The related requirements:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification#11-private-communities

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/36

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/119 

**Code explanations:**<br>
An extra check is added in the frontend to display the public or communities that user joined in the home screen. 

**5.Bug Fix:**  When the post is created, the fields do not have headings:<br>
**The related requirements:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification#5-content-creation

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/52

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/117

**Code explanations:**<br>
"PostTable" component is updated to display field names in the frontend.

### Documentation
* Building the Software Requirements Specification structure: https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification
* Adding new requirements for new features: https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification
* Structuring Wiki: https://github.com/SWE-574-Group-4/Community-Management-System/wiki
* Entry and exit criteria definition for task board columns: https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Column-Descriptions-of-the-Task-Board
* Mock-up screen creation (tag selection, search, activity stream, community creation): https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Mock-Ups
* User story creation: [https://github.com/SWE-574-Group-4/Community-Management-System/issues?q=​​](https://github.com/SWE-574-Group-4/Community-Management-System/issues?q=%E2%80%8B%E2%80%8B)
* Testing and bug reporting: https://github.com/SWE-574-Group-4/Community-Management-System/issues/26

### Demo (Screenshots)
Figure 1: ![image](https://github.com/user-attachments/assets/45cd3fee-4a35-464c-a272-c4fd9a311be0)
Figure 2: ![image](https://github.com/user-attachments/assets/6c57990e-fced-4605-a432-c25fa1c37df9)
**Demo Video: **https://youtu.be/ycJoXl9iIcU

### Code Review:
**AddJenkinsfile #17:**<br>
* Onur's PR
* Pull Request: https://github.com/SWE-574-Group-4/Community-Management-System/pull/17
* It is a Jenkins file to build the deployment pipeline.
* As result, deployment pipeline is built.

**Update issue templates #27:**<br>
* Burak's PR
* Pull Request: https://github.com/SWE-574-Group-4/Community-Management-System/pull/27
* It contains issue templates for task, feature, and bug reporting.
* As result, issue templates are created.

**Update issue templates #27:**<br>
* Burak's PR
* Pull Request: https://github.com/SWE-574-Group-4/Community-Management-System/pull/27
* It contains issue templates for task, feature, and bug reporting.
* As result, issue templates are created.

**Add badge; types, layout, 8 assignment logic #177:**<br>
* Burak's PR
* Pull Request: https://github.com/SWE-574-Group-4/Community-Management-System/pull/177
* It contains badge logic fixes and a beautiful representation of system-wide badges on the badges and profile page.
* As a result, system-wide badges logic is fixed, instead of tabular representation more beautiful representation is created.

**Community specific badges #188:**<br>
* Burak's PR: 
* Pull Request: https://github.com/SWE-574-Group-4/Community-Management-System/pull/188
* It contains migration correction for community-specific badges, Special badge assignments, and UI improvements.
* As a result, community-specific badges are added to the application 

**Recommendationfix #190:**<br>
* Onur's PR.
* Pull Request: https://github.com/SWE-574-Group-4/Community-Management-System/pull/190
* It contains merges to the dev branch and recommendation mechanism.
* This branch contains recommendation fixes and it is used for the deployment.

### Pull Requests (MAJOR)
https://github.com/SWE-574-Group-4/Community-Management-System/pull/137 <br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/119 <br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/117 <br>

### Table of Issues:
| Issue Title       | URL                          | Type (Created/Assigned) |
|-------------------|------------------------------|--------------|
| Earning System-Wide Badges   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/68)  | Assigned      |
| Community Specific Badges   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/168)  | Assigned     |
| Creating Community-Specific Badges   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/69)  | Assigned   |
| Private communities are visible to all users | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/36)  | Assigned     |
| When the post is created, the fields do not have headings   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/52)  | Assigned   |
| Enter and exit criteria of columns in the task board    | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/10)  | Created      |
| Wiki Page Creation  | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/11)  | Created     |
| Run Development Environment   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/15)  | Created   |
| Advanced search Mock Ups   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/22)  | Created     |
| Activity Summary Mock Ups    | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/23)  | Created   |
| Topic Selection and Topic Filtering  | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/24)  | Created      |
| User Story Creation - Fill Backlog | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/25)  | Created     |
| Email address already used error message does not display   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/26)  | Created   |
| Community Based Badges Requirements   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/32)  | Created     |
| Community Based Badges Mockups   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/33)  | Created   |
| Post and Community Tagging Requirements | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/34)  | Created      |
| Post and Community Tagging Mockups   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/35)  | Created     |
| Private communities are visible to all users   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/36)  | Created   |
| Milestone 1 Presentation | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/63)  | Created     |
| Milestone 1 Deliverable Report  | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/64)  | Created   |
| Demo Preparation  | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/65)  | Created      |
| Serving the API through SSL | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/144)  | Created     |
| Second MVP Report | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/145)  | Created   |
| Unit Testing | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/146)  | Created     |
| Notifications keep coming after the first badge is earned | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/156)  | Created   |
