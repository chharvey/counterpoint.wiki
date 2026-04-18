This page contains frequently asked questions about the Counterpoint Programming Language. It is targeted to developers writing in Counterpoint.


## What’s the difference between `nothing`, `null`, and `void`?
Type `nothing` should almost never be used explicitly. It stands for the type of an expression that never completes execution, or a function that always throws. It is also the result of an intersection of two disjoint types, e.g. the type `int & str`. In type theory, `nothing` is the “Bottom Type” or “empty type”. It is the type that contains no values, and it is a subtype of every other type. An expression of type `nothing` can be accepted anywhere, and we can assume anything we want about it. If `x` is of type `nothing`, then `x.42`, `x.anyProperty`, and `x.anyMethod()` are all type-safe expressions. They’re safe because `x` is guaranteed to never be completely evaluated in the first place.

Type `null` contains exactly one value: the Counterpoint value `null`. It stands for a placeholder object and is used when no other object or type is appropriate. Unlike type `nothing`, we cannot assume anything about expressions of type `null`. If `x` is of type `null`, then `x.42`, `x.anyProperty`, and `x.anyMethod` are all type errors. `null` is the default value assigned to uninitialized variables and optional parameters.

In Counterpoint, `void` is not actually a type. It’s a sigil used in function signatures to annotate that the function returns control without returning a value. These functions are called **void functions**. `void` is absence of a value — expressions of type `void` can exist, but you can’t *do* anything with them. You can’t assign them to variables, pass them as function arguments, or insert them into collections. When a void function is spawned (called asynchronously), it returns a `Future[null]` that will fulfill with the `null` value. (All Futures must eventually have a value, even for functions that don’t return values.)


## What’s the convention on returning `null`, `None`, `Exception`, or `Fail`?
When a function might return a meaningful value or not (e.g. `list.find()`), it’s often hard to decide whether to return `T | null`, `Maybe[T]` (including `None`), `T | Exception`, or `Result[T]` (including `Fail`). It really depends on the semantics of the function, but there are a few rules of thumb.

More often than not, for production-ready code, return a `Maybe` or `Result`. Untagged unions are fine for local variables and private fields, but they don’t provide enough structure for frequently-used public API. For example, if `list.get(index)` returns `null`, does that mean there’s no item there, or that there is an item there and it’s `null`? Using a `Maybe` would eliminate that ambiguity — a `Some[null]` says that the item there is `null`, and a `None` says no item exists at that index.

The best policy is to return a `Maybe` when it’s not out of the ordinary to return a meaningless value. Functions like `list.find()` and `list.get()` meet this criteria. On the other hand, if you can anticipate an exceptional circumstance, such as a file-not-found error, return a `Result` (more specifically, a `Fail`) containing an `Exception`. One thing to also consider is that `None` does not contain a stack or an error message. If you need to convey additional information to the caller, use `Fail`.

And of course — when you anticipate a truly unrecoverable failure, the best policy is to throw.


## Should I use a proper method, or a field with a lambda value in my class?
Unless there’s any good reason not to use a method, use it. Methods have many benefits over lambdas:

- Methods have their own `this` context, so they can access other properties on the instance. Lambdas do not have access to `this`.
- Methods can be overloaded, inherited, and overridden. Fields cannot.
- Methods have access to the class’s captures. Lambdas need to capture their used variables independently.
- Methods exists on the class itself, instead of as a property of each instance. If a field is a lambda, a new lambda object would need to be created for each instance.

There are some cases where a lambda field might be appropriate:
- Lambdas are true values and can be passed around as such. If you find yourself needing to reference the function as an object, use a field.
- Methods cannot be reassigned. If you have a mutable field that needs to change and be reassigned, making it a lambda is the only option.
