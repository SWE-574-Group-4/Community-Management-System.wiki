# SWE 574 - Customer Milestone 2
## Milestone 2: Additional Features
### Group-4 Members:
1. ATAKAN ÖZGÜNER	
1. BURAK COŞAR
1. CEMİLE ELİF TOP
1. SEHER İREM KURT
1. MEHMET EYÜPOĞLU
1. ONUR ALTINKURT	
1. RASHID GAITOV


## Milestone Review
### Deliverables
1. Finalization of Bug Fixes from the Milestone 1
2. Recommendations
3. User Interactions
     - Comments
    - Likes
    - Abuse Reports
4. Badge System
5. Search System
6. Testing

### 1: Finalization of Bug Fixes from the Milestone 1
 - Status: Completed
 - In this milestone, we have prioritized to finalize and close the unfinished bugs that were already reported during Milestone 1. After milestone planning the remaining issues regarding bugs are worked and completed.

### 2: Recommendations
 - Status: In Progress
 - In this milestone, we have started to implement a recommendation system, that shall help new-users to adapt to existing communities and all users to find the communities that align with their interests accordingly. Recommendations are not finalized in this milestone, but the roadmap and planning for the recommendation requirements are completed, and the implementation is a work in progress. In the final iteration recommendation system and displaying recommended communities and Home-Page recommendations are going to be implemented, tested and finalized.

### 3: User Interactions ( Comments / Likes / Abuse Reports )
 - Status: Completed
 - We have aimed to improve User Interactions, and add new feature Abuse Reports in this milestone. Some known bugs for comment functionality and likes are fixed. New feature abuse reporting is planned and implemented. Members can now create abuse reports to be reviewed by moderators.

### 4: Badge System
 - Status: Completed
 - In this milestone we have introduced a new feature, badge system. Users can acquire badges through different ways such as likes, posts or being a member to a community for certain amount of time. All the requirements for badge system are implemented and completed, and according to the demo review several new system wide badges will be introduced in the final milestone.

### 5: Search System
 - Status: In Progress
 - We have introduced a basic & advanced search system in this milestone:
   - Basic search that consists of searching through posts, communities, and users.
   - Advanced search that includes using specific fields and templates to refine search results.
 - Within our backlog and requirements this deliverable was marked as completed, but according to the comments & feedback that we have recieved during second demo presentation, we are going to refine and enhance the Search System.

### 6: Testing

1. **Unit Testing:**
   - All major API endpoints have been tested individually, covering a range of scenarios such as valid inputs, edge cases, and error handling. 

2. **Integration Testing:**
   - We have performed integration testing on multiple endpoints to ensure that they interact correctly, such as:
     - **User and Community Integration**
     - **Post and Comment Integration** 
     - **Search Functionality Integration** 

3. **Mock Data:**
   - Mock users, communities, posts, and templates were created within each test to ensure that tests run in isolation and do not depend on actual database data.
   - Mocking of database entries was used for all CRUD operations, user role management, and community interactions.

4. **Error Handling and Edge Cases:**
   - Tests cover edge cases and error scenarios such as invalid user IDs, missing data, or unauthorized actions (e.g., accessing a community the user is not a member of).
   - Tests assert that appropriate error responses are returned (e.g., HTTP 400 or HTTP 404).

6. **Future Work:**
   - More tests will be introduced as we continue implementing new features.
   - Automated Testing will be integrated to CI/CD Pipeline.
   
5. **Coverage Reporting:**
   - A code coverage tool (`pytest-cov`) has been integrated into the testing framework. Coverage reports are generated to highlight which parts of the code are well-covered by tests and which parts need more attention.
   - An example of current coverage report can be seen as following:

## **Code Coverage Report**

