**Member**: Burak Cosar

**Responsibilities**: Development, Documentation, Mockups

**Main contributions:**

- Reporting Functionality (logic, design and backend & frontend implementation)  
- System-Wide Badges (logic, design and backend & frontend implementation)  
- Community Specific Badges (logic, design and backend & frontend implementation)  
- Badges on User Profiles (logic, design and backend & frontend implementation)  
- Enumerated Field Type (backend & frontend implementation)

**Non-code-related significant issues:**

- User Scenarios and Scenario Mock Ups  
- Final Presentation Scenario

**Pull Requests:**

- Reporting Functionality  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/141](https://github.com/SWE-574-Group-4/Community-Management-System/pull/141)  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/163](https://github.com/SWE-574-Group-4/Community-Management-System/pull/163)

- System Wide Badges  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/177](https://github.com/SWE-574-Group-4/Community-Management-System/pull/177)   
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/183](https://github.com/SWE-574-Group-4/Community-Management-System/pull/183)

- Community Specific Badges  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/188](https://github.com/SWE-574-Group-4/Community-Management-System/pull/188)

- Badges on User Profiles  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/172](https://github.com/SWE-574-Group-4/Community-Management-System/pull/172)

- Enumerated Field Type  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/180](https://github.com/SWE-574-Group-4/Community-Management-System/pull/180) 

- Terms & Conditions Page Creation  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/118](https://github.com/SWE-574-Group-4/Community-Management-System/pull/118)

- Privacy Policy Page Creation  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/125](https://github.com/SWE-574-Group-4/Community-Management-System/pull/125) 

- Other  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/27](https://github.com/SWE-574-Group-4/Community-Management-System/pull/27)  
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/66](https://github.com/SWE-574-Group-4/Community-Management-System/pull/66)   
  \- [https://github.com/SWE-574-Group-4/Community-Management-System/pull/121](https://github.com/SWE-574-Group-4/Community-Management-System/pull/121)

**Executive Summary:**

In this part, I will summarize the reason, rationale, logic and solution aspects of the work that I have contributed to the team, feature by feature.

In terms of coding, my main approach has been to understand and follow the system architecture and create a fitting solution, in terms of how the original creator, Mehmet, established backend, database, API and frontend elements. Thanks to this approach, I successfully handled multiple challenging tasks in this project.

For the explanations regarding the features, I will refer to the requirements in the SRS: [https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification)  

**Reporting functionality** (SRS, Section 17), is an important feature which requires challenges such as recording the abused content (specific post/comment), passing the “reported” and “reporter”, and a management aspect for the community managers.

For this task, I want to highlight that I handled various complexities with a single “Reports” backend model, then on the front end, provided both users and admins with usable forms and dashboards to engage with the functionality.
![Screenshot 2024-12-22 at 10 34 56](https://github.com/user-attachments/assets/6e0f1041-ed84-47ae-9011-7e386da4b1ea)


**System Wide Badges** (SRS, Section 15.1), was not initially assigned to me; however, it turned into my passion project after I took it over. Badges have always been among the emphasized requirements by the customer, and I used my imagination to perfect it, even in the early days; for reference, you can see the mockups I created in [user scenarios](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/User-Scenarios-&-Mockups-for-Communiche):![][image2]

I find it very insightful that while drawing the mockups, I developed an understanding of the logic and design of badges.

In the project, badges were originally being created by another team member. The task came out as requiring fixes: when a badge was achieved, all the other badges were also being assigned. On the other hand, there were only 5 types of badges.

I volunteered to take over and work on the badges for a fix, where I also convinced my teammates that a better design would go a long way.

Firstly, I detected the bug in the existing feature. The problem was due to looping of achievement criteria when a criterion triggered the badge assignment method. To fix this, I created 8 different types of badge assignment logic:

![][image3]

Along with this logic, I made sure that every type of content creation is only tied to its relevant badge assignment criteria. For example, a post creation task only checks for post creation-related badge assignments. This approach proved as a success; however, there was more to be done, namely the design.

The existing design of badges was a tabular format, which was getting the job done but lacking “excitement”. I insisted to my teammates that I could take this over and make a success of it. Thanks to my past experience in frontend operations, my familiarity with CSS served me well in this effort. Below is the old design of badges:![][image4]

I envisioned a grid with 3 columns, each column representing a tier; Bronze, Silver, Gold. In order to build suspense for the user, I implemented a grayscale display for the badges that were “Not Achieved”. I created 8 badge types, with a neat selection of royalty-free images. The end product was worth the effort, since the bug fix of the element of excitement was successfully done:

**![][image5]**

**Community Specific Badges** (SRS, Section 15.2) was kickstarted by another member while I was perfecting the System-Wide Badges. However; because my implementations brought System-Wide Badges to a certain level, I decided to jump in and bring Community Specific Badges to the same level. In the early days of the project, I envisioned and created the mockup of Community Specific Badge creation as below:

![][image6]  
Firstly, I adapted the existing badge assignment logic to a customized-community specific approach, then adapted the system-wide user badge view design to the community. Then, I decided that there needed to be more customization for this type of feature. My teammate already created a badge creation form; however, I envisioned that more customizability would provide better user experience. In this line of thought, I made use of a long list of emoticons as badge icons, and also background color options. These seemingly small additions made a big difference in experience, as approved by the team.

Additionally, I created the “Special Reward” which can be assigned to a user in a community, regardless of achievements. The end view of this task looks like this:

![][image7]

**Badges on User Profiles** (SRS, Section 15\) Both during and after badge-related implementations; I made sure that these achievements are visible on the user’s profile page. Importantly, I made sure that Special Rewards made the user feel like a “star”:

![][image8]

**Enumerated Field Type** is among the often mentioned requirements by the customer. In order to make this possible, I needed to make sure both template and post creation forms would work fine with the functionality. Additionally, I envisioned using Wikidata tags to base enumeration on. In the backend logic, I used 2 API connections to Wikidata; one for fetching entities for keywords, so that the community admin can select an existing entity relevant to the keyword for enumeration, the other is to populate enumerated field options based on the selected keyword entity. The first one is a straightforward keyword search in Wikidata  
![][image9]

In the second part, I send a SparQL query to the Wikidata (which is made to a different endpoint: [https://query.wikidata.org/sparql](https://query.wikidata.org/sparql)) to populate the label fields of subclasses of the selected entity:  
![][image10]

For example, if “house cat” is selected (Q146), then enumerated field options would be limited to types of house cats:

![][image11]