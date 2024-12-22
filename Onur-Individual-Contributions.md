## Member: Onur Altınkurt
### Responsibilities: DevOps, Development

### Main contributions:
**1. DevOps:**<br> My contributions to the DevOps processes focused on establishing a reliable and scalable deployment pipeline. I set up two Amazon EC2 instances: one for hosting applications (backend, frontend, and MySQL) and another for Jenkins, ensuring efficient CI/CD operations. Given the resource requirements of npm and Jenkins, I opted for non-free-tier instances to avoid performance limitations. Pipelines automate pulling the code from GitHub, building Docker images, pushing them to Amazon ECR and deploying containers to the application server. <br>
I designed two Jenkins pipelines; one for backend and one for frontend deployment.
Pipelines include 4 stages, they automate pulling the code from GitHub, building Docker images, pushing them to Amazon ECR and deploying containers to the application server.<br>
I used Amazon ECR to maintain version control of Docker images, enabling quick rollbacks to previous versions also ensured a robust deployment process by separating application hosting and CI/CD operations across dedicated EC2 instances.

**The related requirements:**<br>
* No requirements specified for DevOps.

**The related issue URLs:**<br>
* [Set up CI/CD pipeline](https://github.com/SWE-574-Group-4/Community-Management-System/issues/8)

**The URL to the relevant content (code):**<br>
* [Jenkins Pipelines](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Jenkins-Pipelines)
* [Dockerfiles](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Dockerfiles)

**2. Post Tag:**<br>
Post tags in Communiche are a key feature I contributed to by integrating a dynamic tagging system with Wikidata. This effort involved designing and implementing a mechanism for users to search and select meaningful tags for posts. Post tag mechanism also played a critical role in the platform’s personalized recommendation system.


**The related requirements:**<br>
* 5.8. [Mobile] [Desktop] [574]Requirement: The user shall select a label and a tag for each post they create. 

**The related issue URLs:**<br>
* [Selecting a Tag for Each Post](https://github.com/SWE-574-Group-4/Community-Management-System/issues/80)

**The URL to the relevant content (code):**<br>
* [Add post tags](https://github.com/SWE-574-Group-4/Community-Management-System/pull/140)
* [Recommendationfix](https://github.com/SWE-574-Group-4/Community-Management-System/pull/190)

**3. Interest Selection:**<br> I implemented the interest selection feature for the project, integrating a dynamic system that allows users to search and choose interests using Wikidata. This ensures that interest tags are not only relevant but also tied to real-world entities, improving the accuracy and usability of recommendations. <br>


**The related requirements:**<br>
* 1.5.[Mobile] [Desktop] [574] Requirement: The user shall be able to select topics of his/her interests

**The related issue URLs:**<br>
* [Interests Selection on Sign-Up](https://github.com/SWE-574-Group-4/Community-Management-System/issues/72)

**The URL to the relevant content (code):**<br>
* [Add recommendation mechanism&interest selection](https://github.com/SWE-574-Group-4/Community-Management-System/pull/184)
* [Recommendationfix](https://github.com/SWE-574-Group-4/Community-Management-System/pull/190)


**4. Recommendation:**<br> I developed the recommendation mechanism for the project. The system dynamically compares the tags and related entities associated with posts and communities against the user-selected interests to generate personalized recommendations. This approach ensures that the suggestions are not only accurate but also contextually relevant to each user's preferences.

The mechanism uses Wikidata's structured relationships to enhance recommendation accuracy by linking user-selected interests to related entities. For instance, if a user selects an interest like "Artificial Intelligence," the system also considers related tags, such as "Machine Learning" or "Deep Learning," when scoring posts and communities. This ensures that recommendations go beyond direct matches, exploring semantically connected topics to improve user discovery.

The system is designed to be adaptive, updating recommendations in real time as users refine their interests or as new posts and communities are added. This dynamic functionality ensures that the recommendations remain up-to-date and personalized, maintaining high engagement levels. <br>


**The related requirements:**<br>
* 14.1.[Mobile][Desktop][574] Requirement: The system shall recommend communities, posts, and users to users based on their activity and preferences.

**The related issue URLs:**<br>
* [Display Recommended Communities and Posts](https://github.com/SWE-574-Group-4/Community-Management-System/issues/110)

**The URL to the relevant content (code):**<br>
* [Recommendationfix](https://github.com/SWE-574-Group-4/Community-Management-System/pull/190)


### Documentation
### Demo (Screenshots)
<img width="468" alt="image" src="https://github.com/user-attachments/assets/47e972e3-ab89-4ec2-8fa8-b603c0a1db5f" /> <br>
<img width="283" alt="image" src="https://github.com/user-attachments/assets/a1156e04-9f42-419e-ab39-413d8f849f92" /><br>
![image](https://github.com/user-attachments/assets/b1e8fdfe-cd0f-4f92-83fe-c3e76922fca9)<br>
[CI/CD Demo Video](https://drive.google.com/file/d/1ufl5bOSXhvufFsG9TA0CBJNPzvb8rRYY/view?usp=drive_link)



### Code Review:
**Clearly answer the following questions by specifying:**<br>
* – Whose code you reviewed by indicating the name of your team member and the code you reviewed. Provide the relevant pull request, code review, and conversation.
* – https://github.com/SWE-574-Group-4/Community-Management-System/pull/155 (Mehmet Eyüpoğlu)
* – https://github.com/SWE-574-Group-4/Community-Management-System/pull/154 (Mehmet Eyüpoğlu)
* – https://github.com/SWE-574-Group-4/Community-Management-System/pull/142 (Mehmet Eyüpoğlu)
* – https://github.com/SWE-574-Group-4/Community-Management-System/pull/140 (Mehmet Eyüpoğlu)
* – https://github.com/SWE-574-Group-4/Community-Management-System/pull/122 (Mehmet Eyüpoğlu)
* – https://github.com/SWE-574-Group-4/Community-Management-System/pull/97 (Mehmet Eyüpoğlu)
* – https://github.com/SWE-574-Group-4/Community-Management-System/pull/92 (Mehmet Eyüpoğlu)
* – https://github.com/SWE-574-Group-4/Community-Management-System/pull/81 (Mehmet Eyüpoğlu)
<br>I reviewed infrastructure related pull requests. 


### Pull Requests (MAJOR)
…
* [Add post tags](https://github.com/SWE-574-Group-4/Community-Management-System/pull/140)
* [Add recommendation mechanism&interest selection](https://github.com/SWE-574-Group-4/Community-Management-System/pull/184)
* [Recommendationfix](https://github.com/SWE-574-Group-4/Community-Management-System/pull/190)

### Table of Issues:
| Issue Title                                   | URL                                                                 | Type       |
|----------------------------------------------|---------------------------------------------------------------------|------------|
| Milestone 1 Deliverable Report               | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/64)  | Assigned   |
| Demo Preparation                             | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/65)  | Assigned   |
| Issue Templates                              | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/3)   | Assigned   |
| Set up CI/CD pipeline                        | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/8)   | Assigned   |
| Run Development Environment                  | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/15)  | Assigned   |
| Serving the API through SSL                  | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/144) | Assigned   |
| Selecting a Tag for Each Post                | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/80)  | Assigned   |
| Interests Selection on Sign-Up               | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/72)  | Assigned   |
| Display Recommended Communities and Posts    | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/110) | Assigned   |

### Other:
_Describe any other work you performed (if applicable)._