```txt
Name                                                                                          Stmts   Miss  Cover
---------------------------------------------------------------------------------------------------------------------------
communiche/__init__.py                                                                            0      0   100%
communiche/asgi.py                                                                                4      4     0%
communiche/constants.py                                                                           1      0   100%
communiche/migrations/0001_initial.py                                                             5      0   100%
communiche/migrations/0002_community_owner_alter_community_created_at_and_more.py                 5      0   100%
communiche/migrations/0003_rename_ispublic_community_is_public_and_more.py                        4      0   100%
communiche/migrations/0004_alter_user_password.py                                                 4      0   100%
communiche/migrations/0005_remove_community_owner_community_owner_id_and_more.py                  5      0   100%
communiche/migrations/0006_rename_owner_id_community_owner.py                                     4      0   100%
communiche/migrations/0007_alter_community_created_at_and_more.py                                 4      0   100%
communiche/migrations/0008_alter_community_owner.py                                               5      0   100%
communiche/migrations/0009_template.py                                                            4      0   100%
communiche/migrations/0010_datafield.py                                                           4      0   100%
communiche/migrations/0011_rename_datafield_datafields.py                                         4      0   100%
communiche/migrations/0012_datafields_template_template_community.py                              5      0   100%
communiche/migrations/0013_auto_20240406_1239.py                                                 13      0   100%
communiche/migrations/0014_alter_datafields_data_type.py                                          4      0   100%
communiche/migrations/0015_remove_datafields_template_remove_template_community_and_more.py       5      0   100%
communiche/migrations/0016_auto_20240410_0528.py                                                  7      0   100%
communiche/migrations/0017_template_field_label.py                                                4      0   100%
communiche/migrations/0018_remove_template_field_remove_template_field_label_and_more.py          4      0   100%
communiche/migrations/0019_auto_20240412_0839.py                                                  7      0   100%
communiche/migrations/0020_communitytemplates.py                                                  5      0   100%
communiche/migrations/0021_auto_20240414_1636.py                                                  5      0   100%
communiche/migrations/0022_templatecommunity.py                                                   5      0   100%
communiche/migrations/0023_communityuser.py                                                       5      0   100%
communiche/migrations/0024_community_members.py                                                   4      0   100%
communiche/migrations/0025_joinrequest.py                                                         5      0   100%
communiche/migrations/0026_communityuser_role.py                                                  4      0   100%
communiche/migrations/0027_joinrequest_status.py                                                  4      0   100%
communiche/migrations/0028_joinrequest_updated_at.py                                              4      0   100%
communiche/migrations/0029_auto_20240428_1017.py                                                  5      0   100%
communiche/migrations/0030_posts_likes.py                                                         4      0   100%
communiche/migrations/0031_invitation.py                                                          5      0   100%
communiche/migrations/0032_pcomment.py                                                            5      0   100%
communiche/migrations/0033_alter_pcomment_content.py                                              4      0   100%
communiche/migrations/0034_remove_posts_comments.py                                               4      0   100%
communiche/migrations/0035_alter_posts_content.py                                                 4      0   100%
communiche/migrations/0036_report.py                                                              5      0   100%
communiche/migrations/0037_alter_report_user.py                                                   5      0   100%
communiche/migrations/0038_remove_report_reported_user.py                                         4      0   100%
communiche/migrations/0039_report_status.py                                                       4      0   100%
communiche/migrations/__init__.py                                                                 0      0   100%
communiche/models.py                                                                             90      1    99%
communiche/serializers.py                                                                       105     10    90%
communiche/settings.py                                                                           23      0   100%
communiche/settings_test.py                                                                       2      0   100%
communiche/test_serializers.py                                                                   73     73     0%
communiche/tests/test_views.py                                                                  512      0   100%
communiche/urls.py                                                                                4      0   100%
communiche/views.py                                                                             612    173    72%
communiche/wsgi.py                                                                                5      5     0%
---------------------------------------------------------------------------------------------------------------------------
TOTAL                                                                                          1618    266    84%

```



   

## Planning and Team Process

The roadmap is also available in Wiki: [Project Development Roadmap](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Project-Roadmap).
### Week 2 - Initial Setup and Requirements Gathering
- [x] Repository created and shared
- [x] Wiki section structured
- [x]  Wiki pages for Meeting Notes, Project Management, SRS, Mockups created
- [x]  The project is run locally
- [x]  The work is distributed
- [x]  Weekly meetings planned
- [x]  Work organization and templates (PR, Issues, Project Task board)
- [x]  Milestones created
### Week 4 Submission - Project Infrastructure
- [x] SRS Updated
- [x] Mockups Updated
- [x] CI/CD pipeline set-up
- [x] The roadmap is ready
- [x] Issues created for existing bugs
- [x] The Main Functionality is decided and the tasks are distributed among the team (backlog)
- [x] To check if all issues/PRs are in the correct format
- [x] The presentation materials are ready
- [x] Cleanup Wiki (remove unnecessary pages/headings)
### Week 6 - Main Functionality
- [X] All existing high-priority bugs are resolved
- [X] Advanced search fully implemented
- [X] The features are tested
### Week 8 - Secondary Features
- [X] Recommendation Mechanism with tags and labels.
- [X] Badge system for default badges
- [X] User Interactions (comments/likes/abuse reports)
- [X] The features are tested
### Week 9 Submission - MVP
- [X] Manual Integration and System testing
- [X] Bug-fix for the existing bugs
- [X] Custom badges
- [ ] Activity Stream
### Week 11 - Final Touches
- [ ] Manual Integration and System testing
- [ ] Bug-fix for high-priority bugs
- [ ] All the Professor's requirements are satisfied
- [ ] The report is ready
### Week 12 Submission - Final
- [ ] Release
- [ ] Video demonstration
- [ ] Submit the project and additional files

