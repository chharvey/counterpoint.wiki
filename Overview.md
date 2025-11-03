This page is a quick overview of the Solid language. For details,
read the [Reference](../blob/dev/docs/reference/contents.md)
and the [Specification](../blob/dev/docs/spec/contents.md).

*Subsections containing “(FUTURE)” describe planned features that are not yet implemented.*



## Comments
```cp
% line comment (no line breaks)

%% block
comment, with
line breaks,
no nesting %%
```



## Declarations & Assignments


### Variables
```cp
let variable_name: TypeExpr = expr;

let var reassignable: TypeExpr = expr;
set reassignable = other_expr;

let 'váriåblė nāmė': TypeExpr = expr;

let optional_variable?: TypeExpr;
optional_variable == null; %== true
set optional_variable = expr;
set optional_variable = null; %> Error
```


### Type Aliases
```cp
type TypeName = TypeExpr;
type 'Typė Nāmė' = TypeExpr;
```



## Types


### Nothing
```cp
functionThrows.(); % never completes execution; throws an error

let n: nothing = {
	throw Exception.("n is never assigned");
};
```


### Null
```cp
let n: null = null;
```


### Boolean
```cp
let var b: bool = true;
set b = false;
```


### Symbols
```cp
let var a: sym = @my_symbol;
set a = @your_symbol;
let b: @symbol = @symbol;
let c: @'quóted-sym!' = @'quóted-sym!';
```


### Natural (FUTURE)
```cp
let var n: nat = +42;
set n = +42_000;
set n = +-42; %> TypeError

let bin:  nat = +\b10_1010;
let quad: nat = +\q222;
let sex:  nat = +\s110;
let oct:  nat = +\o52;
let hex:  nat = +\x2a;
let htd:  nat = +\z16; % hexatridecimal (base 36)
```


### Integer
```cp
let var i: int = 42;
set i = -42;
set i = 42_000;

let bin:  int = \b10_1010;
let quad: int = \q222;
let sex:  int = \s110;
let oct:  int = \o52;
let hex:  int = \x2a;
let htd:  int = \z16; % hexatridecimal (base 36)
```


### Float
```cp
let var f: float = 4.2;
set f = 0.42;
set f = 42_000.0;
set f = 4.00_000_2;
set f = 6.28318e2;  % 628.318
set f = 6.28318e-2; % 0.0628318
```


### Decimal (FUTURE)
```cp
let var d: dec = 4.2d;
set d = 0.42d;
set d = 42_000.0d;
set d = 4.00_000_2d;
set d = 6.28318e3d;  % 6283.18d
set d = 6.28318e-3d; % 0.00628318d
```


### String

#### String Literals
```cp
let string: str = "hello world";

let with_line_feed: str = "line feed is
preserved";

let with_line_continutation: str = "line feed is\
converted to a space";

let with_escapes: str = "
	- hello\sworld (space)
	- hello\tworld (tab)
	- hello\nworld (line feed)
	- hello\rworld (carriage return)
	- \'apostrophes\'
	- \% percent signs \%
	- \\ back-slashes \\
	- I \u{2764} (❤) Unicode
";

let with_instring_comments: str = "
	This is a string! % line comment ignored
	This is %% multiline
		comment ignored %% a string!
	Use \% to escape a percent sign.
";
```

#### String Templates
```cp
let template: str = """hello world""";

let with_line_feed: str = """line feed is
preserved""";

let no_line_continutation: str = """backslash and line feed are\
both preserved""";

let no_escapes: str = """
	- \s \t \n \r do not escape
	- \' \% \\    do not escape
	- \u{2764}    does not escape
""";

let no_comments: str = """
	% in-string line comments are *not* ignored!
	%% in-string multiline comments
		are *not* ignored! %%
""";

let h: str = "Hello";
let w: str = "world";
let var interpolation: str =
	"""{{ h }}, {{ w }}!"""; % "Hello, world!"
set interpolation =
	"""7 * 3 * 2 is {{ 7 * 3 * 2 }}"""; % "7 * 3 * 2 is 42"
set interpolation =
	"""empty {{}} interpolation"""; % "empty  interpolation"

let var interp_comment: str = """
	This is {{ %% multiline comment ignored %% }} string content!
""";
set interp_comment = """
	This is {{ % line comment ignored
	}} string content!
""";
```


