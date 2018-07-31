# Quality Assurance 

## QA Team Roles and Responsibilities 

Quality Assurance is part of the Digital Product Development Team and is comprised of a **QA Lead** (role currently managed by Product Manager) and **QA testers**.

The **QA Lead** is responsible for developing test plans, managing the [test case database](https://github.com/giftcardimpressions/magento/wiki/QA-Test-Case-Management), scheduling and overseeing functional, requirement, and regression testing, reviewing and triaging bug reports, and communicating status with the Digital Product Team. The lead also monitors and manages internal bug reports and communication.

**QA Testers** are responsible for [executing test cases](Test Case Execution) as assigned by the QA lead, entering bug reports, and regression testing bug fixes. QA Testers also engage in experimental testing outside of test case scripts to discover and report break points outside of planned testing.

## QA Workflows

### Test Plans and Test Cases

**Test Plans** are created by the **QA Lead** for each new feature and functionality in development. Each test plan exits as a [task-type ticket](https://github.com/giftcardimpressions/magento/wiki/QA-Task-Templates) and includes a description of the test area(s) of the product, a link to the design file and any related documentation, a link to a **test case cycle**, instructions for set up, and a list of [environments](https://github.com/giftcardimpressions/magento/wiki/B2C-and-White-Label-QA-Prod-Environments-and-URLs) required for testing. 

**Test Cases** are written, managed, and executed with the **Test Rail** [test case management](https://github.com/giftcardimpressions/magento/wiki/QA-Test-Case-Management) tool. All test cases for the product are kept in a master **Regression Test** project so that they may be duplicated into test cycles as needed. Test cases are added and updated for each roadmap project. **Feature Test** cycles are created for testing the new or changed functionalities associated with each roadmap project, and are used as the test case cycle for test plans. **QA Testers** execute each case in the test cycle as assigned. 

### Test Case Execution

When a roadmap project is ready for testing or a full regression test is needed, the developers move code into a release branch and move it to the QA environment for testing. The **QA Lead** assigns the test plan task to the **QA Testers**. The testers execute every test case in the cycle in each environment listed in the test plan. Each test case is marked with a status as it is completed, and the **QA Lead** monitors progress using dashboards in Test Rail. 

### Experimental Testing

**QA Testers** are asked to review project requirements and designs and engage in testing without the use of test cases as described above. Testers are asked to spend a set amount of time conducting self-guided testing of the products with focus on new or changed features. All bugs encountered are logged as tickets and reviewed by the **QA Lead**, and additional test cases are added as needed.

### Issue Reporting and Management

The following workflow is employed for the reporting and tracking of issues found in testing:

1.	Test Case Status is marked as **FAIL**
2.	[Bug Ticket](https://github.com/giftcardimpressions/magento/wiki/Development-Task-Templates) is created and assigned to **QA Lead** for triage
3.	**QA Lead** assigns priority and creates a daily list of new issues, which is sent to **Product Manager**
4.	**Product Manager** determines timeline for issue resolution and adds issues to the development task list accordingly
5.	**Developers** review the bug ticket and code a resolution
6.	**QA Testers** verify that the reported bug is fixed and run the related test cases again
*	If issue is resolved and no new bugs appear from the change, bug ticket is closed and Test Case Status is marked as **PASS**
*	If issue persists or if new bugs appear from the change, bug ticket is returned to development and Test Case Status is marked as **FAIL**
7.	**QA Lead** monitors issue progress and communicates status to **Product Manager**

### Internal CA and Bug Reports

The **QA Lead** is responsible for reviewing [internal Creative Assurance](https://github.com/giftcardimpressions/magento/wiki/Managing-Internal-Tasks:-Creative-Requests-and-CA-Bug-Reports) and other issue reports and tasking them for development. Each new feature is reviewed by the **Creative Team** and feedback and issues are documented in our internal ticketing system. The QA Lead is responsible for reviewing and testing new issue reports. The following workflow is used:

1.	**Creative Team** or **GCI Staff** reports an issue
2.	**QA Lead** reviews the issue report 
*	If the report is a request for a product or requirements change, issue is sent to **Product Manager** for review
*	If the report is a bug or other functional issue, **Development Bug Ticket** is created, triaged, and included in the daily list of new issues for **Product Manager**
3.	**Developers** review the bug ticket and code a resolution
4.	**QA Testers** verify that the reported bug is fixed and that no new bugs were introduced
5.	**QA Lead** updates the internal task and returns it to the reporter for review