### Weekly Meeting Schedule
**Tuesday:** &nbsp;&nbsp;10pm - &nbsp;Online&nbsp;&nbsp; **MUST** <br>
**Saturday:** &nbsp;12pm - &nbsp;Online&nbsp;&nbsp; **MUST** <br>
**Monday:** &nbsp;&nbsp;&nbsp;9pm &nbsp;- &nbsp;&nbsp;F2F&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **OPTIONAL** <br>

We have continued meeting 3 times a week during this milestone. We use this report template to take notes in meetings: [Weekly Meeting Template](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Weekly-Meeting-Template). All the meeting notes can be found in the Wiki: 


 ### Weekly reports and any additional meeting notes - Milestone 2
[Meeting Notes - 26.10](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-26.10)<br>
[Meeting Notes ‐ 02.11](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-02.11)<br>
[Meeting Notes ‐ 05.11](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-05.11)<br>
[Meeting Notes ‐ 09.11](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-09.11)<br>
[Meeting Notes ‐ 16.11](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-16.11)<br>
[Meeting Notes ‐ 18.11](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-18.11-(in-class))<br>
[Meeting Notes ‐ 19.11](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-19.11)<br>
[Meeting Notes ‐ 23.11](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-23.11)<br>
[Meeting Notes ‐ 26.11](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-26.11)<br>

### Project Completion

 - Planning for the final iteration & final milestone are done, with some minor changes to the existing planning we've had. These changes include several incomplete issues and comments from second demo & review, that will be discussed in depth within the "Evaluation" chapter.
 
 - For the final iteration we aim to spend considerable amount of time using the app and making changes ( recommendation system tuning, introducing new badges etc. ) according to what a user can ask for. In short, user experience is going to be a priority for our team.

 - Also in this final iteration, we have decided to co-operate for each task more than what we have before. Our team noticed for some tasks, after planning and assignment is done, design and completion of the task is up to one or two members. For this iteration we plan to brainstorm for each task as a group as much as possible. We believe that by doing so, every member of the team will have a more refined, common vision of the final product that we work towards.
 


## Evaluation

 - During the second demo presentation, we have had some day-zero bugs (unexpected dark-light theme changes on certain pages) and some deployment problems that we are aware of, such as API Key for geolocation field's external API calls. We have taken necessary steps and planning to resolve these key points in the final iteration.
 - Additionally, feedbacks regarding user interaction, user engagement and badge system are noted, and discussed on our next meeting on Tuesday after the demonstration. First of all, we plan to improve our badge system by introducing several new badges, and a tier system within badges that require elevated goals for each tier.
 - User engagement and user experience will be our main concern through final iteration, for that we plan to co-operate more for each task to improve our decision making process, and spend more time on Communiche to reveal possible reshapes to existing issues & nice-to-have features.
 - Updates that are mentioned above are going to slightly change our existing issues, but the project plan is going to be mostly the same.

## Mobile application instructions
* Please click on this [link](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Mobile-Instructions) for a detailed instruction
 

## Individual Contributions


### MEHMET EYUPOGLU

**Review and Quality Assurance**

* Thoroughly reviewed all tasks before merging to ensure high quality standards.
* Provided constructive feedback and suggestions for improvement.

**Feature Implementation**

* Developed a template search functionality to enhance user experience.
* Created detailed mobile setup instructions to facilitate easy deployment.

**Deployment and Infrastructure**

* Successfully deployed the frontend application to production.
* Deployed the mobile app to ensure accessibility on various devices. 