### Object
```cp
let var some_reference_object: Object = List.<null>((null,));
set some_reference_object = List.<sym>((@forty_two,));
set some_reference_object = List.<bool>((true,));
set some_reference_object = List.<nat>((+42,));
set some_reference_object = List.<int>((42,));
set some_reference_object = List.<float>((4.2e+1,));
set some_reference_object = List.<str>(("forty-two",));
```


### Anything
```cp
let var some_value: anything = null;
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
```cp
type MaybeOf       = T?; % Maybe.<T>     % (FUTURE)
type ResultOf      = T!; % Result.<T>    % (FUTURE)
type GeneratorOf   = T*; % Generator.<T> % (FUTURE)
type PromiseOf     = T^; % Promise.<T>   % (FUTURE)

type Intersection       = A & B;
type Union              = A | B;

type MutableOf = mut T; % allows mutations, state changes
```


### Unary Operators
```cp
let is_falsy: bool = !a; % `true` iff `a` is `null`, `false`, or an instance of `Exception` or `None` or `Fail`
let is_empty: bool = ?a; % `true` iff `a` is falsy, a zero, or an empty string/collection

let affirm: int | float = +a; % the value of a numeric value, otherwise no-op
let negate: int | float = -a; % negates a numeric value only

let convert_to_nat:   nat   = nat   any_numeric_value; % (FUTURE)
let convert_to_int:   int   = int   any_numeric_value;
let convert_to_float: float = float any_numeric_value;
let convert_to_dec:   dec   = dec   any_numeric_value; % (FUTURE)

let 'await': anything = a~~; % (FUTURE)
let next:    anything = a++; % (FUTURE)
```


### Claims and Casts (FUTURE)
```cp
interface nominal Cat extends Animal {
	name: str;
	meow(): void;
}
type MockCat = (name: str, meow: () => void);

claim my_cat: Cat;

let type_claim_only: MockCat | str = my_cat as <MockCat | str>;

let upcast:         Animal       = my_cat as Animal;
let throws:         nothing      = my_cat as Dog; %> Error
let cast_to_maybe:  Maybe.<Dog>  = my_cat as? Dog;
let cast_to_result: Result.<Dog> = my_cat as! Dog;

cast_to_maybe  == None.<Dog>(); %== true
cast_to_result == Fail.<Dog>(); %== true

(my_cat as? Animal) is Some; %== true
(my_cat as! Animal) is Ok;   %== true

let unwrap_maybe:  int = Some.<int>(42)~?;
let unwrap_maybe:  int = None.<int>()~?; %> Error
let unwrap_result: int = Ok.<int>(42)~!;
let unwrap_result: int = Fail.<int>()~!; %> Error
```


### Binary Arithmetic
```cp
let addition:       nat | int | float | dec = a + b;
let subtraction:    nat | int | float | dec = a - b;
let multiplication: nat | int | float | dec = a * b;
let division:       nat | int | float | dec = a / b;
let expenontiation: nat | int | float | dec = a ^ b;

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
```cp
let less_than:     bool = a < b;
let less_or_equal: bool = a <= b;
let not_less:      bool = a !< b;

let greater_than:     bool = a > b;
let greater_or_equal: bool = a >= b;
let not_greater:      bool = a !> b;

let instanceof:    bool = a is b;   % (FUTURE)
let notinstanceof: bool = a isnt b; % (FUTURE)
```


### Binary Equality
```cp
let identity:    bool = a === b;
let nonidentity: bool = a !== b;
let equality:    bool = a == b;
let inequality:  bool = a != b;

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
```cp
let and:  obj  = a && b; % short-circuits
let nand: bool = a !& b;
let or:   obj  = a || b; % short-circuits
let nor:  bool = a !| b;
```


### Binary Pipe (FUTURE)
```cp
let pipe:   bool = a |> b; % `b.(a)`, but evaluates `a` before `b`
let 'then': bool = a ~> b;
```


### Conditional Expression
```cp
let conditional: obj = if a then b else c; % short-circuits
```


### Augmentation for Variable Reassignment (FUTURE)
```cp
let x: int = 42;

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
```cp
let tuple: (int, float, str) = (3, 4.0, "five");
let a: int   = tuple.0; % 3
let b: float = tuple.1; % 4.0
let c: str   = tuple.2; % "five"

tuple.-3 == tuple.0;
tuple.-2 == tuple.1;
tuple.3;  % TypeError
tuple.-4; % TypeError

(3, 4.0, "five") ==  (3, 4.0, "five"); % equal by component
(3, 4.0, "five") === (3, 4.0, "five"); % also identical by value
tuple ==  tuple;
tuple === tuple;

let tuple_with_one_entry_must_have_comma: (int,) = (42,);
```


