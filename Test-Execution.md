# OVERVIEW OF TEST CASE EXECUTION
When it is time for the QA team to begin formal testing of the product, the applicable Test Cases are organized into a **Test Run**. The testers are then able to view and execute the test cases, using statuses to mark progress and successes or failures. The Test Run progress and pass rate can be viewed in several places in Test Rail. 
## TEST RUNS
A Test Run is a suite of test cases which are ready for execution. Test Runs are created within a Master Project, so there are times where multiple runs are created for a full regression test of the product. The creator of a run is able to specify which test cases should be included so that it is not necessary for testers to determine what is relevant.
### CREATING TEST RUNS: ALL CASES
Sanity Testing and Desktop or Mobile Regression Testing requires the Product Manager or QA Lead to create a Test Run with every test case in the Master Project in it. 
1. Select the **MASTER PROJECT** for which a Test Run is needed
2. Select the **TEST RUNS AND RESULTS TAB** and click **[ADD TEST RUN](https://jmp.sh/l8cjapS)** in the right side panel
3. Enter a descriptive name for the Test Run indicating which site is to be tested (for example: "B2B Lite QA Site: Full Regression Test")
4. Assign the Test Run to [GCI QA](https://jmp.sh/LMTkOn6)
5. Select **[Include All Test Cases](https://jmp.sh/rtFjwVb)**
6. Click **Add Test Run**
7. Create a QA Task following the guidelines in the [QA Task Template](https://github.com/giftcardimpressions/magento/wiki/QA-Task-Templates)
### CREATING TEST RUNS: SELECTED TEST CASES
When a specific area of the product needs to be tested, the Product Manager or QA lead can create test runs with a select set of test cases.
1. Follow _Steps 1-4_ from the previous section
2. Select **Select specific test cases** and click on [change selection](https://jmp.sh/ESBsdZ8)
3. Choose the cases to be included in the Test Run. Clicking on the text of a section or subsection title will show a list of every test case in that section, which allows you to choose individual cases. Selecting a section or a subsection will automatically include every case in that section in the test run.
4. Click **Add Test Run**
5. Create a QA Task following the guidelines in the [QA Task Template](https://github.com/giftcardimpressions/magento/wiki/QA-Task-Templates)
### CREATING TEST RUNS: DUPLICATING A PAST TEST RUN 
It is possible to duplicate a past Test Run when the Product Manager or QA Lead needs to have the same set of Test Cases run again. This is an easy way to create a retest Test Run without having to re-select specific test cases. It also allows for Test Runs of _only previously failed_ cases to be generated automatically.
1. Select the **MASTER PROJECT** for which a Test Run is needed
2. Select the **TEST RUNS AND RESULTS TAB** and click on the previous test run
3. Click on the [Play Button](https://jmp.sh/0RiMAYM) shown on the left side of the page above the Test Run name
4. Click **OK**
_Every case from the Test Cycle will be selected by default. If you wish to exclude cases that Passed, uncheck the box next to the "Pass" status._
5. Update the name of the Test Run, assign to GCI QA, and click **Add Test Run**. Do not make any other changes
6. Create a QA Task following the guidelines in the [QA Task Template](https://github.com/giftcardimpressions/magento/wiki/QA-Task-Templates)

***
## TEST CASE EXECUTION
Testers are able to begin executing cases as soon as a Test Run is created. Each Test Case has 5 statuses: Untested (the default status), Pass, Blocked, Retest, and Fail. The testers update the status for each Test Case following execution and are able to link to bug tickets when a case fails. There are several places where the Product Manager or QA Lead can monitor progress and pass rates in real time and reports can be generated.
### TESTING WITH TEST CASES
Testing can begin as soon as a Test Run is created. 
1. Open the **Test Run**. The first test case in the list will be selected by default with the [details shown on screen](https://jmp.sh/pXRXfZY). _Testers can change to a different case by [hovering over a case and clicking on the carat on the right side](https://jmp.sh/KHjtRtW)_
2. Follow the test steps and validate against the Expected Result. If defects are found, enter a bug ticket following the guidelines in the [Development Task Template](https://github.com/giftcardimpressions/magento/wiki/Development-Task-Templates)
3. Click **[Add Result](https://jmp.sh/MQ2WvZn)**
4. Select the status for the ticket:
* **PASS**: Tester was able to fully complete the clickpath in the ticket and all Expected Results occurred 
* **BLOCKED**: The test could not be executed because of a bug preventing tester from accessing the clickpath
* **FAIL**: Bugs were found while completing the clickpath and the Expected Results did not occur 
5. If the status is **BLOCKED** or **FAIL**, put a link to the bug report ticket in the [comment section](https://jmp.sh/HZ9vJEj)
6. Click **ADD RESULT**
### MONITORING TEST PROGRESS
* Pass and Fail rates over a period of time are shown on the Master Project's **[DASHBOARD](https://jmp.sh/5rz2mB6)**. This chart shows the aggregate trends for all test runs in the selected time period.
* Test Case progress and Pass/Fail Rates for all active runs is shown in line with each Test Run on the Master Project's **[TEST RUNS AND RESULTS TAB](https://jmp.sh/HflRqxN)**
* Detailed testing status can be viewed for a Test Run by clicking on the run's name in the Test Run Tab. You will be able to see:
    * Exact counts of completed Test Executions and Passed/Failed cases in a [pie chart](https://jmp.sh/r8wsTdp)
    * Status of each individual test case [by the case's name](https://jmp.sh/ZOS4RP1). Clicking on the case will allow the reviewer to see all comments and linked bug tickets.
### CLOSING TEST RUNS
A Test Run can be removed from the _Active_ list by clicking on the [lock icon](https://jmp.sh/FUhCIgU) for the Test Run. This simply removes the run from the active list- you will still be able to review the results of the run and copy it in the future, and it does not affect the Test Cases in other areas.