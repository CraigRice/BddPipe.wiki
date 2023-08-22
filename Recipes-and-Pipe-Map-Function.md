Recipes and `Pipe<T>` have a Map function. This means the returned state of `T` can be altered / projected to something else, without being an official step.

### Map Function Signatures ###

```C#
Func<T, R>
Func<T, Task<R>>
```
### Using Map ###
Map is called directly on an instance of `Pipe<T>` or a Recipe function.

```C#
// map inline  

Scenario()
  .Given("a new user", () => new User("user name"))
  .Map(user => user.Name)
  .And("with the user name", userName =>
  {
  })

// map a recipe outcome  

Scenario()
  .GivenRecipe(GivenSignedUpNewUser()
    .Map(scenario => scenario.User.Name))
  .And("with the user name", userName =>
  {
  })
```

* Map can be used to select / project what was returned to a value required by the next step.
* The map function can be considered as if it is appending to the previous step (or the previous step appended by the Recipe).
* If the map function throws an exception then the step immediately before it, which was successful, will instead report as failed (or inconclusive).
* If any of the steps before the Map call already failed, the map function is skipped.
* Since it does not add to the step outcome report, it can be used as a 'silent' step.
