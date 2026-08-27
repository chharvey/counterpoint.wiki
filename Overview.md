This page is a quick overview of the Solid language. For details,
read the [Reference](../blob/dev/docs/reference/contents.md)
and the [Specification](../blob/dev/docs/spec/contents.md).

*Subsections containing “(FUTURE)” describe planned features that are not yet implemented.*



## Comments
```cpl
% line comment (no line breaks)

%% block
comment, with
line breaks,
no nesting %%
```



## Declarations & Assignments


### Variables
```cpl
val variable_name: TypeExpr = expr;

val mut reassignable: TypeExpr = expr;
set reassignable = other_expr;

val 'váriåblė nāmė': TypeExpr = expr;

val optional_variable?: TypeExpr;
optional_variable is None; %== true
set optional_variable = expr;
optional_variable is Some; %== true
set optional_variable = null; %> Error
delete optional_variable; % ok
```


### Type Aliases
```cpl
type TypeName = TypeExpr;
type 'Typė Nāmė' = TypeExpr;
```



## Types


### Nothing
```cpl
functionThrows(); % never completes execution; throws an error

val n: nothing = {
	throw Exception("n is never assigned");
};
```


### Null
```cpl
val n: null = null;
```


### Boolean
```cpl
val mut b: bool = true;
set b = false;
```


### Symbols
```cpl
val mut a: sym = @my_symbol;
set a = @your_symbol;
val b: @symbol = @symbol;
val c: @'quóted-sym!' = @'quóted-sym!';
```


### Integer
```cpl
val mut i: int = 42;
set i = -42;
set i = 42_000;

val bin:  int = \b10_1010;
val quad: int = \q222;
val sex:  int = \s110;
val oct:  int = \o52;
val hex:  int = \x2a;
val htd:  int = \z16; % hexatridecimal (base 36)
```


### Natural
```cpl
val mut n: nat = +42;
set n = +42_000;
set n = +-42; %> TypeError

val bin:  nat = +\b10_1010;
val quad: nat = +\q222;
val sex:  nat = +\s110;
val oct:  nat = +\o52;
val hex:  nat = +\x2a;
val htd:  nat = +\z16; % hexatridecimal (base 36)
```


### Float
```cpl
val mut f: float = 4.2;
set f = 0.42;
set f = 42_000.0;
set f = 4.00_000_2;
set f = 6.28318e2;  % 628.318
set f = 6.28318e-2; % 0.0628318
```


### Decimal (FUTURE)
```cpl
val mut d: dec = 4.2d;
set d = 0.42d;
set d = 42_000.0d;
set d = 4.00_000_2d;
set d = 6.28318e3d;  % 6283.18d
set d = 6.28318e-3d; % 0.00628318d
```


### String

#### String Literals
```cpl
val string: str = "hello world";

val with_line_feed: str = "line feed is
preserved";

val with_line_continutation: str = "line feed is\
converted to a space";

val with_escapes: str = "
	- hello\sworld (space)
	- hello\tworld (tab)
	- hello\nworld (line feed)
	- hello\rworld (carriage return)
	- \'apostrophes\'
	- \% percent signs \%
	- \\ back-slashes \\
	- I \u{2764} (❤) Unicode
";

val with_instring_comments: str = "
	This is a string! % line comment ignored
	This is %% multiline
		comment ignored %% a string!
	Use \% to escape a percent sign.
";
with_instring_comments == "\n\tThis is a string! \n\tThis is  a string!\n\tUse \% to escape a percent sign.\n";
```

#### String Templates
```cpl
val template: str = """hello world""";

val with_line_feed: str = """line feed is
preserved""";

val no_line_continutation: str = """backslash and line feed are\
both preserved""";

val no_escapes: str = """
	- \s \t \n \r do not escape
	- \' \% \\    do not escape
	- \u{2764}    does not escape
""";

val no_comments: str = """
	% in-string line comments are *not* ignored!
	%% in-string multiline comments
		are *not* ignored! %%
""";

val h: str = "Hello";
val w: str = "world";
val mut interpolation: str =
	"""{{ h }}, {{ w }}!"""; % "Hello, world!"
set interpolation =
	"""7 * 3 * 2 is {{ 7 * 3 * 2 }}"""; % "7 * 3 * 2 is 42"
set interpolation =
	"""empty {{}} interpolation"""; % "empty  interpolation"

val mut interp_comment: str = """
	This is {{ %% multiline comment ignored %% }} string content!
""";
set interp_comment = """
	This is {{ % line comment ignored
	}} string content!
""";
```


