# OVERVIEW OF INTERNAL TASKING SYSTEM
## ASANA
The task management system for internal issue reports and change requests is [Asana](https://app.asana.com/0/inbox/461426609162415/758449105196019/758449105196025). The Creative team enters issue reports in a [standard format](https://app.box.com/file/260046135526) which is similar to the structure used for [Development Tasks](https://github.com/giftcardimpressions/magento/wiki/Development-Task-Templates) but modified to fit the context of the reporters.
## PROJECT BOARDS IN ASANA
There are three master boards in Asana which are used for tracking internal issue reports for the Magento project.
* **[Gold Standard](https://app.asana.com/0/510959441173134/board)**: This board is used for internal reporting of functional and design bugs for the B2C, B2B Lite, and White Label QA and Production Sites
* **[B2C Feature Release Planning](https://app.asana.com/0/544161761181851/board)**: This board is used for tracking product feature changes. All proposed new features or functionality updates are listed here, and Roadmap Projects are tracked on this board.
* **[Client Projects](https://app.asana.com/0/713773445316213/board)**: This board is used for tracking short term client projects. All tasks and bugs for the client project are added and managed here.

***

# TASK MANAGEMENT WORKFLOWS
## GOLD STANDARD PROJECT BOARD
### COLUMNS AND ISSUE STATUS
| Column Title | Issue Status |
| ------------- | ------------- |
| **Open Issues**  | Tasks for new functional and UI bugs |
| **Review: Info Needed** | Tasks requiring clarification or files from the reporter |
| **In Dev**  | Tasks which have been entered into GitHub for development |
| **Retest and Verify** | Tasks which have been resolved in development and are ready for the reporter to review |
| **Done** | Tasks that have been verified as complete |
| **Future** | Low priority tasks or change requests requiring planning and scheduling |
### TASK WORKFLOW
1. **Open Issues**: Creative Team enters tasks for functional and UI bugs here and assigns them to the Product Manager for review.
2. **Review: Info Needed**: If a task needs more information before it can be sent to development, the Product Manager moves the task to this column and assigns it to the reporter with a comment.
3. **In Dev**: When a task requires development work, the Product Manager creates a [GitHub Task](https://github.com/giftcardimpressions/magento/wiki/Development-Task-Templates)- _THIS REQUIRES EDITING, IT SHOULD NOT BE COPY/PASTED FROM THE ASANA TASK_
4. **Retest and Verify**: Asana tasks are moved to this column and assigned to the reporter once it's associated GitHub task has been coded and moved through the [development and testing process](https://github.com/giftcardimpressions/magento/wiki/Waffle-Columns-and-Workflows). The reporter tests it and moves it to **Done** if it meets expectations, or back to **Open Tasks** if the issue is not resolved

## B2C FEATURE RELEASE PLANNING BOARD
### COLUMNS AND ISSUE STATUS
| Column Title | Issue Status |
| ------------- | ------------- |
| **Open- Not on Roadmap**  | Tasks for new projects to be reviewed, defined, and added to the roadmap |
| **On Roadmap** | Tasks for projects that are approved and listed on the roadmap |
| **Info Needed**  | Tasks which need files, clarification, or questions answered before they can be worked on |
| **In Progress** | Tasks which are in active development or design |
| **Ready for Review** | Tasks that are ready for creative and product management review |
| **Done** | Tasks that are complete |
### TASK WORKFLOW
1. **Open - Not on Roadmap**: Product Manager moves tasks from the _Gold Standard Board **Future** Column_ which are approved for review here to be discussed, scoped, and planned. Once defined and approved, the Task is converted to a project and added to the Product Roadmap.
2. **On Roadmap**: Product Manager moves all Project Tasks which are approved for the Roadmap here and creates subtasks for Creative, Product, and Development work
3. **Info Needed**: Roadmap Project Tasks that need more information are moved here and assigned to the appropriate person with a comment
4. **In Progress**: When a Project is ready for creative and development work to begin, it is moved here. Product Manager creates [GitHub Story Tickets](https://github.com/giftcardimpressions/magento/wiki/Development-Task-Templates) and moves them into the development sprint process
5. **Ready for Review**: Asana tasks that are completed and ready for review are moved here and assigned appropriatel
6. **Done**: All tasks associated with projects that are completed and released are moved to this column and marked **COMPLETE**

## CLIENT PROJECTS BOARD
### COLUMNS AND ISSUE STATUS
| Column Title | Issue Status |
| ------------- | ------------- |
| **Open Issues**  | Tasks for new functional and UI bugs related to a project- there will be a specific Open Issues column for each client project |
| **Review: Info Needed** | Tasks requiring clarification or files from the reporter |
| **In Dev**  | Tasks which have been entered into GitHub for development |
| **Retest and Verify** | Tasks which have been resolved in development and are ready for the reporter to review |
| **Done** | Tasks that have been verified as complete |
### TASK WORKFLOW
1. **Open Issues**: When a new client project begins, the Product Manager creates an Open Issues column on the board for the project. It is titled "Open Issues: Client Name". When the project has been released, this column will be deleted.
2. **Review: Info Needed**: If a task needs more information before it can be sent to development, the Product Manager moves the task to this column and assigns it to the reporter with a comment.
3. **In Dev**: When a task requires development work, the Product Manager creates a [GitHub Task](https://github.com/giftcardimpressions/magento/wiki/Development-Task-Templates)- _THIS REQUIRES EDITING, IT SHOULD NOT BE COPY/PASTED FROM THE ASANA TASK_
4. **Retest and Verify**: Asana tasks are moved to this column and assigned to the reporter once it's associated GitHub task has been coded and moved through the [development and testing process](https://github.com/giftcardimpressions/magento/wiki/Waffle-Columns-and-Workflows). The reporter tests it and moves it to **Done** if it meets expectations, or back to **Open Tasks** if the issue is not resolved