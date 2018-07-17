# Definition and Use
**Story Points** are arbitrary values used to estimate the level of complexity of a task. The values used are based on the Fibonacci sequence:
* 1
* 2
* 3
* 5
* 8
* 13
* 20

In order for Story Points to be used successfully by a project team, the meaning of the points and what they represent must be clearly defined, understood, and applied by all team members. Story Point estimates should be applied to each issue on a sprint before starting the sprint so that the team has a measurable understanding of how much work is planned for the time period and can better assign work. At the end of the sprint, **velocity** is calculated by totaling the points for completed issues. After several sprints, the team's actual velocity can be examined and better decisions made for future planning and work distribution.

***

# Story Points for GCI Projects
## When are Story Points applied?
* Story Points should be applied to every task-based ticket before it is placed in the "Ready" column. A ticket is not ready for work until it has been estimated.
* * Bug tickets will generally not be estimated with Story Points. Time and effort needed to fix bugs should be accounted for when estimating a task.
* Tickets to be worked on in a Sprint should be moved to the "Ready" column before the Sprint begins.
* Any tickets added to the Sprint after the Sprint begins must be estimated before being moved to the "Ready" column, with the exception of bugs found during planned testing.

## What do Story Point values mean for us?
The simplest way to use Story Point values is to have each value symbolize a unit of one person's work hours. In this model, we will use the following rules:

* A "work day" means eight hours of one person's time
* A "work week" means forty hours of one person's time
* Each team member has a weekly maximum capacity based on their number of working hours
* The Story Point estimate for a ticket is to include all work needed for the ticket to be considered complete
* * Research
* * Communication
* * Coding
* * Testing
* The Story Point estimate on a single ticket will account for the total time of all people working on the ticket
* * Developers
* * Testers
* * Designers
* * Product Team
* A ticket which exceeds the maximum story point estimate must be divided into smaller tasks

## What are our Story Point values?

* **1:** less than one work hour
* **2:** 0.25 work day
* **3:** 0.5 work day
* **5:** 1 work day 
* **8:** 2 work days
* **13:** 0.5 work week
* **20:** 1 work week

## How do we calculate Story Point values for a single ticket with multiple assignees?
When one ticket requires work from more than one person, we account for everyone's effort in a single estimate and select a Story Point based on collaborative work. For example,

- Issue A requires coding by a developer and testing by a QA
- - Coding will take 0.5 work day of one developer
- - Testing will take 0.25 work day of one QA 
- - Bug fixing will take 0.25 day of one developer 
- - Bug fix verification will take 0.25 day of one QA

Total work day estimate for the ticket is 1.25, so this issue will be assigned a Story Point Value of 8 


***
# Capacity and Sprint Planning With Story Points

## Project Team Based Capacity Planning
If velocity is not a reliable measure of capacity, we will use Project Team Capacity-Based Planning. This is most suitable when our resources are fluctuating or when project nature is changing. Project Team Capacity is calculated as such: 

To determine our sprint capacity before knowing our velocity, we will need to look at the project team resource availability and convert it to story points. For example:
* Developer A works a full work week on the project: 20 Story Points of availability
* Developer B works a full work week on the project: 20 Story Points of availability
* Developer C works a half work week on the project: 13 Story Points of availability
* QA A works a full work week on the project: 20 Story Points of availability

In total, our project team has 73 Story Points of availability. For initial planning, we should assume 3/4 time of productivity, so we would plan to complete 54 Story Points in the sprint. 

## Velocity Based Capacity Planning
Velocity is calculated after each sprint to determine the overall actual development capacity of the previous week. The velocity value is simple: it is just the number of story points in the Done column. This value shows how much work is completed by the whole team in a sprint, and includes scope creep (tasks added after sprint planning).

To determine what the starting capacity is for a sprint, Development Velocity-Based Capacity is calculated as such:

> Total Open Dev Points Sprint Day One
> +
> Total Open Day One Testing Points returned to Dev
> +
> Total Points added to sprint after Day One
> –
> Total Open Dev Points End of Sprint

The resulting value tells us Capacity. This is how many points should be shown in the Ready and In Progress columns on day one of the sprint.

## Sprint Planning
Once we have our capacity determined and have estimated Story Points for tickets that will be addressed in upcoming sprints, we are able to move and order tickets into the "Ready" column on Waffle. The tickets selected for the sprint will need to be based on the roadmap and issue priority, which is TBD. The rules for moving things into the Ready column are:
* Ticket has a Story Point estimate
* Ticket has a Priority assigned to it
* Ticket is ready for work
* Total Story Points of all tickets in Ready _and_ In Progress columns does not exceed the capacity of the team in the sprint
## Sprint Planning
Once we have our capacity determined and have estimated Story Points for tickets that will be addressed in upcoming sprints, we are able to move and order tickets into the "Ready" column on Waffle. The tickets selected for the sprint will need to be based on the roadmap and issue priority, which is TBD. The rules for moving things into the Ready column are:
* Ticket has a Story Point estimate
* Ticket has a Priority assigned to it
* Ticket is ready for work
* Total Story Points of all tickets in Ready _and_ In Progress columns does not exceed the capacity of the team in the sprint