### Object
```cpl
val mut some_reference_object: Object = List[null]((null,));
set some_reference_object = List[sym]((@forty_two,));
set some_reference_object = List[bool]((true,));
set some_reference_object = List[int]((42,));
set some_reference_object = List[nat]((+42,));
set some_reference_object = List[float]((4.2e+1,));
set some_reference_object = List[str](("forty-two",));

set some_reference_object = Dict[int](((@key, 42),));
set some_reference_object = Set[int]((42,));
set some_reference_object = Map[int](((41, 42),));
```


### Anything
```cpl
val mut some_value: anything = null;
set some_value = @forty_two;
set some_value = true;
set some_value = +42;
set some_value = 42;
set some_value = 4.2e+1;
set some_value = 4.2e+1d;
set some_value = "forty-two";
set some_value = some_reference_object;
```



## Operators


### Type Operators
```cpl
type MaybeOf     = T?;       % Maybe[T]
type ResultOf    = T!;       % Result[T]       % (FUTURE)
type ResultOf    = T!(Excp); % Result[T, Excp] % (FUTURE)
type GeneratorOf = T*;       % Generator[T]    % (FUTURE)
type FutureOf    = T^;       % Future[T]       % (FUTURE)

type Intersection = A & B;
type Union        = A | B;

type MutableOf = mut T; % allows mutations, state changes
```


### Unary Operators
```cpl
val is_falsy: bool = !a; % `true` iff `a` is `null`, `false`, or an instance of `Exception` or `None` or `Fail`
val is_empty: bool = ?a; % `true` iff `a` is falsy, a zero, or an empty string/collection

val affirm: int | float = +a; % the value of a numeric value, otherwise no-op
val negate: int | float = -a; % negates a numeric value only

val unwrap_maybe:  T = maybe_t~?;
val unwrap_result: T = result_t~!;
val 'await':       T = future_t~~;    % (FUTURE)
val next:          T = generator_t++; % (FUTURE)
```


### Claims and Casts (FUTURE)
```cpl
interface nominal Cat extends Animal {
	name: str;
	meow(): void;
}
type MockCat = (name: str, meow: () => void);

claim my_cat: Cat;

val type_claim_only: MockCat | str = my_cat as :MockCat | str:;

val upcast:         Animal      = my_cat as Animal;
val throws:         nothing     = my_cat as Dog; %> Error
val cast_to_maybe:  Maybe[Dog]  = my_cat as? Dog;
val cast_to_result: Result[Dog] = my_cat as! Dog;

cast_to_maybe  == None[Dog](); %== true
cast_to_result == Fail[Dog](); %== true

(my_cat as? Animal) is Some; %== true
(my_cat as! Animal) is Ok;   %== true

val unwrap_maybe:  int = Some[int](42)~?;
val unwrap_maybe:  int = None[int]()~?; %> Error
val unwrap_result: int = Ok[int](42)~!;
val unwrap_result: int = Fail[int]()~!; %> Error
```


### Binary Arithmetic
```cpl
val addition:       nat | int | float | dec = a + b;
val subtraction:    nat | int | float | dec = a - b;
val multiplication: nat | int | float | dec = a * b;
val division:       nat | int | float | dec = a / b;
val expenontiation: nat | int | float | dec = a ^ b;

3   / 2 == 1;
3.0 / 2; % error
3.0 / 2.0 == 1.5;

3 / 0;     % error
3.0 / 0.0; % error

4   ^ -2 == 0;
4.0 ^ -2; % error
4.0 ^ -2.0 == 0.0625;

-3  ^ 2  == 9;
-(3 ^ 2) == -9;
-4.0 ^ 0.5; % error

0.1  + 0.2  != 0.3;
0.1d + 0.2d == 0.3d; % the `dec` type encodes decimal (base 10) values exactly

a ^ b ^ c == a ^ (b ^ c);
```


