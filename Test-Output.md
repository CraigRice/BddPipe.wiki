Test output is written to Console during `Run()`.  
Each step is listed after the optional Scenario title, with the step type and its outcome.

Step outcomes are:
* [Passed]
* [Failed]
* [Inconclusive]
* [not run]

Outcomes per step will indicate which step is failing the test and which have run successfully.

```
Scenario: Login_WithSignedUpNewUser_Successful
  Given a new user context [Passed]
    And the user signs up [Passed]
  When a call is made to log the user in [Failed]
  Then the response is successful [not run]
```
> This can also help diagnose remote test failures when looking at test run logs.

### Scenario title ###
The Scenario line in the test output is added when the test starts with `Scenario()`.  This will use the test method name as the scenario description by default. If a scenario title is added by supplying a string argument then it will be used instead.  

```Scenario()```  
> Scenario: Login_WithSignedUpNewUser_Successful

```Scenario("Login for a new user is successful")```
> Scenario: Login with a new signed up user is successful