### Records
```cp
let record: (
	alpha:   int,
	bravo:   float,
	charlie: str,
) = (
	alpha=   3,
	bravo=   4.0,
	charlie= "five",
);
let a: int   = record.alpha;   % 3
let b: float = record.bravo;   % 4.0
let c: str   = record.charlie; % "five"
record.charles; % TypeError

(a= 3, b= 4.0, c= "five") ==  (b= 4.0, a= 3, c= "five"); % equal by component
(a= 3, b= 4.0, c= "five") === (a= 3, c= "five", b= 4.0); % also identical by value
record ==  record;
record === record;

let delta: int = 16;
let record1: (delta: int) = (delta= 32);
let record2: (delta: int) = (delta= delta); % outer `delta`
delta   == 16;
record1 == (delta= 32);
record2 == (delta= 16);

let record: (
	dupe_key: bool,
	dupe_key: true | false, %> Error
) = (
	dupe_key= true,
	dupe_key= false, %> Error
);

let override_count: (count: int) = (count= 2);
override_count.count == 2; % not size
```

#### Punning for Record Properties (FUTURE)
```cp
let x: int = 42;

(
	y= 43,
	x$,    % x= x
);
```


### Lists
```cp
let list_constructor: List.<int | float | str> = List.<int | float | str>((3, 4.0, "five"));
let list:             [int | float | str]      = [3, 4.0, "five"];

let a: int | float | str = list.[0]; % 3
let b: int | float | str = list.[1]; % 4.0
let c: int | float | str = list.[2]; % "five"
list.count == 3; % size

[3, 4.0, "five"] ==  [3, 4.0, "five"]; % equal by component
[3, 4.0, "five"] !== [3, 4.0, "five"]; % but not referentially identical
list ==  list;
list === list; % a pointer is always referentially identical to itself
```


### Dicts
```cp
let dict_constructor: Dict.<int | float | str> = Dict.<int | float | str>((
	alpha=   3,
	bravo=   4.0,
	charlie= "five",
));
let dict: [: int | float | str] = [
	alpha=   3,
	bravo=   4.0,
	charlie= "five",
];

let a: int | float | str = dict.[@alpha];   % 3
let b: int | float | str = dict.[@bravo];   % 4.0
let c: int | float | str = dict.[@charlie]; % "five"
dict.count == 3; % size

[a= 3, b= 4.0, c= "five"] ==  [a= 3, b= 4.0, c= "five"]; % equal by component
[a= 3, b= 4.0, c= "five"] !== [a= 3, b= 4.0, c= "five"]; % but not referentially identical
dict ==  dict;
dict === dict; % a pointer is always referentially identical to itself
```


### Sets
```cp
let set_constructor: Set.<int | float | str> = Set.<int | float | str>((3, 4.0, "five"));
let 'set':           {int | float | str}     = {3, 4.0, "five"};

'set'.[3];   %== true
'set'.[4.0]; %== true
'set'.[5];   %== false
'set'.count; %== 3

{3, 4.0, "five"} ==  {3, 4.0, "five"}; % equal by component
{3, 4.0, "five"} !== {3, 4.0, "five"}; % but not referentially identical
```


### Maps
```cp

let map_constructor: Map.<int | str, str | (str,) | (i: Map.<str, str>)> = Map.<int | str, str | (str,) | (i: Map.<str, str>)>((
	(1,     "who"),
	("2nd", ("what",)),
	(1 + 2, (i= Map.<str, str>((("don’t", "know"))))),
));
let map: {int | str -> str | (str,) | (i: {str -> str})} = {
	1     -> "who",
	"2nd" -> ("what",),
	1 + 2 -> (i= {"don’t" -> "know"}),
};

map.[1]       == "who";
map.["2nd"].0 == "what";
map.[3].i     == {"don’t" -> "know"};
map.count; %== 3

map ==  map_constructor; % equal by component
map !== map_constructor; % but not referentially identical
```



## Algebraic Data Types (FUTURE)


