# Variance Keywords

| syntax        | when read-only | when mutable  |
| ------------- | -------------- | ------------- |
| `[T]`         | invariant      | invariant     |
| `[in(out) T]` | contravariant  | invariant     |
| `[out(in) T]` | covariant      | invariant     |
| `[(inout) T]` | bivariant      | invariant     |
| `[in T]`      | contravariant  | contravariant |
| `[(in) T]`    | bivariant      | contravariant |
| `[out T]`     | covariant      | covariant     |
| `[(out) T]`   | bivariant      | covariant     |
| N.A.          | bivariant      | bivariant     |



## No Keyword
A type using just `[T]` is always invariant with `T`, whether mutable or not.

Example: a binary operation, which always accepts and sends `T`.
`T` is “in and out” when the binop is both read-only and mutable.
```cpl
interface Binop[T] {
	op(a: T, b: T): T;
}
% invalid:
val x:     Binop[Animal] = Binop[Cat]();
val x:     Binop[Cat]    = Binop[Animal]();
val x: mut Binop[Animal] = Binop[Cat]();
val x: mut Binop[Cat]    = Binop[Animal]();
```



## `out(in)`
A type using keyword `out(in)` is covariant with its argument when read-only, but invariant when mutable.

Example: a wrapper, which lets you read its value and reassign it when mutable.
`T` is “out” when the wrapper is read-only, and “in & out” when the wrapper is mutable.
```cpl
interface Wrapper[out(in) T] {
	mut value: T; % Note: keyword `mut` makes the field read-only when the interface is read-only, and read-writable when the interface is mutable.
}
% valid:
val x:     Wrapper[Animal] = Wrapper[Cat]();
% invalid:
val x:     Wrapper[Cat]    = Wrapper[Animal]();
val x: mut Wrapper[Animal] = Wrapper[Cat]();
val x: mut Wrapper[Cat]    = Wrapper[Animal]();
```
Example (assume `Rectangle narrows Quad` and `Rhombus narrows Quad`):
```cpl
val non_mut_quad: Wrapper[Quad] = Wrapper[Rectangle](); % ok: `mut Wrapper[Rectangle]` is assignable to `Wrapper[Quad]` because `Wrapper[Quad]` is covariant with `Quad`
val q: Rectangle = non_mut_quad.value;                  %> TypeError: expression of type `Quad` is not assignable to variable of type `Rectangle`
val q: Quad      = non_mut_quad.value;                  % read is safe: variable of type `Quad` is assigned a `Rectangle`
set non_mut_quad.value = Rhombus();                     %> MutabilityError: cannnot reassign read-only field

val mut_quad: mut Wrapper[Quad] = Wrapper[Rectangle](); %> TypeError: `mut Wrapper[Rectangle]` is not assignable to `mut Wrapper[Quad]` because `mut Wrapper[Quad]` is invariant with `Quad`
val mut_quad: mut Wrapper[Quad] = Wrapper[Quad]();      % ok
set mut_quad.value = Rhombus();                         % reassignment is safe: `Rhombus` is assignable to `Quad`
val q: Rhombus = mut_quad.value;                        %> TypeError: expression of type `Quad` is not assignable to variable of type `Rhombus`
val q: Quad    = mut_quad.value;                        % read is safe: variable of type `Quad` is assigned a `Rhombus`
```



## `in(out)`
A type using keyword `in(out)` is contravariant with its argument when read-only, but invariant when mutable.

Example: a handler that holds a function taking an element,
which can be called when read-only and reassigned when mutable.
(When assigning a function, its parameters appear in the “out” position).
`T` is “in” when the handler is read-only, and “in & out” when the handler is mutable.
```cpl
interface Handler[in(out) T] {
	mut handle: \(T) => null; % Note: keyword `mut` makes the field read-only when the interface is read-only, and read-writable when the interface is mutable.
}

% valid:
val x:     Handler[Cat]    = Handler[Animal]();
% invalid:
val x:     Handler[Animal] = Handler[Cat]();
val x: mut Handler[Animal] = Handler[Cat]();
val x: mut Handler[Cat]    = Handler[Animal]();
```
Example usage (assume `Square narrows Rectangle` and `Square narrows Rhombus`):
```cpl
val non_mut_square: Handler[Square] = Handler[Rectangle](); % ok: `mut Handler[Rectangle]` is assignable to `Handler[Square]` because `Handler[Square]` is contravariant with `Square`
non_mut_square.handle(Rectangle());                         %> TypeError: argument of type `Rectangle` is not assignable to parameter of type `Square`
non_mut_square.handle(Square());                            % call is safe: lambda accepts a `Rectangle` and is passed a `Square`
set non_mut_square.handle = \(rhombus) => null;             %> MutabilityError: cannnot reassign read-only field

val mut_square: mut Handler[Square] = Handler[Rectangle](); %> TypeError: `mut Handler[Rectangle]` is not assignable to `mut Handler[Square]` because `mut Handler[Square]` is invariant with `Square`
val mut_square: mut Handler[Square] = Handler[Square]();    % ok
set mut_square.handle = \(rhombus) => null;                 % reassignment is safe: `\(Rhombus) => null` is assignable to `\(Square) => null` (because `Square` is a subtype of `Rhombus`)
mut_square.handle(Rhombus());                               %> TypeError: argument of type `Rhombus` is not assignable to parameter of type `Square`
mut_square.handle(Square());                                % call is safe: lambda accepts a `Rhombus` and is passed a `Square`
```