### Binary Comparative
```cpl
val less_than:     bool = a < b;
val less_or_equal: bool = a <= b;
val not_less:      bool = a !< b;

val greater_than:     bool = a > b;
val greater_or_equal: bool = a >= b;
val not_greater:      bool = a !> b;

val instanceof:    bool = a is b;   % (FUTURE)
val notinstanceof: bool = a !is b; % (FUTURE)
```


### Binary Equality
```cpl
val identity:    bool = a === b;
val nonidentity: bool = a !== b;
val equality:    bool = a == b;
val inequality:  bool = a != b;

0    === -0;
0    ==  -0;
0.0  !== -0.0; % floating -0.0 and 0.0 are not identical
0.0  ==  -0.0;
0.0d === -0.0d; % decimal zeros are identical
42   !== 42.0;  % identity is always false for different types
""   === "";    % strings are value objects (equal strings are identical)
""   ==  "";

42 == +42 == 42.0 == 42.0d; % mathematically equal values are equal (even for different types)
```


### Binary Logical
```cpl
val and:  obj  = a && b; % short-circuits
val nand: bool = a !& b;
val or:   obj  = a || b; % short-circuits
val nor:  bool = a !| b;
```


### Binary Pipe (FUTURE)
```cpl
val pipe:   bool = a |> b; % `b(a)`, but evaluates `a` before `b`
val 'then': bool = a ~> b;
```


### Switch Expression
```cpl
val switch: anything = switch operand % short-circuits
	case option1           -> outcome_a
	case option2 | option3 -> outcome_b
	case option4 | option5 -> outcome_c
default outcome_d;
```


### Conditional Expression
```cpl
val conditional: anything = if a then b else c; % short-circuits
```


### Augmentation for Variable Reassignment (FUTURE)
```cpl
val x: int = 42;

set x  += expr; % x = x +  (expr)
set x  -= expr; % x = x -  (expr)
set x  *= expr; % x = x *  (expr)
set x  /= expr; % x = x /  (expr)
set x  ^= expr; % x = x ^  (expr)
set x &&= expr; % x = x && (expr) % short-circuits
set x ||= expr; % x = x || (expr) % short-circuits
```



## Data Structures


### Tuples
```cpl
val tuple: (int, float, str) = (3, 4.0, "five");
val a: int   = tuple.0; % 3
val b: float = tuple.1; % 4.0
val c: str   = tuple.2; % "five"
tuple.3; %>TypeError

(3, 4.0, "five") ==  (3, 4.0, "five"); % equal by component
(3, 4.0, "five") === (3, 4.0, "five"); % also identical by value
tuple ==  tuple;
tuple === tuple;

val tuple_with_one_entry_must_have_comma: (int,) = (42,);
```


### Records
```cpl
val record: (
	alpha:   int,
	bravo:   float,
	charlie: str,
) = (
	alpha=   3,
	bravo=   4.0,
	charlie= "five",
);
val a: int   = record.alpha;   % 3
val b: float = record.bravo;   % 4.0
val c: str   = record.charlie; % "five"
record.charles; %> TypeError

(a= 3, b= 4.0, c= "five") ==  (b= 4.0, a= 3, c= "five"); % equal by component
(a= 3, b= 4.0, c= "five") === (a= 3, c= "five", b= 4.0); % also identical by value
record ==  record;
record === record;

val delta: int = 16;
val record1: (delta: int) = (delta= 32);
val record2: (delta: int) = (delta= delta); % outer `delta`
delta   == 16;
record1 == (delta= 32);
record2 == (delta= 16);

val record: (
	dupe_key: bool,
	dupe_key: true | false, %> Error
) = (
	dupe_key= true,
	dupe_key= false, %> Error
);

val override_count: (count: int) = (count= 2);
override_count.count == 2; % not size
```

#### Punning for Record Properties (FUTURE)
```cpl
val x: int = 42;

(
	y= 43,
	$x,    % x= x
);
```