### Maybe
```cp
let var x: Maybe.<int> = Some.<int>(42);
let shorthand_x: int? = x; % `Maybe.<int>`
let y: Maybe.<int> = x.then.(\(value) => value + 1);
y == Some.<int>(43); %== true
!!y;                 %== true

set x = None.<int>();
let z: Maybe.<int> = x.then.(\(value) => value + 1);
z == None.<int>(); %== true
z === x;           %== false
!!z;               %== false

let var cat: Maybe.<Cat> = Some.<Cat>(Cat.("Sprinkles"));
cat.name;  %> Error
cat?.name; %== "Sprinkles"

set cat = None.<Cat>();
cat?.name == None.<str>(); %== true
```


### Result
```cp
let var x: Result.<int> = Ok.<int>(42);
let shorthand_x: int! = x; % `Result.<int>`
let y: Result.<int> = x.then.(\(value) => value + 1);
y == Ok.<int>(43); %== true
!!y;               %== true

set x = Fail.<int>("err!");
let z: Result.<int> = x.then.(\(value) => value + 1);
z == Fail.<int>("err!"); %== true
z === x;                 %== false
!!z;                     %== false

let var cat: Result.<Cat> = Ok.<Cat>(Cat.("Sprinkles"));
cat.name;  %> Error
cat!.name; %== "Sprinkles"

set cat = Fail.<Cat>("err!");
cat!.name == Fail.<str>("err!"); %== true
```


### Mutable Types
```cp
let list: mut [int | float | str] = [3, 4.0, "five"];
set list.[0] = "three";
list == ["three", 4.0, "five"];

let dict: mut [: int | float | str] = [
	alpha=   3,
	bravo=   4.0,
	charlie= "five",
];
set dict.[@alpha] = "three";
dict == [
	alpha=   "three",
	bravo=   4.0,
	charlie= "five",
];
```


### Optional Entries
```cp
let tuple: (int, float, ?:str) = (3, 4.0);
let nullish_string: str | null = tuple.2;

let record: (
	alpha?:  int,
	bravo:   float,
	charlie: str,
) = (
	bravo=   4.0,
	charlie= "five",
);
let nullish_int: int | null = record.alpha;
```



## Blocks (FUTURE)


### Conditional Statements
```cp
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
```cp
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
```cp
for index from start to end by incr do {
	"run while `index` is >= `start` and < `end`,
	increasing `index` by `incr` each iteration,
	and re-evaluating `end` each time.";
};

for index from start to end do {
	"run while `index` is >= `start` and < `end`,
	incrementing `index` by 1 each iteration,
	and re-evaluating `end` each time.";
};

for index in 1..10 do {
	"run while `index` is >= 1 and < 10,
	incrementing `index` by 1 each iteration.";
};

for item: T of iterable do {
	"run for each item in the iterable…
	could be a tuple, list, set, or generator.";
};
```


### Block Expressions
```cp
let var counter: int = 0;

let expr: str = {
	let message: str = "value";
	set counter += 1;
	message;
};
counter == 1;
expr == "value";
```



## Functions (FUTURE)
```cp
function my_function(x: int, y: float, z: str): bool {
	return true;
}
function func_implicit_return(x: int, y: float, z: str): bool
	=> true;

let result:     bool = my_function.(42, 4.2, "0.42");
let call_named: bool = my_function.(42, z= "0.42", y= 4.2);

function return_void(): void {
	print.("void function returns, but returns no value.");
	return;
}
let cannot_assign_void_function_call: void     = return_void.(); %> Error
let cannot_assign_void_function_call: anything = return_void.(); %> Error

function throws(): nothing {
	throw Error.("function doesn’t even return at all.");
}

function overloaded(x: int): void {
	return print.("overload 1");
}
function overloaded(y: int): void {
	return print.("overload 2");
}
function overloaded(z: str): void {
	return print.("overload 3");
}
overloaded.(0);    %> "overload 1"
overloaded.(x= 1); %> "overload 1"
overloaded.(y= 1); %> "overload 2"
overloaded.("10"); %> "overload 3"

let my_lambda: \(int, float, str) => bool = \(x, y, z) { return true; };
let lambda_implicit_return: \(int, float, str) => bool = \(x, y, z) => true;

function higher_order_function(fn: \() => bool): void {
	fn; % lambdas can be referenced uncalled
	let b: bool = fn.();
}
let higher_order_lambda: \(\() => bool) => void = higher_order_function; %> Error: uncalled named function
```


