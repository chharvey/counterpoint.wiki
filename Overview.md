This page is a quick overview of the Solid language. For details,
read the [Reference](../blob/dev/docs/reference/contents.md)
and the [Specification](../blob/dev/docs/spec/contents.md).

*Subsections containing “(FUTURE)” describe planned features that are not yet implemented.*



## Comments
```
% line comment (no line breaks)

%% block
comment, with
line breaks,
no nesting %%
```



## Declarations & Assignments


### Variables
```
let variable_name: TypeExpr = expr;

let unfixed reassignable: TypeExpr = expr;
reassignable = other_expr;

let `váriåblė nāmė`: TypeExpr = expr;
```


### Type Aliases
```
type TypeName = TypeExpr;
type `Typė Nāmė` = TypeExpr;
```



## Types


### Never
No values are assignable to the `never` type.


### Void (FUTURE)
```
let v: void = functionReturnsNothing()~~; % not an actual value
let empty: void = ();
```


### Atoms (FUTURE)
```
let a: .SINGLETON = .SINGLETON;
```


### Null
```
let n: null = null;
```

### Boolean
```
let unfixed b: bool = true;
b = false;
```


### Integer
```
let unfixed i: int = 42;
i = -42;
i = 42_000;

let bin:  int = \b10_1010;
let quad: int = \q222;
let oct:  int = \o52;
let hex:  int = \x2a;
let htd:  int = \z16; % hexatridecimal (base 36)
```


### Float
```
let unfixed f: float = 4.2;
f = 42.;
f = 0.42;
f = 42_000.0;
f = 4.00_000_2;
f = 6.28318e2;  % 628.318
f = 6.28318e-2; % 0.0314159
```


### String (FUTURE)

#### String Literals
```
let string: str = 'hello world';

let with_line_feed: str = 'hello
world'; % line feed is preserved

let with_line_continutation: str = 'hello\
world'; % line feed is converted to a space

let with_escapes = '
	- hello\sworld (space)
	- hello\tworld (tab)
	- hello\nworld (line feed)
	- hello\rworld (carriage return)
	- \'apostrophes\'
	- \% percent signs \%
	- \\ back-slashes \\
	- I \u{2764} (❤) Unicode
';

let with_instring_comments: str = '
	This is a string! % line comment ignored
	This is %% multiline
		comment ignored %% a string!
	Use \% to escape a percent sign.
';
```

#### String Templates
```
let template: str = '''hello world''';

let with_line_feed: str = '''hello
world''';

let no_line_continutation: str = '''hello\
world'''; % preserves backslash and line feed

let no_escapes: str = '''
	- \s \t \n \r do not escape
	- \' \% \\    do not escape
	- \u{2764}    does not escape
''';

let no_comments: str = '''
	% in-string line comments are *not* ignored!
	%% in-string multiline comments
		are *not* ignored! %%
''';

let h: str = 'Hello';
let w: str = 'world';
let unfixed interpolation: str =
	'''{{ h }}, {{ w }}!'''; % 'Hello, world!'
interpolation =
	'''7 * 3 * 2 is {{ 7 * 3 * 2 }}'''; % '7 * 3 * 2 is 42'

let unfixed interp_comment: str = '''
	This is {{ %% multiline comment ignored %% }} string content!
''';
interp_comment = '''
	This is {{ 'string' % line comment ignored
	}} content!
''';
```


### Object
```
let unfixed anything: obj = null;
anything = .FORTY_TWO;
anything = true;
anything = 42;
anything = 4.2e+1;
anything = 'forty-two';
```


### Unknown
```
let anything: obj = any_object;
let nothing: void = functionReturnsNothing()~~;
let unfixed literally_anything: unknown = anything;
literally_anything = nothing;
```



## Operators


### Type Operators
```
type Voidish      = T?;  % T | void % (FUTURE)
type Nullish      = T!;  % T | null
type Exceptionish = T*;  % T | Exception % (FUTURE)
type Promiseish   = T{}; % T | Promise<T> % (FUTURE)

type Intersection = A & B;
type Union        = A | B;
```


