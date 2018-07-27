# Waffle Columns and Issue Status 

| Column Title | Issue Status |
| ------------- | ------------- |
| **Backlog**  | Unresolved tasks and bugs which are not currently being sized, planned, or worked on |
| **On the Roadmap** | Stories and Tasks for longer term projects which have been approved and added to the Roadmap |
| **Near Future**  | High priority backlog items to prepare for an upcoming sprint |
| **Next Sprint** | Immediate priority tasks and bugs for the next sprint that are awaiting Story Point Estimates |
| **Ready** | Tasks and bugs to be worked on in the current sprint |
| **In Progress** | Tasks and bugs which are currently being coded |
| **To Deploy** | Tasks that have been coded and are ready to deploy to the QA environment |
| **Ready for QA** | Tasks and bugs which are ready to be tested |
| **Done** | Tasks and bugs which are complete and have been approved by QA |

# Pre-Sprint Workflow
1. **Backlog** All new tasks and bugs which are not being addressed as part of the current Sprint are put into the Backlog on creation and are have the proper labels applied
2. **On the Roadmap** Parent tasks for projects that have been approved and added to the roadmap are created and listed in this swimlane by the Product Manager
2. **Near Future** Product Manager pulls tickets from the backlog and roadmap swimlanes into Near Future when they are ready to be scheduled for sprints in the future 
3. **Next Sprint** Product Manager fully defines and moves tickets to the Next Sprint column ahead of Sprint Planning Day. The developers review the tickets and add [Story Point Estimates](https://github.com/giftcardimpressions/magento/wiki/Story-Points-Overview) to each task

# Sprint Workflow
1. **Ready** Product Manager adds and orders tickets to be addressed in a sprint to the Ready column at the beginning of sprint
* _Bugs found while testing Sprint Tasks are created as new issues and added to the Ready column by the Product Manager or QA Lead_
2. **In Progress** Developers move tickets from Ready into the In Progress column when they begin work
3. **Ready for QA** Developers move tickets to the Ready for QA column when coding is complete and the issue is ready for testing
4. **Done** QA move tickets to the Done column when testing is complete and the issue is approved by QA
* _Tickets which are not resolved are moved back to the Ready column by the tester_