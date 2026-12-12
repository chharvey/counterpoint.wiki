# Field Permissions

Class fields may be declared with a permission keyword: `mut`, `guarded`, `veiled`, or `this`, or they may omit the keyword.

| Class Field Modifier(s) | Readable                                  | Writable                                  |
| ----------------------- | ----------------------------------------- | ------------------------------            |
| `public`                | in any scope                              | nowhere                                   |
| `public mut`            | in any scope                              | in any scope                              |
| `public guarded`        | in any scope                              | in any scope, but only on `this`          |
| `public veiled`         | in any scope, but only on `this`          | in any scope                              |
| `public this`           | in any scope, but only on `this`          | in any scope, but only on `this`          |
| `internal`              | within the package                        | nowhere                                   |
| `internal mut`          | within the package                        | within the package                        |
| `internal guarded`      | within the package                        | within the package, but only on `this`    |
| `internal veiled`       | within the package, but only on `this`    | within the package                        |
| `internal this`         | within the package, but only on `this`    | within the package, but only on `this`    |
| `private`               | within the class body                     | nowhere                                   |
| `private mut`           | within the class body                     | within the class body                     |
| `private guarded`       | within the class body                     | within the class body, but only on `this` |
| `private veiled`        | within the class body, but only on `this` | within the class body                     |
| `private this`          | within the class body, but only on `this` | within the class body, but only on `this` |

Interface fields may have `mut`, `writeonly`, or they may omit.

| Interface Field Modifier | Readable      | Writable     |
| ------------------------ | ------------- | ------------ |
| (no keyword)             | in any scope  | nowhere      |
| `writeonly`              | nowhere       | in any scope |
| `mut`                    | in any scope  | in any scope |



## Read-Only Fields
**Read-only fields** are declared without a permission modifier and are equivalent to record properties and read-only variables.
They may always be accessed (wherever they’re visible), and they cannot be reassigned.
```cpl
class Animal extends Object {
	%%% A read-only field. %%%
	public name: str;
	public new (name: str) {
		% field initializers in the constructor are allowed, but once initialized, they are read-only
		set this.name = name;
		set this.name = """{{name}}"""; %> MutabilityError: Reassignment of a read-only field.
	}
	public getName(): str {
		return this.name; % may be accessed on any object
	}
	public getOtherAnimalName(animal: Animal): str {
		return animal.name; % may be accessed on any object
	}
	public mut setName(new_name: str): void {
		set this.name = new_name; %> MutabilityError: Reassignment of a read-only field.
	}
	public setOtherAnimalName(animal: mut Animal, new_name: str): void {
		set animal.name = new_name; %> MutabilityError: Reassignment of a read-only field.
	}
}
val cat: mut Animal = Animal("Sprinkles");
assert cat.name == "Sprinkles"; % may be accessed
set cat.name = "Garbage";       %> MutabilityError: Reassignment of a read-only field.
```