### Unary Operators
```
let is_falsy: bool = !a; % `true` iff `a` is `null`, `false`, of type `void`, or an exception
let is_empty: bool = ?a; % `true` iff `a` is falsy, a zero, or an empty string/collection

let affirm: int | float = +a; % the value of a numeric value, or the length/size of a string/collection
let negate: int | float = -a; % negates a numeric value only

let `await`: unknown = a~~; % FUTURE
```


### Binary Arithmetic
```
let addition:       int | float = a + b;
let subtraction:    int | float = a - b;
let multiplication: int | float = a * b;
let division:       int | float = a / b;
let expenontiation: int | float = a ^ b;

3   / 2 == 1;
3.0 / 2 == 1.5;

3.0 / 0; % error

4   ^ -2 == 0;
4.0 ^ -2 == 0.0625;

-3  ^ 2  == 9;
-(3 ^ 2) == -9;

a ^ b ^ c == a ^ (b ^ c);
```


### Binary Comparative
```
let less_than:     bool = a < b;
let less_or_equal: bool = a <= b;
let not_less:      bool = a !< b;

let greater_than:     bool = a > b;
let greater_or_equal: bool = a >= b;
let not_greater:      bool = a !> b;
```


### Binary Equality
```
let equality:    bool = a == b;
let inequality:  bool = a != b;
let identity:    bool = a is b;
let nonidentity: bool = a isnt b;

0   ==   -0;
0   is   -0;
0.0 ==   -0.0;
0.0 isnt -0.0;
42  ==   42.0;
42  isnt 42.0;
''  ==   '';
''  is   ''; % new strings reuse memory

let instanceof:    bool = a :: b; % (FUTURE)
let notinstanceof: bool = a !: b; % (FUTURE)
```


### Binary Logical
```
let and:  obj  = a && b; % short-circuits
let nand: bool = a !& b;
let or:   obj  = a || b; % short-circuits
let nor:  bool = a !| b;
```


### Binary Pipe (FUTURE)
```
let pipe:   bool = a |> b; % `b.(a)`, but evaluates `a` before `b`
let `then`: bool = a ~> b;
```


### Conditional Expression
```
let conditional: obj = if a then b else c; % short-circuits
```


### Augmentation & Punning for Variable Reassignment (FUTURE)
```
let x: int = 42;

x  += expr, % x = x +  (expr)
x &&= expr, % x = x && (expr) % short-circuits
x ||= expr, % x = x || (expr) % short-circuits

x++; % x += 1
x**; % x *= 2

x  = $; % x  = x
x += $; % x += x
```



## Data Structures (FUTURE)


### Tuples
```
let tuple: [int, float, str] = [3, 4.0, 'five'];
let a: int   = tuple.0; % 3
let b: float = tuple.1; % 4.0
let c: str   = tuple.2; % 'five'

tuple.0  == tuple.[0];
tuple.1  == tuple.[3 - 2];
tuple.-3 == tuple.[0];
tuple.-2 == tuple.[1];
tuple.3;  % invalid
tuple.-4; % invalid

[3, 4.0, 'five'] ==   [3, 4.0, 'five']; % equal
[3, 4.0, 'five'] isnt [3, 4.0, 'five']; % but not referentially identical
tuple == tuple;
tuple is tuple; % a pointer is always referentially identical to itself
```


### Records
```
let record: [
	alpha:   int,
	bravo:   float,
	charlie: str,
] = [
	alpha=   3,
	bravo=   4.0,
	charlie= 'five',
];
let a: int   = record.alpha;   % 3
let b: float = record.bravo;   % 4.0
let c: str   = record.charlie; % 'five'
record.charles; % invalid

let delta: int = 16;
let record1: [delta: int] = [delta= 32];
let record2: [delta: int] = [delta= delta]; % outer `delta`
delta   == 16;
record1 == [delta= 32];
record2 == [delta= 16];

let record: [echo: bool] = [
	echo= true,
	echo= false, % override
];
record  == [echo= false];
+record == 1; % size
```


### Mappings
```
let mapping: obj = [
	1        |-> 'who',
	2, '2nd' |-> ['what'],
	1 + 2    |-> [i = ['don’t' |-> 'know']],
];
+mapping == 4; % size

mapping.get(1)~~    == 'who';
mapping.get(2)~~    == mapping.get('2nd')~~;
mapping.get(3)~~!.i == ['don’t' |-> 'know'];
```


