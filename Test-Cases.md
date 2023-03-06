# Test Case Overview

There are three ways to add test cases to Test Suites. One thing to note, is to never use the COPY TEST CASE option. This actually makes a duplicate Test Case, but gives it a new ID. This can cause issue of having multipel copies of the same test case, and makes it difficult to know which version is the correct test case. Instead, when adding test cases to test suties, use the Add Existing. Copy would be a good one to use, ONLY if you need to make a new test case identical but with a few slight changes. This would be to help save time.

Shared Steps are an important part of creating test cases, as they help speed up the process of creating new test cases.

## Creating New Test Case in new test suite

1. Open or Create a Test Suite.
2. In the Center, click New Test Case or in top right click New Test Case.
![image](https://user-images.githubusercontent.com/124325832/223160047-f9d5dacf-b595-4adf-b471-5504ec3d2793.png)
![image](https://user-images.githubusercontent.com/124325832/223159741-8795af37-572c-4f87-821c-9f9a1d6a326d.png)

3. Enter in a Title of the test case.
4. Fill out all required fields.
5. Make sure Steps tab is selected in top right. 
6. Click in the Click or type here to add a step.
![image](https://user-images.githubusercontent.com/124325832/223161075-7527950c-25d8-450c-87f2-ec7b6aba1463.png)

7. Type in a step or click the "Create shared step" button. (See Shared Step section for details)
![image](https://user-images.githubusercontent.com/124325832/223161378-713a3e9c-0fc2-4844-a215-7d360f173ddd.png)

8. Continue to type in and add steps to the test case using the Gherkin Language. 
9. Once steps created, you get multiple tools available, Add Steps, Insert Shared Step, Create Shared Step, move step up and down, delete step, insert parameter, add attachment (This adds an attachment to the specific step), and font changes.
10. Type in an Expected Result. Expected Results is where you type, the THEN Statements for Gherkin.
![image](https://user-images.githubusercontent.com/124325832/223164981-d7234ebf-e95d-4635-b9d2-6a39fda2925c.png)

11. Click Summery and enter in a summary of the test case.
12. Click Associated Automation and link any associated automation.
13. Click Links, here you can link to existing Test Cases, User Stories, Epics etc. 
14. Click Attachments, here you can add any type of attachment to the test case.
15. Click Save & Close or click Arrow to click Save.

## Creating Shared Steps
Shared steps help save time not only in creating test cases, but if a step changes in a shared step that is linked in multiple test cases, it updates that shared step for ALL test cases using it. Saves time in maintaining test cases.
1. Create a new test case, or open an existing.
2. Click in the Click or Type here to add a step, click the Create shared step button.
![image](https://user-images.githubusercontent.com/124325832/223166141-f6a2ebd1-4253-4b77-a228-cde8b9b81100.png)
3. Give the Share Step a name using the Given gherkin language. Example: Given I am at the login screen.
4. Type in and enter in all steps needed to make a shared step. These steps can be written in an instructional format and not using the Gherkin language.
5. Click Save & Close or click Arrow to click Save.
![image](https://user-images.githubusercontent.com/124325832/223167602-5772ad75-4f6c-43d0-8925-69f56dad3dd8.png)
6. To the far right, is Test Cases, this will list every test case that uses the shared step, if already created and being used. 

## Adding Existing Test Cases
It is important to use existing test cases as much as possible rather than creating new test cases every time. New test cases should be created when it is a new feature. However, if it is an enhancement to existing area, or testing a defect (if a test case found defect) link exist test cases. This also will show history of execution of re-used test cases. This is great for reporting, and giving insight on what could possibly be automated or if it finds defects often, could be a area of risk and help report risk assessments. 

1. Open or Create a Test Suite.
2. In the Center, click arrow next to New Test Case or in top right click arrow next to New Test Case and click Add existing test cases.
![image](https://user-images.githubusercontent.com/124325832/223169102-4ef3b0eb-6b5b-4018-8854-46e017f83fa8.png)
![image](https://user-images.githubusercontent.com/124325832/223169425-866638f7-b90e-46f9-ad49-d553509db0c7.png)

3. Check the Query across projects check box.
4. Add any needed clauses. Use ID or Key words in titles of test cases or an area path to filter what appears.
5. Select single or multiple test cases by holding CTRL and clicking on test cases names.
6. Click Add Test Cases.
![image](https://user-images.githubusercontent.com/124325832/223171119-aa21a4d6-b901-46d3-a417-3bc35a340243.png)

## Creating multiple test cases or editing multiple test cases.
Using Grid view in test plans is a quick way to create multiple test cases, or edit multiple at a time. It is a great tool for when you are test planning and just creating the test cases based on scenarios and then add test steps later. It is displayed into multiple columns. Once items are added, and Save button is clicked, it will auto create multiple test cases, based on how many titles are created. 

1. Open or Create a Test Suite.
2. Click Grid View button.
![image](https://user-images.githubusercontent.com/124325832/223171985-ebc23be3-aea2-481e-9b28-4e716234008d.png)

3. Type in a test case title in the Title column.
4. Type in steps in Action Steps. Note: Shared steps can only be added when existing in steps already in this view, or if added in the test case creation dialog in above sections.
5. Type in expected results in Step Expected Result
6. Once titles and/or steps are added, click Save.
7. Once saved, IDs will be generated and are now test cases created. 
![image](https://user-images.githubusercontent.com/124325832/223173523-41cea004-7135-4b1b-a596-4247f83bb0cd.png)
8. Click Close Grid and will be brought back to main Test Plan view.