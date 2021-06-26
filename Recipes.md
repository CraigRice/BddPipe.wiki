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
```
GivenRecipe (this is immediately after Scenario())
AndRecipe
ButRecipe
WhenRecipe
ThenRecipe
```
Each recipe function has three overloads:

* Recipes that implement `RecipeStep<T, R>`
* Recipes that implement `RecipeStep<T>` (the same as `RecipeStep<T, T>`)
* Recipes that implement `Func<Pipe<T>, Pipe<R>>`

The `RecipeStep<T, R>` and `RecipeStep<T>` overloads are for single steps that are pluggable into any of the recipe functions and are made to not be aware of the step type they will be used for. The step type is decided by the recipe function using it. This is also the best way to compose other recipe steps (of any step type) within this function as the entire set of steps can be also plugged into any step type.

The `Func<Pipe<T>, Pipe<R>>` overload gives a `Pipe<T>`. This gives the function the ability to call anything that is normally available starting with the last `Pipe<T>` instance. This is not tied to the step type of the calling function so it's up to the internal implementation to suit.

### Creating Recipe functions ###

If running steps to setup the test, you could have many of the following kind of steps that
have a test setup context (in this example named ScenarioInfo):
```
public static RecipeStep<ScenarioInfo> ScenarioStepOne() =>
  recipe =>
    recipe.Step("scenario step one", scenarioInfo =>
    {
      // do some setup
      //scenarioInfo.Setup = ...
    });
```
#### Add a using static for Recipes: ####
Here are two recipes which are defined in the static class TestRecipes
```
Scenario()
  .GivenRecipe(TestRecipes.GivenNewUserContext())
  .AndRecipe(TestRecipes.AndSignUp())
  .When("... continue as normal ...", scenarioInfo => {})
```
If `using static TestRecipes;` is used, the Recipes prefix can be dropped:
```
.GivenRecipe(GivenNewUserContext())
.AndRecipe(AndSignUp())
```

### Example ###
```
public static RecipeStep<Scenario, ScenarioInfo> WithNewUserContext() =>
  recipe =>
    recipe.Step("a new user context",
      scenario => new ScenarioInfo(/* with a new user context */)
    );

public static RecipeStep<ScenarioInfo> WithSignUp() =>
  recipe =>
    recipe.Step("the user signs up with a chosen email and password", async scenarioInfo =>
    {
      // sign up the user with scenarioInfo.UserContext
    });

```
#### Creating test context without using a step ####
Immediately after a call to Scenario() using GivenRecipe() it would not be ideal to use the given step solely to create ScenarioInfo.
A function such as the custom `GivenRecipe` or `AndRecipe` overloads below allow for any recipe method to plug in and be given the initial `ScenarioInfo` instance.

```
// Allow plugging of RecipeStep<ScenarioInfo> seamlessly into recipe methods in tests
public static partial class Recipes
{
  private static RecipeStep<BddPipe.Scenario, ScenarioInfo> FromNewScenarioInfo(this RecipeStep<ScenarioInfo> initialStep) =>
    recipe =>
      initialStep(
        // call the initial step with a mapped input argument, not Scenario, but ScenarioInfo.
        recipe.Map(scenario => new ScenarioInfo())
      );

  public static Pipe<ScenarioInfo> GivenRecipe(this Pipe<BddPipe.Scenario> scenario, RecipeStep<ScenarioInfo> initialStep)
  {
    return scenario.GivenRecipe(initialStep.FromNewScenarioInfo());
  }

  public static Pipe<ScenarioInfo> AndRecipe(this Pipe<BddPipe.Scenario> scenario, RecipeStep<ScenarioInfo> initialStep)
  {
    return scenario.AndRecipe(initialStep.FromNewScenarioInfo());
  }
}
```

### Recipe Composition ###
Just as Recipes can be used in a test method, they can also be used to make _a single Recipe function_ that is _composed of many Recipe steps_.
Recipe composition functions can also call others.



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
    .GivenRecipe(GivenNewUserContext())
    .AndRecipe(AndSignUp())
    .AndRecipe(AndSignUpVerified())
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
  if (!predicate()) { Assert.Inconclusive($"Pre-requisite expected for {caller ?? "test setup"}"); }
}
```

### List of Recipe functions ###

1. Recipes that take implement the `RecipeStep<T>` or `RecipeStep<T, R>` delegate.

```
  Pipe<R> GivenRecipe<R>(RecipeStep<Unit, R> recipeStepFunc)
  Pipe<R> GivenRecipe<R>(this Scenario scenario, RecipeStep<Scenario, R> recipeStepFunc)
  Pipe<R> AndRecipe<T, R>(this Pipe<T> pipe, RecipeStep<T, R> recipeStepFunc)
  Pipe<T> AndRecipe<T>(this Pipe<T> pipe, RecipeStep<T> recipeStepFunc)
  Pipe<R> ButRecipe<T, R>(this Pipe<T> pipe, RecipeStep<T, R> recipeStepFunc)
  Pipe<T> ButRecipe<T>(this Pipe<T> pipe, RecipeStep<T> recipeStepFunc)
  Pipe<R> ThenRecipe<T, R>(this Pipe<T> pipe, RecipeStep<T, R> recipeStepFunc)
  Pipe<T> ThenRecipe<T>(this Pipe<T> pipe, RecipeStep<T> recipeStepFunc)
```

2. Recipes that take a function where the `Pipe<>` is both passed and expected as a result.

```
  Pipe<R> GivenRecipe<R>(this Scenario scenario, Func<Scenario, Pipe<R>> recipeFunction)
  Pipe<R> AndRecipe<T, R>(this Pipe<T> pipe,  Func<Pipe<T>, Pipe<R>> recipeFunction)
  Pipe<R> ThenRecipe<T, R>(this Pipe<T> pipe, Func<Pipe<T>, Pipe<R>> recipeFunction)
  Pipe<R> ButRecipe<T, R>(this Pipe<T> pipe, Func<Pipe<T>, Pipe<R>> recipeFunction)
```
