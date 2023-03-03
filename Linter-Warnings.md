This page lists ideas for linter warnings for the Counterpoint Programming Language.

While the Counterpoint compiler’s job is to raise errors and halt compilation when necessary,
warnings are not as serious and may be administered by an exernal linter.
Warnings should be administered upon inspection of valid yet suspicious code,
which could potentially lead to logic errors, strange/unexpected behavior, or poor performance.



# State Safety


## "Unfixed variable/parameter ___ is never reassigned."

### Details
Variables declared with `unfixed` are intended to be reassigned.
Since this variable is never reassigned, the `unfixed` modifier leaves its state more vulnerable than necessary.

### Suggestion
Remove variable modifier `unfixed`.


## "Variable/Parameter ___ of mutable type is never mutated before its lifecycle ends."

### Details
Mutable types can be modified, i.e. their properties can change.
Since this variable is never modified over the duration of its lifecycle,
the `mutable` type operator leaves its state more vulnerable than necessary.

In the case of variable/parameter destructuring, the `mutable` operator should never be used,
since the destructured object is not assigned to a single variable.
If needing to reassign a destructured variable, use the `unfixed` modifier.

### Suggestion
Remove type operator `mutable`.


## "Mutating method ___ does not contain any mutating statements."

### Details
Methods declared with `mutating` are intended to modify instances,
and can only be called in contexts in which the instance may be modified.
Since this method never modifies the instance, the `mutating` modifier
restricts it from being called in non-mutating contexts.

### Suggestion
Remove `mutating` from the method header.


## "Private field ___ of mutable type is returned in non-private method ___."

### Details
When a private field is returned by a non-private method, that field is exposed outside the class,
breaking encapsulation. This risk is mitigated if that field is a primitive value or composite value
that’s not a mutable type, because it can’t be changed outside the class.
But if that field is mutable, the internals of the class are opened for unintended changes.

### Suggestion
Take one of the following actions:
- Return a copy/clone of the field’s value instead of the field itself.
- Change the field to a non-mutable type.
- Update the field’s access modifier to match the non-private method.


## "Constructor parameter field ___ is non-public and is declared with a mutable type."

### Details
When a constructor parameter field is non-public and has a mutable type, a caller may provide an object as the argument
and then mutate that same object after the construction takes place. Because the field is non-public,
mutating the constructor argument after construction results in a breach of encapsulation.
Mutable fields aren’t inherently bad, but because this is a *constructor parameter field*,
it means the field is directly assigned the constructor argument given, which is accessible outside the class.

### Suggestion
Take one of the following actions:
- Refacator the constructor parameter field into a regular class field
	and then assign it a copy/clone of the argument within the constructor body.
- Change the constructor parameter field type so that it takes a value object instead of a reference object.
- Make the constructor parameter field `public`.



# Type Safety


## "Function ___ returns a type union of `void` and non-`void`."

### Details
A function that returns type `T | void` (where `T` is a non-`void` type) can be problematic,
because either a value is returned or no value is returned, depending on certain circumstances or conditions.
Functions should be predictable and should either always return a value or never return a value.
Callers of the function need to know whether or not to treat the function call as a value.

### Suggestion
Pick either `void` or a non-`void` type to return, or use function overloading to split its type signature.


## "Instance method ___ does not reference `this` or `super`."

### Details
Instance methods are intended to be applicable to instances of a class.
Since this method never references the instance, it is needessly added to the inheritance chain.

### Suggestion
Make this method a `static` method or declare it as a function outside the class.



# Control Flow


## "This void function may utilize tail calls."

### Details
Tail calls optimize the runtime by reusing call stack frames where possible.
When an outer function contains an inner function call, a new frame is opened and then closed
when that inner call returns to the outer function.
If there’s more to do after that inner function returns, the new frame is justified.
However, if that inner call is directly returned by the outer function, this opening and closing of a new frame
is unnecessary overhead since there’s nothing left to do with the result of the inner call except return it.
Thus the runtime will instead *reuse* the outer function’s frame if the inner function call is in “tail position”.

When a function body contains as its a last statement a function call that returns the same type as the outer function,
it doesn’t utilize tail calls if that last statement is not in “tail position” (directly returned).
For `void` functions, this is a common oversight since developers don’t usually think to directly return `void`.

Example:
```cp
func say_a(): void => print.("A");
func say_b(): void => print.("B");
func say_c(): void => print.("C");

func say_abc(): void {
	say_a.();
	say_b.();
	say_c.(); % Warning: not in tail position; uses a separate stack frame
}
func say_abc_with_tail(): void {
	say_a.();
	say_b.();
	return say_c.(); % is in tail position; reuses the stack frame of `say_abc_with_tail`
}
```

### Suggestion
Return the last statement.


## "The await operator is used in this loop."

### Details
`for` and `while` loops are performed synchronously (sequentially):
The next iteration doesn’t begin until the current iteration ends.
If an await operator is used inside the loop, execution must wait for the promise to resolve
before proceeding to the next iteration. This isn’t optimal, because there could be parts of the loop
that don’t depend on each other that are blocked from proceeding.

The code can probably be refactored to use asynchronous operations,
which will result in just one promise that takes care of all of the iterations concurrently.

### Suggestion
Refactor the loop into a `for-await-of` loop, or use a `.forEach.()` or `.forEvery.()` method call
and provide an async callback function as the argument.