### Named Parameters & Arguments
```cp
function named_params(x: int, y: float, z: str): bool { return true; }
named_params.(x= 42, y= 4.2, z= "0.42"); % valid
named_params.(42, 4.2, "0.42");          % also valid

let lambda_named_params: \(x: int, y: float, z: str) => bool = \(x, y, z) { return true; };
lambda_named_params.(x= 42, y= 4.2, z= "0.42"); % valid
lambda_named_params.(42, 4.2, "0.42");          % also valid

function named_aliases(x= a: int, y= b: float, z= c: str): bool {
	x; y; z; %> ReferenceErrors
	a; b; c; % valid
	return true;
};
named_aliases.(x= 42, y= 4.2, z= "0.42"); % valid
named_aliases.(a= 42, b= 4.2, c= "0.42"); % invalid!

let lambda_named_aliases: \(x: int, y: float, z: str) => bool = \(x= a, y= b, z= c) {
	x; y; z; %> ReferenceErrors
	a; b; c; % valid
	return true;
};
lambda_named_aliases.(x= 42, y= 4.2, z= "0.42"); % valid
lambda_named_aliases.(a= 42, b= 4.2, c= "0.42"); % invalid!

let lambda_unnamed: \(int, float, str) => bool = \(x, y, z) { return true; };
lambda_unnamed.(42, 4.2, "0.42");          % valid
lambda_unnamed.(x= 42, y= 4.2, z= "0.42"); % invalid!
```


### Punning for Funcion Calls
```cp
let x: int = 42;

f.(
	44,
	y= 43,
	x$,    % x= x
);
```


### Optional Parameters
```cp
function myFunction(
	required: int,
	optional1: int = default1,
	optional2: int = default2,
	optional3= opt3: int ?= default3,
): void {
	required;  % int
	optional1; % int
	optional2; % int
	optional3; %> ReferenceError
	opt3;      % int
}
% typeof myFunction == "(required: int, optional1?: int, optional2?: int, optional3?: int) => void"

myFunction.(a);                                % `myFunction.(a, default1, default2, default3)`
myFunction.(a, b);                             % `myFunction.(a, b, default2, default3)`
myFunction.(a, b, optional2= c);               % `myFunction.(a, b, c, default3)`
myFunction.(a, b, optional3= d);               % `myFunction.(a, b, default2, d)`, but evaluates `d` before `default2`
myFunction.(a, b, optional1= c);               % `myFunction.(a, c, default2, default3)`, but evaluates `b` before `c`, then discards `b`
myFunction.(a, b, optional3= d, optional2= c); % `myFunction.(a, b, c, d)`, but evaluates `d` before `c`
```


### Async Calls
```cp
function my_function(x: int, y: float, z: str): bool {
	return true;
}

let promise: Promise.<bool> = my_function...(42, 4.2, "0.42");

let promise_shorthand: bool^ = promise; %: Promise.<bool>

promise != true;
let awaited: bool = promise~~;
awaited == true;

let call_and_await: bool = my_function...(42, 4.2, "0.42")~~;
call_and_await == true;

many.function~~.calls.().and...()~~.awaits.may~~.be...().chained.()~~;
```



## Type Functions (FUTURE)
```cp
typefunc Box<T> => (value: T);
type S = Box.<int>;
type R = Box.<T= int>;

typefunc Or.<A, B= Bravo ?= null> = A | Bravo;
type U = Or.<int>;              %: int | null
type V = Or.<B= float, A= int>; %: int | float
```



## Generators (FUTURE)
```cp
let generator: Generator.<str> = Generator.<str>(\('yield', 'return') {
	let xx: int = 42 + 2;
	'yield'.("""{{ xx }}""");

	let yy: float = 4.2 * 2.0;
	'yield'.("""{{ yy }}""");

	'yield'.("""{{ "hello" }}{{ "hello" }}""");

	'return'.();
});

let generator_shorthand: str* = generator; %: Generator.<str>

let xxx: (str?, bool) = (generator++, generator.done);
xxx == (Some.<str>("44"), false);

let yyy: (str?, bool) = (generator++, generator.done);
yyy == (Some.<str>("8.4"), false);

let zzz: (str?, bool) = (generator++, generator.done);
zzz == (Some.<str>("hellohello"), false);

let last: (str?, bool) = (generator++, generator.done);
last == (None.<str>(), true);

many.function++.calls.().and.()++.nexts.may++.be.().chained.()++;
```