### Mutable Types
```
let tuple: mutable [int, float, str] = [3, 4.0, 'five'];
tuple.0 = 6;
tuple == [6, 4.0, 'five'];

let record: mutable [
	alpha:   int,
	bravo:   float,
	charlie: str,
] = [
	alpha   = 3,
	bravo   = 4.0,
	charlie = 'five',
];
record.alpha = 6;
record == [
	alpha   = 6,
	bravo   = 4.0,
	charlie = 'five',
];
```


### Constant Collections
```
[3,  4.0, 'five']  isnt [3,  4.0, 'five'];  % regular collections allocate new memory
[/3, 4.0, 'five'/] is   [/3, 4.0, 'five'/]; % constant collections reuse memory (like strings)
[3,  4.0, 'five']  ==   [/3, 4.0, 'five'/]; % have the same items

[/alpha= 5/]       is [/alpha= [/3/].0 + 2/];
[/21 * 2 |-> 42./] is [/42 |-> 4.2e+1/];

[/my_var, [3]/]; % ill-formed (cannot contain variables or regular collections)
let tuple: mutable [int, float, str] = [/3, 4.0, 'five'/]; % invalid (cannot be mutable)
```



## Blocks (FUTURE)


### Conditional Statements
```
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

unless expression then {
	run_if_false;
} else {
	run_otherwise;
};

unless expression then {
	run_if_false_then_exit;
} else unless expression2 then {
	run_if_false_then_exit;
} else {
	run_otherwise;
};
```


### While Loops
```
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
```
for index from start to end by incr do {
	'run while `index` is >= `start` and < `end`,
	increasing `index` by `incr` each iteration,
	and re-evaluating `end` each time.';
};

for index from start to end do {
	'run while `index` is >= `start` and < `end`,
	incrementing `index` by 1 each iteration,
	and re-evaluating `end` each time.';
};

for index in 1..10 do {
	'run while `index` is >= 1 and < 10,
	incrementing `index` by 1 each iteration.';
};
```



## Functions & Promises (FUTURE)
```
func myFunction(x: int, y: float, z: str): bool {
	return true;
}

let promise: {bool} = myFunction.(42, 4.2, '0.42');
promise != true;

let `await`: bool = promise~~;
`await` == true;

let call_and_await: bool = myFunction.(42, 4.2, '0.42')~~;
call_and_await == true;

many.function~~.calls.().and.()~~.awaits.may~~.be.().chained.()~~;
```
```
func implicitReturn(x: int, y: float, z: str): bool => true;
```
```
let my_lambda: (int, float, str) -> {bool} = (x, y, z) { return true; };
let implicit_return: (int, float, str) -> {bool} = (x, y, z) => true;
```


### Optional Parameters
```
func myFunction(
	required: int,
	optional1: int = default1,
	optional2: int = default2,
	optional3: int = default3,
): void {
	required;  % int
	optional1; % int
	optional2; % int
	optional3; % int
}
% typeof myFunction == '(int, optional1: int, optional2: int, optional3: int) -> {void}'

myFunction.(a)~~;                                % `myFunction.(a, default1, default2, default3)~~`
myFunction.(a, b)~~;                             % `myFunction.(a, b, default2, default3)~~`
myFunction.(a, b, optional2= c)~~;               % `myFunction.(a, b, c, default3)~~`
myFunction.(a, b, optional3= d)~~;               % `myFunction.(a, b, default2, d)~~`, but evaluates `d` before `default2`
myFunction.(a, b, optional1= c)~~;               % `myFunction.(a, c, default2, default3)~~`, but evaluates `b` before `c`, then discards `b`
myFunction.(a, b, optional3= d, optional2= c)~~; % `myFunction.(a, b, c, d)~~`, but evaluates `d` before `c`
```
```
func myFunWithAliases(required: int, optional1 as $: int = default1, optional2 as opt2: int = default2): void {
	required;  % int
	optional1; % int
	optional2; %> ReferenceError
	opt2;      % int
}
% typeof myFunWithAliases == '(int, optional1: int, optional2: int) -> {void}'
```
