## Member: Atakan Özgüner
### Responsibilities:
Development, Requirements, SRS, Documentation, Bug-Fixing, Tests

### Main contributions:
**1. Creating Brancing Strategy - Commit Strategy - Repository organziation. Clarify code documentation.**<br>

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/13

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Git-Workflows-and-Best-Practices

**Code explanations:** <br>
Branching strategies and commit rules are explained in terms of best practises for the group to follow as much as possible in order to create an organized code documentation.

**2.Bugfix - Remove DOB field as it was not updated on change:**<br>
**The related requirements:**<br>
* 1.4.[Mobile] [Desktop] [573] Requirement: The new user shall be able to enter other optional information like age, gender, country, email, phone, short bio.

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/44

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/129

**Code explanations:**<br>
As date of birth fields were not updated correctly, creating bugfix stories and we have decided to omit that field and adjust database tables and frontend accordingly. I have made necessary changes and created PR along with 2 other issues for this.

**Forgot Password mechanism is not working**  .<br>

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/59

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/129

**Code explanations:**<br>
We had HTTP 404 Error on forgot password mechanism, a known remaining bug that we decided the feature hada  low priority, I have made necessary updates to remove the field and change the frontend content accordingly.

**4.Bug Fix: Remove Date of Birth Field Format on Sign-up**   <br>
**The related requirements:**<br>
* 1.4.[Mobile] [Desktop] [573] Requirement: The new user shall be able to enter other optional information like age, gender, country, email, phone, short bio.

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/98

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/129

**Code explanations:**<br>
Like the profile field, DoB field in the registration was creating similar issues and it is removed together.

**5.Organize SRS Document:** <br>

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/99

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification

**Code explanations:**<br>
I have organized the SRS document, created related wiki pages for it and completed documentation.

**5. Second MVP Report** <br>

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/145

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Milestone-2-Report-Preparation-%E2%80%90-Review

**Code explanations:**<br>
I have created the second MVP Report, requested individual contributions and finalized and pushed the changes.

**5.Backend Unit Testing** <br>

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/146

**The URL to the relevant content (code):**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/160
https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Unit-Test-Results

**Code explanations:**<br>
I have created testing suite for *all* backend API endpoints, created tests folder under backend, written each endpoint their respective tests, created Mock data for seamless integration and testing backend as it is, without database connection required. Utilized pytest for testing and mocking. Utilized pytest-cov for coverage reports. Created test reports and coverage reports.

**5.Geolocation Bugfix** <br>

**The related issue URLs:**<br>
https://github.com/SWE-574-Group-4/Community-Management-System/issues/170

**Code explanations:**<br>
After demonstration we have realized that geolocation fails, either because of API key or because of API integration from our backend. As I was working on this bugfix issue, I couldn't healthily reproduce the error, and for the case it will not be fixed on the deployment, I rather created a second solution that utilizes a free API, OpenStreetMaps, for geolocation field interactions. Later it was discovered that minor updates and creating a new API key has resolved the problem so no PR was created for this issue.

### Documentation
* Git Workflows & Best Practices : https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Git-Workflows-and-Best-Practices
* SRS Organziation: https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Software-Requirements-Specification
* Unit Test Results Reports : https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Unit-Test-Results
* Milestone 2 Report Preparation: https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Milestone-2-Report-Preparation-%E2%80%90-Review
* Final Project Report Preparation: https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Final-Project-Report-%E2%80%90-workspace

### Demo: 

Unit Test and test results have been the biggest issue that I've worked on for this project, creating unit tests for each endpoint that has a span of  around 1k+ lines of codes of test, mock data generation, with arrange - act - assert pattern and creating reports and coverage reports as output is the scope of this issue. For this issue I don't know if any screenshot will be meaningful, but I can include the link to the related wiki page's content here: https://github.com/SWE-574-Group-4/Community-Management-System/wiki/Unit-Test-Results


### Pull Requests (MAJOR)

https://github.com/SWE-574-Group-4/Community-Management-System/pull/129 <br>
https://github.com/SWE-574-Group-4/Community-Management-System/pull/160 <br>


### Table of Issues:
| Issue Title       | URL                          | Type (Created/Assigned) |
|-------------------|------------------------------|--------------|
| Fix & Improve Geolocation Functionality   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/170)  | Assigned      |
| List of Minor System Bugs   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/159)  | Assigned     |
| Unit Testing   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/146)  | Assigned   |
| Second MVP Report | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/145)  | Assigned     |
| Organize SRS Document   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/99)  | Assigned   |
| Remove DOB From Sign-up    | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/98)  | Assigned|
| Advanced Search w/ Specific Fields  | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/77)  | Assigned|
| Forgot Password Mechanism Bugfix   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/59)  | Assigned|
| DOB Does not Update - Bugfix   | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/44)  | Assigned|
| Define Branching Strategy    | [Link](https://github.com/SWE-574-Group-4/Community-Management-System/issues/13)  | Assigned   |