### Lists
```cpl
val list_constructor: List[int | float | str] = List[int | float | str]((3, 4.0, "five"));
val list:             [int | float | str]     = [3, 4.0, "five"];

val a: Maybe[int | float | str] = list.get(0); % Some[int | float | str](3)
val b: Maybe[int | float | str] = list.get(1); % Some[int | float | str](4.0)
val c: Maybe[int | float | str] = list.get(2); % Some[int | float | str]("five")
val d: Maybe[int | float | str] = list.get(3); % None[int | float | str]()
list.count == 3; % size

[3, 4.0, "five"] ==  [3, 4.0, "five"]; % equal by component
[3, 4.0, "five"] !== [3, 4.0, "five"]; % but not referentially identical
list ==  list;
list === list; % a pointer is always referentially identical to itself
```


### Dicts
```cpl
val dict_constructor: Dict[int | float | str] = Dict[int | float | str]((
	alpha=   3,
	bravo=   4.0,
	charlie= "five",
));
val dict: [: int | float | str] = [
	alpha=   3,
	bravo=   4.0,
	charlie= "five",
];

val a: Maybe[int | float | str] = dict.get(@alpha);   % Some[int | float | str](3)
val b: Maybe[int | float | str] = dict.get(@bravo);   % Some[int | float | str](4.0)
val c: Maybe[int | float | str] = dict.get(@charlie); % Some[int | float | str]("five")
val d: Maybe[int | float | str] = dict.get(@delta);   % None[int | float | str]()
dict.count == 3; % size

[a= 3, b= 4.0, c= "five"] ==  [a= 3, b= 4.0, c= "five"]; % equal by component
[a= 3, b= 4.0, c= "five"] !== [a= 3, b= 4.0, c= "five"]; % but not referentially identical
dict ==  dict;
dict === dict; % a pointer is always referentially identical to itself
```


### Sets
```cpl
val set_constructor: Set[int | float | str] = Set[int | float | str]((3, 4.0, "five"));
val 'set':           {int | float | str}     = {3, 4.0, "five"};

'set'.has(3);   %== true
'set'.has(4.0); %== true
'set'.has(5);   %== false
'set'.count; %== 3

{3, 4.0, "five"} ==  {3, 4.0, "five"}; % equal by component
{3, 4.0, "five"} !== {3, 4.0, "five"}; % but not referentially identical
```


### Maps
```cpl

val map_constructor: Map[int | str, str | (str,) | (i: Map[str, str])] = Map[int | str, str | (str,) | (i: Map[str, str])]((
	(1,     "who"),
	("2nd", ("what",)),
	(1 + 2, (i= Map[str, str]((("don’t", "know"))))),
));
val map: {int | str -> str | (str,) | (i: {str -> str})} = {
	1     -> "who",
	"2nd" -> ("what",),
	1 + 2 -> (i= {"don’t" -> "know"}),
};

map.get(1)~?                            == "who";
(map.get("2nd")~? as :(str,):).0        == "what";
(map.get(3)~? as :(i: {str -> str}):).i == {"don’t" -> "know"};
map.count; %== 3

map ==  map_constructor; % equal by component
map !== map_constructor; % but not referentially identical
```


### Objects (FUTURE)
```cpl
claim obj: interface {
	prop?: bool;
};
set obj.prop = true;
delete obj.prop;
```



## Algebraic Data Types


### Maybe
```cpl
val mut x: Maybe[int] = Some[int](42);
val shorthand_x: int? = x; % `Maybe[int]`
val y: Maybe[int] = x.then(\(value) => value + 1);
y == Some[int](43); %== true
!!y;                %== true

set x = None[int]();
val z: Maybe[int] = x.then(\(value) => value + 1);
z == None[int](); %== true
z === x;          %== false
!!z;              %== false

val mut cat: Maybe[Cat] = Some[Cat](Cat("Sprinkles"));
cat.name;  %> Error
cat?.name; %== Some[str]("Sprinkles")

set cat = None[Cat]();
cat?.name == None[str](); %== true
```


