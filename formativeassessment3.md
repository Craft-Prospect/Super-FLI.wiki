# Formative Assessment 3 - Dec 2018

## Change Management

| Question|Awarded<br>(1-5)|
|:--|--|
|Did the team make small, frequent commits to the project SCM? Are all team members contributing to the SCM?|5|
| Did each commit have an informative log message that had a one sentence summary, explained the rationale for the change in more detail, with a reference to the relevant ticket in the issue management system?|4|
|Is the project SCM appropriately organised according to project/language conventions?  Are there non-configuration items in the repository (e.g. binaries, compiled documentation)?|5|
|Does the team have established practices for managing concurrent development and conflict resolution, such as feature branching?|5|
|Other/discretion||

### Comments   
Q1: All team members have contributed to the project and made small and frequent commits.   
Q2: Every commit had an informative message, with rationale. No ticket references, however.     
Q3: Everything is appropriately organised. There are no binaries and no irrelevant information there. The .gitignore is set up.   
Q4: Yes, the team has set those up. There are feature branches for concurrent development.    
---

## Project Planning

| Question|Awarded<br>(1-5)|
|:--|--|
|Are the details of ticket (ownership, milestones, issue type, priority etc.) complete in the issue management system?  Are there milestones for each iteration of the project with associated tickets?	|5|
|Are tickets frequently updated during the course of the iteration as tasks are completed, or mostly towards the end of the iteration? Are new tickets created as needed throughout the iteration?	|5|
|Did the team make realistic estimates of the effort required for the iteration (i.e. were all objectives achieved?)  If not, did the team actively manage the project plan and identify low priority tasks to be removed from the iteration?|5|
|Does the project have a wiki page containing key details such as a summary of the project, the locations of issue trackers and SCM systems, and team member contact details and responsibilities?|5|
|Other/discretion|

### Comments    
Q1: Each ticket has an owner, is assigned to a milestone, has labels and, where appropriate, has a due date. Issues in the backlog also have priorities.   
Q2: Tickets are constantly being updated and created whenever needed.   
Q3: All team members worked on their assigned tickets and made progress towards completing them. Unfinished tickets were moved to the iteration and again prioritised.  
Q4: The project has a wiki page that contains all kinds of documentation. Meetings minutes, demos, wireframes, summary, responsibilities, retrospective minutes.   
---

## Quality Assurance

| Question|Awarded<br>(1-5)|
|:--|--|
|Was every commit tested in a continuous integration environment by executing an automated regression test suite? |5|
|Do the team immediately fix any broken builds report by the CI environment, or are new features added despite broken builds?|5|
|Do the team perform code reviews?  Has the team tried pair programming to actively review code?|4|
|Is the test suite effective (look for evidence from code coverage and/or mutation testing metrics)?  Does the build/test cycle execute quickly (less than 10 minutes).	|2|
|Other/Discretion||

### Comments    
Q1: CI has been set up and working successfully. Every commit was tested and the suite was run.  
Q2: No builds were broken but the team has not yet written any python tests. The dissertation builds successfully though.   
Q3: The team did perform code reviews on several merge requests but not on all of them. They have tried pair programming as well.   
Q4: The test suite only builds and tests the dissertation. The team is yet to test the features they have written. The CI executes quickly.   
---

## Process Improvement

| Question|Awarded<br>(1-5)|
|:--|--|
|Has the team elicited and documented software process issues during a retrospective?  Did all team members contribute to the retrospective?|5|
|Have software process problems been thoroughly analysed by the team, e.g. by using a -whys or other root cause analysis technique?	|5|
|Have the team identified process improvement actions?  Have these been documented and assigned to a team member for monitoring/completion?	|5|
|Have results from previous software process improvement actions been evaluated and acted upon?	|5|
|Other/discretion||

### Comments    
Q1: They have elicited requirements and documented their process extensively. They have all participated during retrospectives.   
Q2: Yes, they have identified problems with frequent and comprehensive communication, and have realised they did not populate the wiki page set up for learning materials with such.   
Q3: Yes, they have agreed to set up a planning poker Slack bot to facilitate effective planning during the holidays and to write more frequent comments in the respective Slack channels to further keep track of their progress and keep everyone up-to-date. Also, they have agreed to mention only useful tutorials they have gone through.   
Q4: Yes, the needed Slack stand-up bot from the last iteration has been set up and used twice per week every week. The GitLab board has been fully set up with labels and priorities added. Additional channels have been set up on Slack for NNs and Rasp Pi. The team has realised the calendar(mentioned in the previous retrospective) was not needed so they didn't set it up. Instead, meetings have been agreed upon on Slack.   
---