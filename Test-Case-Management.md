# OVERVIEW OF TEST CASE MANAGEMENT SYSTEM
## TEST RAIL
Test cases for B2C and White-Label Gold Standard sites are created, stored, and executed using **[Test Rail](https://gci.testrail.io/index.php?/dashboard)**. There are 3 master projects for QA Test Cases: Desktop, Mobile, and Sanity. All Test Cases are created to be used as frequently as necessary and can be edited as the product changes. 
## MASTER PROJECTS
Each master project contains all existing and relevant Test Cases for the subject area. Test Cases may be shared between projects (for example, the Sanity Project contains cases from both the Desktop and Mobile projects). Test Runs are generated within each project using that project's cases. The Master Projects are:
* **[Gold Standard Desktop Master Test Suite](https://gci.testrail.io/index.php?/projects/overview/1)**: This project contains every test case that is applicable to the desktop version of the B2C Gold Standard site and each Gold Standard white-label site. For a full regression test of the desktop site, the entire suite can be added to a Test Run. 
* **[Gold Standard Mobile Master Test Suite](https://gci.testrail.io/index.php?/projects/overview/7)**: This project contains every test case that is applicable to the mobile version B2C Gold Standard site and each Gold Standard white-label site. For a full regression test of the mobile site, the entire suite can be added to a Test Run. 
* **[Gold Standard Sanity Master Test Suite](https://gci.testrail.io/index.php?/projects/overview/8)**: This project contains the test cases used to run a sanity test of the B2C Gold Standard site and each Gold Standard white-label site before release. For a full sanity test of the desktop and mobile site, the entire suite can be added to a Test Run. 

***
# MANAGING TEST CASES
## TEST CASE STRUCTURE AND HIERARCHY 
Each Master Project's test case suite is organized using a simple hierarchy. This makes it easier to navigate the full test suite and to create targeted test runs. Master Project Test Suites are organized on a high level by sections for each major product feature and then broken down into workflow and child functionality subsections.
### TEST CASE SECTIONS 
When a new feature or functionality is being coded for the product, the QA Lead and Product Manager will determine where new test cases are required and will update the sections and subsections of the master test suite to keep the cases organized. Here's how parent sections are created and managed:
1. Select the **MASTER PROJECT** to be updated (every product change will affect both desktop and mobile so both projects will need to be updated. If functionality and UI matches between views, the same test case can be used in both)
2. Click on the **TEST CASES** tab and view the [organizational hierarchy on the right side of the page](https://jmp.sh/QxflwTn) to determine whether the existing sections apply to the new feature or function.
3. If _no existing sections apply to the feature_, click **[Add Section](https://jmp.sh/4twj2vw)** and enter a new section name
4. If an existing section will work for the feature, no action is needed
### TEST CASE SUBSECTIONS
Many major functionalities of our product, such as the purchase of digital gift carts, have a variety of workflows. For this reason, Master Projects are broken down first into sections as described above, and then into subsections for different use cases. Here's what to do:
1. View the Parent Section for the cases you want to add in the **TEST CASES** tab. It is easiest to review this from [the panel on left hand side of the page](https://jmp.sh/jEq6hSo)
2. Review the existing subsections to determine whether they apply to the new cases you will be adding.
3. If _no existing subsections apply to the feature_, click **[Add Subsection](https://jmp.sh/5UeyVxk)** and enter a new section name
4. If an existing subsection will work for the feature, no action is needed
## CREATING AND EDITING TEST CASES
New test cases are created for new features and functionalities, or when testing identifies a use case that has not been added as a test case. As the test case suite becomes more robust and the product continues to evolve, test cases will become outdated and require editing to remain relevant to the product. This is a good thing- it's way quicker to edit existing test cases than to have to start from scratch!
### ADDING AND UPDATING TEST CASES
1. Select the **MASTER PROJECT** to be updated. If the same test case will apply to both desktop and mobile versions of the site you can pick either project- the same case can be copied to multiple projects.
2. Click on the **TEST CASES** tab and review the sections and subsections in the panel on the left side of the page.
3. Locate the **SUBSECTION** for your new test case and click **[Add Case](https://jmp.sh/KIG9CLE)**. Type in a title for the case and click Enter or Return on your keyboard.
4. Hover over the case you just added and click on the **[Case Edit Icon](https://jmp.sh/Tiv30Sh)**. 
5. Enter details for your case. For our purposes, the only fields that are used are _Steps_ and _Expected Result_. These must be filled in for every single test case.
6. Click **Save Test Case**. You can move the test case to another subsection or reorder it within the list by hovering over it and clicking on the drag icon.

All existing test cases can be edited and updated by selecting the icon in Step 4. One thing to remember- when you edit a Test Case it affects the case everywhere it is used. This means that if you are editing a case that lives in multiple projects it will be changed everywhere, and if you are editing a case that is currently used in an active Test Run it will also be updated there.

### TEST CASE CONTENT RULES
It is very important that test cases be explicit and carefully defined. A [good test case](https://gci.testrail.io/index.php?/cases/view/42&group_by=cases:section_id&group_order=asc&group_id=50) will cover a single piece of functionality and give the tester a clear set of actions to complete with corresponding definitions of success for each action in the case.

* **TITLE:** The title of a test case should be the high level description of the case to be tested. This should be a simple statement of the use case- as a rule, if you are typing a title that requires punctuation you should stop and break the use case down into multiple cases
* **PRECONDITIONS:** This section of a test case is only used if there are preconditions required for the case to be executed. An example of this would be "User is Logged In" 
* **STEPS:** Step by step instructions for executing the test. This needs to be a very specific clickpath, and written so that a person with absolutely no experience with the product can complete the action without asking questions.
* **EXPECTED RESULT:** This is the success criteria. The expected result is the intended functionality and behavior of each test step.