### Result (FUTURE)
```cpl
val mut x: Result[int] = Ok[int](42);
val shorthand_x: int! = x; % `Result[int]`
val y: Result[int] = x.then(\(value) => value + 1);
y == Ok[int](43); %== true
!!y;              %== true

set x = Fail[int]("err!");
val z: Result[int] = x.then(\(value) => value + 1);
z == Fail[int]("err!"); %== true
z === x;                %== false
!!z;                    %== false

val mut cat: Result[Cat] = Ok[Cat](Cat("Sprinkles"));
cat.name;  %> Error
cat!.name; %== Ok[str]("Sprinkles")

set cat = Fail[Cat]("err!");
cat!.name == Fail[str]("err!"); %== true
```


### Mutable Types
```cpl
val list: mut [int | float | str] = [3, 4.0, "five"];
list.set(0, "three");
list == ["three", 4.0, "five"];

val dict: mut [: int | float | str] = [
	alpha=   3,
	bravo=   4.0,
	charlie= "five",
];
dict.set(@alpha, "three");
dict == [
	alpha=   "three",
	bravo=   4.0,
	charlie= "five",
];
```


### Optional Entries
```cpl
val tuple: (int, float, ?:str) = (3, 4.0);
val maybe_string: str? = tuple?.2;

val record: (
	alpha?:  int,
	bravo:   float,
	charlie: str,
) = (
	bravo=   4.0,
	charlie= "five",
);
val maybe_int: int? = record?.alpha;
```



## Blocks


### Conditional Statements
```cpl
if expression then {
	run_if_true;
} else {
	run_otherwise;
};

if expression then {
	run_if_true_then_exit;
} else if expression2 then {
	run_if_true_then_exit;
} else {
	run_otherwise;
};

if true then {
	dangling_else;
};

unless expression then {
	run_if_false;
};
```


### While Loops
```cpl
while expression do {
	repeat_as_long_as_true;
	if loop_should_end then {
		break;
	} else if iteration_should_stop_but_continue_looping then {
		continue;
	} else {};
};

do {
	run_once_then_repeat_as_long_as_true;
} while expression;

until expression do {
	repeat_as_long_as_false;
	while inner_condition do {
		if continue_inner_loop_only then {
			continue 0;
		} else if continue_inner_and_outer_loops then {
			continue 1;
		} else {};
	};
};

do {
	run_once_then_repeat_as_long_as_false;
} until expression;
```


### For Loops
```cpl
for item: T in iterable do {
	"run for each item in the iterable…
	could be a tuple, list, set, or generator.";
};
```


### Block Expressions
```cpl
val mut counter: int = 0;

val expr: str = {
	val message: str = "value";
	set counter += 1;
	message;
};
counter == 1;
expr == "value";
```



## Functions (FUTURE)
```cpl
func my_function(x: int, y: float, z: str): bool {
	return true;
}
func func_implicit_return(x: int, y: float, z: str): bool
	=> true;

val result:     bool = my_function(42, 4.2, "0.42");
val call_named: bool = my_function(42, z= "0.42", y= 4.2);

func return_void(): void {
	print("void function returns, but returns no value.");
	return;
}
val cannot_assign_void_function_call: void     = return_void(); %> Error
val cannot_assign_void_function_call: anything = return_void(); %> Error

func throws(): nothing {
	throw Exception("function doesn’t even return at all.");
}

func overloaded(x: int): void {
	return print("overload 1");
}
func overloaded(y: int): void {
	return print("overload 2");
}
func overloaded(z: str): void {
	return print("overload 3");
}
overloaded(0);    %> "overload 1"
overloaded(x= 1); %> "overload 1"
overloaded(y= 1); %> "overload 2"
overloaded("10"); %> "overload 3"

val my_lambda: \(int, float, str) => bool = \(x, y, z) { return true; };
val lambda_implicit_return: \(int, float, str) => bool = \(x, y, z) => true;

func higher_order_function(fn: \() => bool): void {
	fn; % lambdas can be referenced uncalled
	val b: bool = fn();
}
val higher_order_lambda: \(\() => bool) => void = higher_order_function; %> Error: uncalled named function
```


