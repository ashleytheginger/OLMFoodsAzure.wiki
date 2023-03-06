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