## `(inout)`
A type using keyword `(inout)` is bivariant with its argument when read-only, but invariant when mutable.

Example: an opaque stack, which accepts and sends `T` only in mutating methods,
but otherwise does not allow inspection.
`T` is absent when the stack is read-only, and “in & out” when the stack is mutable.
```cpl
interface OpaqueStack[(inout) T] {
	mut pop(): T;
	mut push(item: T): void;
}
% valid:
val x:     OpaqueStack[Animal] = OpaqueStack[Cat]();
val x:     OpaqueStack[Cat]    = OpaqueStack[Animal]();
% invalid:
val x: mut OpaqueStack[Animal] = OpaqueStack[Cat]();
val x: mut OpaqueStack[Cat]    = OpaqueStack[Animal]();
% also valid:
val y: OpaqueStack[int] = OpaqueStack[str]();
```
The example usage is left as an exercise for the reader.



## `in`
A type using keyword `in` is always contravariant, whether mutable or not.

Example: a sink, which only accepts elements but does not allow inspection.
`T` is “in” when the sink is both read-only and mutable.
```cpl
interface Sink[in T] {
	accept(item: T): void;
}
% valid:
val x:     Sink[Cat]    = Sink[Animal]();
val x: mut Sink[Cat]    = Sink[Animal]();
% invalid:
val x:     Sink[Animal] = Sink[Cat]();
val x: mut Sink[Animal] = Sink[Cat]();
```
The example is left as an exercise for the reader.



## `(in)`
A type using keyword `(in)` is bivariant with its argument when read-only, but contravariant when mutable.

Example: a dropbox, which does not allow its value to be read, but allows writing when mutable.
`T` is absent when the dropbox is read-only, and “in” when the dropbox is mutable.
```cpl
interface Dropbox[(in) T] {
	writeonly value: T; % Note: keyword `writeonly` makes the field inaccessible when the interface is read-only, and writable when the interface is mutable.
}
% valid:
val x:     Dropbox[Animal] = Dropbox[Cat]();
val x:     Dropbox[Cat]    = Dropbox[Animal]();
val x: mut Dropbox[Cat]    = Dropbox[Animal]();
% invalid:
val x: mut Dropbox[Animal] = Dropbox[Cat]();
% also valid:
val y: Dropbox[int] = Dropbox[str]();
```
The example usage is left as an exercise for the reader.



## `out`
A type using keyword `out` is always covariant, whether mutable or not.

Example: a lockbox with a constant value.
`T` is “out” when the lockbox is both read-only and mutable.
```cpl
interface Lockbox[out T] {
	readonly value: T; % Note: keyword `readonly` makes the field read-only when the interface is read-only and mutable.
}
% valid:
val x:     Lockbox[Animal] = Lockbox[Cat]();
val x: mut Lockbox[Animal] = Lockbox[Cat]();
% invalid:
val x:     Lockbox[Cat]    = Lockbox[Animal]();
val x: mut Lockbox[Cat]    = Lockbox[Animal]();
```
The example usage is left as an exercise for the reader.



## `(out)`
A type using keyword `(out)` is bivariant with its argument when read-only, but covariant when mutable.

Example: a generator, which only gives elements when mutable.
`T` is absent when the generator is read-only, and “out” when the generator is mutable.
```cpl
interface Generator[(out) T] {
	mut give(): T;
}
% valid:
val x:     Generator[Animal] = Generator[Cat]();
val x:     Generator[Cat]    = Generator[Animal]();
val x: mut Generator[Animal] = Generator[Cat]();
% invalid:
val x: mut Generator[Cat] = Generator[Animal]();
% also valid:
val y: Generator[int] = Generator[str]();
```
The example usage is left as an exercise for the reader.
