This page defines the columns with their entry and exit criteria. 

# Backlog
In this column, issues are defined with descriptions and task list.
## Entry Criteria
* Items are converted to issues
* Header is defined
* Description is defined with the task list.
* Milestone is assigned.

# Ready
In this column, all necessary issue fields are filled and iteration is determined.
## Entry Criteria
* All tasks are listed.
* Priority is given.
* Iteration is assigned.
* Start date and end date are set. 
* Label(s) are assigned. If there is no suitable label, a new label is created, and the team is notified via Discord.

# In Progress
This column is used if the issue is under development.
## Entry Criteria
* Branch is created (if it has a development task)
* At least one task is in development.

# In Review
This is where test or review activity is waiting.
## Entry Criteria
* All tasks are completed.
* Pull Request is created, reviewed, approved, and merged (if it has a development task). 
* Development tests are performed and they all passed.
* Unit test result is passed. 
* Static analysis is performed and the target is hit. 

# Done
This column has completed issues.
## Entry Criteria
* Test results are passed.

