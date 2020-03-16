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
