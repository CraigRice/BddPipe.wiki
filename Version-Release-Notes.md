### v2.8.0
* Improve output for intentionally null, empty or whitespace Scenario titles.

### v2.7.0
* Remove `BddPipe.Recipe` namespace which contained recipe functions. This is now `BddPipe`. (breaking change)

### v2.6.0
* Create improved `Match` and `MatchAsync` functions for `Pipe<T>`.

### v2.5.0
* Support for nullable reference types: annotate with System.Diagnostics.CodeAnalysis attributes so that the flow analysis determines null-state.
* All structs readonly.
* All exception ctors internal.
* Fix null reference exception on WriteLogsToConsole with null StepResults (only possible with user-created scenario results).

### v2.4.0
* Does not block when running async steps.
* Blocks once only on final call to `Run` (only if an async step has been introduced at any time).
* `RunAsync` is available to not block async code.
* `ConfigureAwait(false)` is used with every await.

### v2.3.0
* Recipe function overloads with `RecipeStep<T>` and `RecipeStep<T, R>` delegate arguments.
* Exception preserves stack trace and rethrows via `ExceptionDispatchInfo` instead of the exception's `InternalPreserveStackTrace` method.
* Add overloads to 'Given' steps to improve extensibility.
* 'But' and 'When' steps are included in recipe functions.
* `Scenario()` returns `Pipe<Scenario>` instead of `Scenario` and 'Given' extensions changed to support this.

### v2.2.0
* Map for Recipes and `Pipe<T>` runs as if part of previous step.
* Map function supports sync or async.

### v2.1.1
* Basic Map function on Recipes and `Pipe<T>` - sync only.

### v2.1.0
* Original stack trace of exceptions is preserved.

### v2.0.0
* Simplified step return type `Pipe<T>` introduced.
* Added Recipe support.
* Async calls do not throw aggregate exception but its inner exception.

### v1.0.5
* Add step overload `Func<Task<R>>` for And, But, When, Then.