Interfaces may also declare read-only fields.
If a class implements the interface, its implementing field must be read-only, [`guarded`](#guarded-fields), or [`mut`](#read-writable-fields).
```cpl
interface Animal extends Object {
	%%% A read-only field. %%%
	name: str;
}
class Cat extends Object impl Animal {
	public impl name: str;         % ok
	public impl guarded name: str; % also ok
	public impl mut name: str;     % also ok
}
```
`guarded` and `mut` are sufficient because they can be read, which is all that the interface specifies.



## Write-Only Fields
**Write-only fields** are declared with the `writeonly` keyword and *only interfaces* may declare them.
They may always be reassigned on mutable instances, and they cannot be accessed unless inside an implementation.
```cpl
interface Animal extends Object {
	writeonly name: str;
	%^ new keyword signifying write-only permissions
}
val cat: mut Animal = Cat("Sprinkles");
assert cat.name == "Sprinkles"; %> MutabilityError: Access of a write-only field.
set cat.name = "Garbage";       % may be reassigned on an instance (if mutable)
```
If a class implements the interface, its implementing field must be [`veiled`](#veiled-fields), or [`mut`](#read-writable-fields).
```cpl
class Cat extends Object impl Animal {
	public impl veiled name: str; % ok
	public impl mut name: str;    % also ok
}
```
`veiled` and `mut` are sufficient because they can be written to, which is all that the interface specifies.



## Read-Writable Fields
**Read-writable fields** are declared with the `mut` keyword and are equivalent to writable variables.
They may be accessed wherever they are visible, and reassigned wherever they are visible on mutable instances.
```cpl
class Animal extends Object {
	public mut name: str;
	%      ^ keyword signifying read-write permissions
	public new (name: str) {
		set this.name = name;
	}
	public getName(): str {
		return this.name; % may be accessed on any object
	}
	public getOtherAnimalName(animal: Animal): str {
		return animal.name; % may be accessed on any object
	}
	public mut setName(new_name: str): void {
		set this.name = new_name; % field may be reassigned within class body (in a mutating method)
	}
	public setOtherAnimalName(animal: mut Animal, new_name: str): void {
		set animal.name = new_name; % may be reassigned on an instance (if mutable)
	}
}
val cat: mut Animal = Animal("Sprinkles");
assert cat.name == "Sprinkles"; % may be accessed
set cat.name = "Garbage";       % may be reassigned on an instance (if mutable)
assert cat.name == "Garbage";
```

Interfaces may also declare `mut` fields.
If a class implements the interface, its implementing field must also be `mut`.



## Guarded Fields
**Guarded fields** are “publicly read-only, but read-writable with privilege”.
Fields marked `guarded` may be accessed anywhere they’re visible, but only reassigned on the `this` object
(in the class body or in any subclass).
```cpl
class open Animal extends Object {
	public guarded name: str = "";
	%      ^ new keyword signifying read permissions and privileged write permissions
	public getName(): str {
		return this.name; % may be accessed on any object
	}
	public getOtherAnimalName(animal: Animal): str {
		return animal.name; % may be accessed on any object
	}
	public open mut setName(new_name: str): void {
		set this.name = new_name; % may be reassigned, but only on `this` (and in a mutating method)
	}
	public setOtherAnimalName(animal: mut Animal, new_name: str): void {
		% may not be reassigned on another object
		set animal.name = new_name; %> MutabilityError: Reassignment of a read-only field.
	}
}
class Cat extends Animal {
	public override mut setName(new_name: str): void {
		set this.name = """{{new_name}}"""; % may be reassigned on `this` in subclass
	}
}
val cat: mut Animal = Animal("Sprinkles");
assert cat.name == "Sprinkles"; % may be accessed on an instance
set cat.name = "Garbage";       %> MutabilityError: Reassignment of a read-only field. (may not be reassigned on another object)
cat.setName("Garbage");         % methods are ok
```

Interfaces cannot declare `guarded` fields.



## Veiled Fields
**Veiled fields** are “publicly write-only, but read-writable with privilege”.
Fields marked `veiled` may be reassigned anywhere they’re visible, but only accessed on the `this` object
(in the class body or in any subclass).
```cpl
class open Animal extends Object {
	public veiled name: str = "";
	%      ^ new keyword signifying write permissions and privileged read permissions
	public open getName(): str {
		return this.name; % may be accessed, but only on `this` object
	}
	public getOtherAnimalName(animal: Animal): str {
		% may not be accessed on another object
		return animal.name; %> MutabilityError: Access of a write-only field.
	}
	public mut setName(new_name: str): void {
		set this.name = new_name; % may be reassigned on any object (if mutable)
	}
	public setOtherAnimalName(animal: mut Animal, new_name: str): void {
		set animal.name = new_name; % may be reassigned on any object (if mutable)
	}
}
class Cat extends Animal {
	public override getName(): str {
		return """{{this.name}}"""; % may be accessed on `this` in subclass
	}
}
val cat: mut Animal = Animal("Sprinkles");
assert cat.name == "Sprinkles";    %> MutabilityError: Access of a write-only field. (may not be accessed on another object)
set cat.name = "Garbage";          % may be reassigned on an instance (if mutable)
assert cat.getName() == "Garbage"; % methods are ok
```

Interfaces cannot declare `veiled` fields.



## This-Only Fields
**This-only fields** are “read-writable but only with privilege”.
Fields marked `this` can only be accessed and reassigned on the `this` object, anywhere they are visible.
```cpl
class open Animal extends Object {
	public this name: str;
	%      ^ new keyword signifying privileged read and write permissions
	public new (name: str) {
		set this.name = name;
	}
	public open getName(): str {
		return this.name; % may be accessed, but only on `this` object
	}
	public getOtherAnimalName(animal: Animal): str {
		% may not be accessed on another object
		return animal.name; %> MutabilityError: Access of a write-only field.
	}
	public open mut setName(new_name: str): void {
		set this.name = new_name; % may be reassigned, but only on `this` (and in a mutating method)
	}
	public setOtherAnimalName(animal: mut Animal, new_name: str): void {
		% may not be reassigned on another object
		set animal.name = new_name; %> MutabilityError: Reassignment of a read-only field.
	}
}
class Cat extends Animal {
	public override getName(): str {
		return """{{this.name}}"""; % may be accessed on `this` in subclass
	}
	public override mut setName(new_name: str): void {
		set this.name = """{{new_name}}"""; % may be reassigned on `this` in subclass
	}
}
val cat: mut Animal = Animal("Sprinkles");
assert cat.name == "Sprinkles";      %> MutabilityError: Access of a write-only field. (may not be accessed on another object)
set cat.name = "Garbage";            %> MutabilityError: Reassignment of a read-only field. (may not be reassigned on another object)
assert cat.getName() == "Sprinkles"; % methods are ok
cat.setName("Garbage");              % methods are ok
```
Interfaces cannot declare `this` fields.


### Note: “Only On `this`”
When `guarded`, `veiled`, and `this` fields say they can be operated “only on `this`”,
it means that the operation is applicable to the `this` literal, not just any variable of type `this`.
For example, a `private guarded` field may be accessed on a parameter of type `Cat`,
but may only be reassigned when on `this` itself.
```cpl
class Cat extends Object {
	private guarded name: str;
	public mut setName(new_name: str): void {
		print(this.name);         % readable on `this`
		set this.name = new_name; % writable on `this`

		val self: this = this;
		set self.name = new_name; % MutabilityError: Reassignment of a read-only field
		% (`self` is not literally `this`, even if it was initialized to `this`)
	}
	public getOtherCatName(cat: Cat): str {
		return cat.name; % readable on any object
	}
	public setOtherCatName(cat: mut this, new_name: str): void {
		print(cat.name);         % readable on an object of type `this`
		set cat.name = new_name; % MutabilityError: Reassignment of a read-only field.
		% (`cat` is not literally `this`, even if it is of type `this`)
	}
}
```
