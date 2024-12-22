## Member: Rashid
### Responsibilities:
Iteration tracking, team meeting management, code reviews and development of multiple features (listed below)

### Main contributions:
**1. Community Tag Selection Feature** - The users are able to select the tags when creating the communities. <br>

**The related requirements:**<br>
* ComC.15.[Mobile] [Desktop] [574]: While the users are on the Create Community page, they shall have the option to set community tags using a tag input field.

**The related issue URLs:**<br>
* [#89](https://github.com/SWE-574-Group-4/Community-Management-System/issues/89)

**The URL to the relevant content (code):**<br>
* [#148](https://github.com/SWE-574-Group-4/Community-Management-System/pull/148)

**Code explanations:** <br>
1. Added the Many-to-Many relationship between the Tag and Community models in models.py
1.  Changed the POST request to handle the tag assignment when the community is created
1.  Added the Select component in the frontend
1.  Connected the frontend and backend with API Service

**2. Community Tag Display** - the related tags are shown to users on the Communities and Community Detail pages.

**The related requirements:**<br>
* EC.4. [Desktop][Mobile][574]: A user shall see labels and tags of public communities on the home page, activity summary, and search results.


**The related issue URLs:**<br>
* [#109](https://github.com/SWE-574-Group-4/Community-Management-System/issues/109)

**The URL to the relevant content (code):**<br>
* [#150](https://github.com/SWE-574-Group-4/Community-Management-System/pull/150)

**Code explanations:**<br>
1. Changed the **GET** request to fetch the tags assigned to the community
1. Added the **Tag** component in the client 
1. Connected the frontend and backend with API Service

**3. Important Fixes:** Updated the Community tags selection from static to using WikiData API + helped to fix the API calls

**The related requirements:**<br>
* 14.1.[Mobile][Desktop][574] Requirement: The system shall recommend communities, posts, and users to users based on their activity and preferences.

**The related issue URLs:**<br>
* [#110](https://github.com/SWE-574-Group-4/Community-Management-System/issues/110)

**The URL to the relevant content (code):**<br>
* [#189](https://github.com/SWE-574-Group-4/Community-Management-System/pull/189)

**Code explanations:**<br>
1. Changed the client API requests to the correct format. Before that, the URL was not dynamic and the recommendation system did not work when deployed

### Documentation
I was responsible for Managing meetings, iteration planning and task allocations. Here are the URLs for the meeting notes: <br>
[Presentation Reflections ‐ 21.10](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Presentation-Reflections-%E2%80%90-21.10) <br> [Meeting Notes ‐ 19.10](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-19.10) <br> [Meeting Notes ‐ 15.10](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-15.10) <br> 
[Meeting Notes ‐ 14.10 (in‐class)](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-14.10-(in%E2%80%90class)) <br> 
[Meeting Notes ‐ 12.10](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-12.10) <br> 
[Meeting Notes ‐ 08.10 and Bug List](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-08.10) <br> 
[Meeting Notes ‐ 05.10](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-05.10) <br> 
[Meeting Notes ‐ 01.10](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-01.10) <br> 
[Meeting Notes - 28.09](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-28.09) <br> 
[Meeting Notes - 24.09](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-24.09) <br> 
[Meeting Notes - 23.09](https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Meeting-Notes-%E2%80%90-23.09) <br>

### Demo (Screenshots)
<img width="780" alt="image" src="https://github.com/user-attachments/assets/62604581-d790-4bfe-8726-bb8161a95d24" /><br>
Figure. Community tag selection screenshot <br>
<img width="581" alt="image" src="https://github.com/user-attachments/assets/2197ddfa-26fb-4955-babb-ac4da176b260" /><br>
Figure. Community tag view <br>

### Code Review:
Since I do not have the best code understanding in the team, mainly my responsibility was to review the codes with medium size, and testing most of the Pull-Requests locally <br>

[#184](https://github.com/SWE-574-Group-4/Community-Management-System/pull/184) - Onur's PR foor the recommendation mechanism feature. Initially, there was an issue with the API requests and the migration documents. I helped Onur with the API requests on my own branch and we merged it. <br>
[#181](https://github.com/SWE-574-Group-4/Community-Management-System/pull/181) - Irem's PR for the user-following feature. I have tested it locally and since there were no approved the merge. <br>
[#134](https://github.com/SWE-574-Group-4/Community-Management-System/pull/134) - Mehmet's PR for the Template Search. I have mentioned in the comments that a more advanced search is necessary, but we decided to approve the current version and develop it more in the following iterations. <br>
### Pull Requests
* [#148](https://github.com/SWE-574-Group-4/Community-Management-System/pull/148) - it was merged into the main branch
* [#150](https://github.com/SWE-574-Group-4/Community-Management-System/pull/150) - it was merged into a different branch and closed
* [#189](https://github.com/SWE-574-Group-4/Community-Management-System/pull/189) - it was merged into a different branch and closed
* [#130](https://github.com/SWE-574-Group-4/Community-Management-System/pull/130) - image and map bugfix

### Table of Issues:
| Issue Title       | URL                          | Type (Created/Assigned) |
|-------------------|------------------------------|--------------|
|Final Submission|[#195](https://github.com/SWE-574-Group-4/Community-Management-System/issues/195)|Created|
|The list of minor system bugs|[#159](https://github.com/SWE-574-Group-4/Community-Management-System/issues/159)|Created|
|Display Recommended Communities and Posts|[#110](https://github.com/SWE-574-Group-4/Community-Management-System/issues/110)|Created|
|Community Labels shown to public|[#109](https://github.com/SWE-574-Group-4/Community-Management-System/issues/109)| Created and Assigned|
|See your followers/followings|[#108](https://github.com/SWE-574-Group-4/Community-Management-System/issues/108)|Created|
|User following|[#107](https://github.com/SWE-574-Group-4/Community-Management-System/issues/107)| Created|
|Create the Project Roadmap|[#38](https://github.com/SWE-574-Group-4/Community-Management-System/issues/38)|Created and Assigned|
|Add a Questionnaire Mockup |[#28](https://github.com/SWE-574-Group-4/Community-Management-System/issues/28)|Created and Assigned|

### Other:
Additionally, I have developed a Frontend for the Interest Selection Form. But it is not on the latest version of the software because the user interests part was not ready when I have developed it and there was not enough time to update it
<img width="743" alt="image" src="https://github.com/user-attachments/assets/9cd39e8c-0fa6-432b-855c-6ea1770ee83b" />
