### Purpose ###

Recipes are a way to plug in pre-defined test steps into your test pipeline.

This allows for:
* step reuse
* step composition


### Example ###
#### Add the using statement: ####
```C#
using BddPipe.Recipe;
```
#### Call the Recipe methods ####
Here are two recipes which are defined in the static class Recipes
```
Scenario()
  .GivenRecipe(Recipes.GivenNewUserContext())
  .AndRecipe(Recipes.AndSignUp())
  .When("... continue as normal ...", scenarioInfo => {})
```
#### Add a using static for Recipes: ####
If `using static Recipes;` is used, the Recipes prefix can be dropped:
```
.GivenRecipe(GivenNewUserContext())
.AndRecipe(AndSignUp())
```

### Creating Recipe functions ###

Recipes take functions of the following signatures:
* `Func<Scenario, Pipe<R>>` for GivenRecipe
* `Func<Pipe<T>, Pipe<R>>` for AndRecipe, ThenRecipe

In this example a ScenarioInfo object keeps track of what is set up and is also later available back in the test.
```
public static class Recipes
{
  public static Func<Scenario, Pipe<ScenarioInfo>> GivenNewUserContext() =>
    scenario =>
      scenario.Given("a new user context", 
        () => new ScenarioInfo(/* with a new user context */)
      );

  public static Func<Pipe<ScenarioInfo>, Pipe<ScenarioInfo>> AndSignUp() =>
    pipe =>
      pipe.And("the user signs up with a chosen email and password", async scenarioInfo =>
      {
        // sign up the user with scenarioInfo.UserContext
      });
}
```
### Recipe Composition ###
Just as Recipes can be used in a test method, they can also be used to make _a single Recipe step_ that is _composed of other Recipe steps_.

Here the Recipe `GivenSignedUpNewUser` is defined which calls Recipes `GivenNewUserContext` and `AndSignUp`.

```
public static class Recipes
{
  public static Func<Scenario, Pipe<ScenarioInfo>> GivenSignedUpNewUser() =>
    scenario =>
      scenario
        .GivenRecipe(GivenNewUserContext())
        .AndRecipe(AndSignUp());
}
```
### Separating Recipe steps from implementation ###
The function can be detached from the Recipe step.

Consider doing this when:
* reuse is needed for both a Given and And overload for the same setup, but the Given step might also first do something extra (like new the ScenarioInfo, then call the function with it).
* you want to locate the raw functions somewhere else.
* you want the function to be used in Map calls.

```
public static Func<ScenarioInfo, Task<ScenarioInfo>> SignUp() =>
  async scenarioInfo =>
  {
    // sign up the user
  };

public static Func<Pipe<ScenarioInfo>, Pipe<ScenarioInfo>> AndSignUp() =>
  pipe =>
    pipe.And("...", SignUp());
}
```

### Recipe parameters ###
Recipes can have parameters - they are just methods that produce a recipe function. The test can provide the Recipe with extra data or alterations to internal setup (via delegates) to make the step have a dynamic behaviour.

### Example API Integration Test ###
```
[Test]
public void Login_CorrectUserNameInvalidPassword_Error()
{
  Scenario()
    .GivenRecipe(Recipes.GivenNewUserContext())
    .AndRecipe(Recipes.AndSignUp())
    .AndRecipe(Recipes.AndSignUpVerified())
    .When("Login is called with the signed up email and an INVALID password", async scenarioInfo =>
    {
        var request = new LoginRequest(scenarioInfo.EmailAddress, "invalidpassword");
        var response = await ApiCalls.Auth.Login(request);
        return new { Request = request, Response = response };
    })
    .Then("the login response is not successful", outcome =>
    {
        outcome.Response.ShouldBeSuccessful(loginResult =>
        {
            loginResult.ShouldBeFailure();
        });
    })
    .Run();
}
```

### Require ###
If you wish to ensure steps are not called out of order, one approach is via Require.

```
  public static Func<Pipe<ScenarioInfo>, Pipe<ScenarioInfo>> AndSignUpVerified() =>
    pipe =>
      pipe.And("user sign up verification code is verified", async scenarioInfo =>
      {
        Require(() => scenarioInfo.CurrentUserContext.SignUps.Count > 0);
        // ... there must be at least one signup in the scenario info to proceed ..

```
```
public static void Require(Func<bool> predicate, [CallerMemberName] string caller = null)
{
  if (!predicate()) Assert.Inconclusive($"Pre-requisite expected for {caller ?? "test setup"}");
}
```
