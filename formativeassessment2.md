# Formative Assessment 2 - Nov 2018

## Change Management

| Question|Awarded<br>(1-5)|
|:--|--|
|Did the team make small, frequent commits to the project SCM? Are all team members contributing to the SCM?|5|
| Did each commit have an informative log message that had a one sentence summary, explained the rationale for the change in more detail, with a reference to the relevant ticket in the issue management system?|3|
|Is the project SCM appropriately organised according to project/language conventions?  Are there non-configuration items in the repository (e.g. binaries, compiled documentation)?|4|
|Does the team have established practices for managing concurrent development and conflict resolution, such as feature branching?|5|
|Other/discretion||

### Comments   
Q1: All team members have contributed to the project and made small and frequent commits. Vishrut, however, did not have many commits as he was working on extending own neural network but he participated in other gitlab-related management issues.  
Q2: All commits have descriptive enough messages. However, the rationale is not explained in all of them and there are no references to the relevant tickets.  
Q3: There are two Python binaries in the project. Even though there is a gitignore file that contains guards against binaries and non-config items, Python binaries are not explicitly enlisted there.   
Q4: The team has set up a Contributing.md file which describes the way a member can contribute to the project effectively. There are established branching strategies, followed by all team members.  
---

## Project Planning

| Question|Awarded<br>(1-5)|
|:--|--|
|Are the details of ticket (ownership, milestones, issue type, priority etc.) complete in the issue management system?  Are there milestones for each iteration of the project with associated tickets?	|4|
|Are tickets frequently updated during the course of the iteration as tasks are completed, or mostly towards the end of the iteration? Are new tickets created as needed throughout the iteration?	|5|
|Did the team make realistic estimates of the effort required for the iteration (i.e. were all objectives achieved?)  If not, did the team actively manage the project plan and identify low priority tasks to be removed from the iteration?|4|
|Does the project have a wiki page containing key details such as a summary of the project, the locations of issue trackers and SCM systems, and team member contact details and responsibilities?|5|
|Other/discretion|

### Comments    
Q1: Priorities/labels have not been set up yet.   
Q2: Everything has been maintained properly and up-to-date.   
Q3: Issues were kept track of and closed when their purpose had been resolved. However, not all of them weere closed before the estimated due date. Milestones have also been resolved.    
Q4: The team has a wiki page describing the project, the contact details of each member and their respective responsibilities.   
---

## Quality Assurance

| Question|Awarded<br>(1-5)|
|:--|--|
|Was every commit tested in a continuous integration environment by executing an automated regression test suite? |5|
|Do the team immediately fix any broken builds report by the CI environment, or are new features added despite broken builds?|5|
|Do the team perform code reviews?  Has the team tried pair programming to actively review code?|4|
|Is the test suite effective (look for evidence from code coverage and/or mutation testing metrics)?  Does the build/test cycle execute quickly (less than 10 minutes).	|N/A|
|Other/Discretion||
|Dissertation build + CI configuration|5|

### Comments    
Q1: CI has been set up and working successfully. Every commit was tested and the suite was run.  
Q2: Every broken build was fixed right away and no features have been added in the meantime.   
Q3: The team has performed code reviews. But not pair programming as no actual development has been done yet.   
Q4: The test suite only builds and tests the dissertation as no actual development has been done yet.   
Q5: Points for building the dissertation successfully, fixing broken builds immediately and configuring the CI.
---

## Process Improvement

| Question|Awarded<br>(1-5)|
|:--|--|
|Has the team elicited and documented software process issues during a retrospective?  Did all team members contribute to the retrospective?|5|
|Have software process problems been thoroughly analysed by the team, e.g. by using a -whys or other root cause analysis technique?	|5|
|Have the team identified process improvement actions?  Have these been documented and assigned to a team member for monitoring/completion?	|5|
|Have results from previous software process improvement actions been evaluated and acted upon?	|4|
|Other/discretion||

### Comments    
Q1: They have been continuously gathering requirements and documenting their process. They have all participated during retrospectives.   
Q2: They have identified and agreed upon problems related to better issue management(to know the progress of an issue) and team meeting scheduling, but nothing software-related.   
Q3: There have been some problems related to better issue management and team meeting scheduling. Issues have been created and assigned to members. For example, better issue management can be improved by adding labels to issues.      
Q4: Other problems with issues, such as people and milestone assignment, have been resolved and now every issue is properly maintained(with the exception of time estimation).
---