### Named Parameters & Arguments
```cpl
func named_params(x: int, y: float, z: str): bool { return true; }
named_params(x= 42, y= 4.2, z= "0.42"); % valid
named_params(42, 4.2, "0.42");          % also valid

val lambda_named_params: \(x: int, y: float, z: str) => bool = \(x, y, z) { return true; };
lambda_named_params(x= 42, y= 4.2, z= "0.42"); % valid
lambda_named_params(42, 4.2, "0.42");          % also valid

func named_aliases(x= a: int, y= b: float, z= c: str): bool {
	x; y; z; %> ReferenceErrors
	a; b; c; % valid
	return true;
};
named_aliases(x= 42, y= 4.2, z= "0.42"); % valid
named_aliases(a= 42, b= 4.2, c= "0.42"); % invalid!

val lambda_named_aliases: \(x: int, y: float, z: str) => bool = \(x= a, y= b, z= c) {
	x; y; z; %> ReferenceErrors
	a; b; c; % valid
	return true;
};
lambda_named_aliases(x= 42, y= 4.2, z= "0.42"); % valid
lambda_named_aliases(a= 42, b= 4.2, c= "0.42"); % invalid!

val lambda_unnamed: \(int, float, str) => bool = \(x, y, z) { return true; };
lambda_unnamed(42, 4.2, "0.42");          % valid
lambda_unnamed(x= 42, y= 4.2, z= "0.42"); % invalid!
```


### Punning for Function Calls
```cpl
val x: int = 42;

f(
	44,
	y= 43,
	$x,    % x= x
);
```


### Optional Parameters
```cpl
func myFunction(
	required: int,
	optional1: int = default1,
	optional2: int = default2,
	optional3= opt3?: int = default3,
): void {
	required;  % int
	optional1; % int
	optional2; % int
	optional3; %> ReferenceError
	opt3;      % int
}
% typeof myFunction == "(required: int, optional1?: int, optional2?: int, optional3?: int) => void"

myFunction(a);                                % `myFunction(a, default1, default2, default3)`
myFunction(a, b);                             % `myFunction(a, b, default2, default3)`
myFunction(a, b, optional2= c);               % `myFunction(a, b, c, default3)`
myFunction(a, b, optional3= d);               % `myFunction(a, b, default2, d)`, but evaluates `d` before `default2`
myFunction(a, b, optional1= c);               % `myFunction(a, c, default2, default3)`, but evaluates `b` before `c`, then discards `b`
myFunction(a, b, optional3= d, optional2= c); % `myFunction(a, b, c, d)`, but evaluates `d` before `c`

func no_default_optionals(optional4?: int): void {
	optional4; % Maybe[int]
}
```


### Async Calls
```cpl
func my_function(x: int, y: float, z: str): bool {
	return true;
}

val boolean: bool = my_function(42, 4.2, "0.42");

val future: Future[bool] = my_function..(42, 4.2, "0.42");

val future_shorthand: bool^ = future; %: Future[bool]

future != true;
val awaited: bool = future~~;
awaited == true;

val call_and_await: bool = my_function..(42, 4.2, "0.42")~~;
call_and_await == true;

many.function~~.calls().and..()~~.awaits.may~~.be..().chained()~~;
```



## Type Functions (FUTURE)
```cpl
typefunc Box[T] => (value: T);
type S = Box[int];
type R = Box[T= int];

typefunc Or[A, B= Bravo? = null] = A | Bravo;
type U = Or[int];              %: int | null
type V = Or[B= float, A= int]; %: int | float
```



## Generators (FUTURE)
```cpl
val generator: Generator[str] = Generator[str](\('yield', 'return') {
	val xx: int = 42 + 2;
	'yield'("""{{ xx }}""");

	val yy: float = 4.2 * 2.0;
	'yield'("""{{ yy }}""");

	'yield'("""{{ "hello" }}{{ "hello" }}""");

	return 'return'();
});

val generator_shorthand: str* = generator; %: Generator[str]

val xxx: (str?, bool) = (generator++, generator.done);
xxx == (Some[str]("44"), false);

val yyy: (str?, bool) = (generator++, generator.done);
yyy == (Some[str]("8.4"), false);

val zzz: (str?, bool) = (generator++, generator.done);
zzz == (Some[str]("hellohello"), false);

val last: (str?, bool) = (generator++, generator.done);
last == (None[str](), true);

many.function++.calls().and()++.nexts.may++.be().chained()++;
```
