Before you remove the scaffold tests, let's learn from those files first. This is the basic way of writing Cucumber tests.
Note: Naming convention depends on your preference

1. Open one of the scaffold feature files.
   - Feature is the name of the suite. Only one Feature should be in a single feature file.
   - Scenario is the name of the test case. There can be multiple Scenarios in a single feature file.
   - The ```@test-some-suite``` and ```@test-some-number``` are tags. We use those tags to call the test we want to run. It should always be placed on top of Feature or Scenario. You can use multiple tags in a single Feature or Scenario. This is useful for tagging, for example, ```@smoke`` tests, every feature or scenario that has @smoke test will run.
   - Make sure to group your tests for a page in a single Feature file. For example Login tests should be inside a ```LoginPage.feature``` file, while registrations tests in the ```RegistrationPage.feature``` file.
2. Now let's check the step_definition. Step Definitions contains the reference for the steps in the feature files.
   - In your ```LoginPage.feature``` file, remember the Given step of ```@test-1```.
   - Open ```/step_definitions/LoginSteps.js```. Find the Given step from the feature file. In this function, you can see the function await ```this.loginPage.goToLoginPage();``` it triggers from ```pages/loginPage.js```. Codes should be minimal in this page so its easy to understand, keep the messy code in the page files. There are also no file restrictions on where you should place the step definitions, so this Given step can be in any file, lets say ```TestSteps.js```, as long as its inside the ```/step_definitions``` directory any feature file can read it.
These steps are re-usable so make sure to not duplicate steps!
3. Now let's check the page file. This is where functions used in the step_definition is stored. This is where the complicated stuff are stored.
   - Go back to the ```/step_definitions/LoginSteps.js``` remember the function you saw earlier? ```await this.loginPage.goToLoginPage();``` remember that.
   - Go to ```/pages/LoginPage.js``` find the ```goToLoginPage()``` function. You can see the lines of code that it used to perform the action to go to the login page. This is where you will most likely code most of the time then call these functions in Step Definitions.
These functions are of course, highly re-usable just need to reference it in your ```utils.hooks.js``` ```CustomWorld``` so it can be carried into all of your Step Definitions.
4. Utilities
   - In ```/utils```, there are three starting files namely ```constants.js```, ```hooks.js```, and ```utils.js```. You can make/delete utility files except for the ```hooks.js```. Make sure not to delete that file as it contains configurations for your Cucumber Playwright setup.
   - ```hooks.js```: This is an important file, so make sure to only use this to add and initialize your page files.
Find the class CustomWorld in this file.
   - Inside you will see the this.loginPage constructor. It gets initiated in the Before hook ```this.loginPage = new LoginPage(this.page);```.
When making your own page file, you always have to include it here to make sure it can be used on your Step Definitions.
