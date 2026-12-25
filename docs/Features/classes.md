# Classes

Classes bundle fields and methods behind an instance boundary. A class is a named object you instantiate with `Name()` (or the equivalent `Name::new()`); members are private by default and `global` makes them part of the public surface.

## Defining a class

```gaug
class Animal -> (
    var name = "";                       # private field
    global var legs = 4;                 # public field

    global func speak() -> (
        print(this.name + " makes a sound");
    );

    func describe() -> (                  # private method - inside only
        return this.name;
    );
);

var a = Animal();
a.speak();          # public method call
a.legs = 6;         # public field write
# a.describe();     # error: private members don't exist on the instance
```

`this.name` reaches instance state inside methods; fields also resolve bare (`name` works the same way inside the class body). Class bodies can contain `var`, `const`, `func`, and `cmethod` members, all with `>>>` type annotations.

`global` members are also callable **on the class itself**, not just on instances - `Counter.bump()` invokes the method with `this` bound to the class object, so `global` fields act as class-level state. Private members stay unreachable from outside in both forms.

## Constructors: `cmethod this::init`

`this::init` runs when the class is instantiated, with the constructor arguments:

```gaug
class Dog extends Animal -> (
    cmethod this::init(n: string) -> (
        this.name = n;
    );

    override global func speak() -> (
        print(this.name + " woofs");
    );
);

var d = Dog("rex");     # init runs, d.name == "rex"
d.speak();              # rex woofs
```

Without an `init`, `Name()` takes no arguments.

`Name::new(...)` is an equivalent constructor spelling - it runs the same `this::init` dispatch and produces identical instances:

```gaug
var d = Dog::new("rex");    # same as Dog("rex")
```

Calling `::new` on anything that isn't a class definition is a runtime error (`'::new' requires a class`).

## Inheritance

`extends` pulls in the parent's members. A child method that redefines a parent method **must** say `override` - silently shadowing is a compile error, which keeps hierarchies honest:

```gaug
class Entity -> (
    var health >>> int = 100;

    global func takeDamage(amount: int) -> (
        health -= amount;
    );

    global func getHealth() -> ( return health; );
);

class Player extends Entity -> (
    var username >>> string = "User123";

    override global func takeDamage(amount: int) -> (
        health -= amount * 1.1;         # inherited field, child logic
    );
);

var p = Player();
p.takeDamage(10);
print(p.getHealth());     # 89
```

`super` inside a method refers to the parent class object - the way to reach parent state or behavior explicitly. Overriding a method the parent doesn't have is also an error.

## Interfaces: `implements`

A `type` with method/field signatures can be implemented by a class:

```gaug
type new Save -> (
    func hello();
    var test2 >>> string;
);

class Impls -> (
    implements Save;
    global func hello() -> ();
    global var test2 = "hello";
);
```

## `cmethod` - instance-bound methods

`cmethod this::name()` defines a method bound to the instance itself. The built-in names are the hooks:

| cmethod | Called by |
|---|---|
| `this::init(...)` | `Name(...)` construction |
| `this::stringify()` | `stringify(x)`, `"{x}"` interpolation, `print` |
| `this::numberify()` | `numberify(x)` |
| `this::integerify()` | `integerify(x)` |
| `this::floatify()` | `floatify(x)` |
| `this::booleanify()` | `booleanify(x)`, truthiness |
| `this::nequal(other)` | `~=` comparisons |
| `this::changed(prop, old, new)` | field writes (observers) |

```gaug
class Shape -> (
    cmethod this::stringify() -> ( return "Shape"; );
);

class Circle extends Shape -> (
    var radius = 1;
    cmethod this::init(r: number) -> ( this.radius = r; );
    override cmethod this::stringify() -> (
        return "Circle(r=" + this.radius + ")";
    );
);

var c = Circle(5);
print(stringify(c));      # Circle(r=5)
print("{c}");              # Circle(r=5) - interpolation uses it too
```

## Reflection: `::getMethods()`

Every instance exposes its members as a dictionary via `::getMethods()` - each entry reports `"variable"` or `"function"`:

```gaug
var methods = t::getMethods();
print(methods.health.type);    # variable
print(methods.speak.type);     # function
```

## Dictionaries as objects

A dict can carry methods too - `Object.alive() -> (...)` stores a function on the dict and binds `this` on call. Useful for object-shaped data that isn't a full class:

```gaug
var obj = {("hp") = 10};
obj.describe() -> ( return "hp=" + this<"hp">; );
print(obj.describe());   # hp=10
```

## Rules that bite

- **Private is private** - non-`global` members error when touched from outside.
- **`override` is mandatory** for redefining inherited methods; omitting it is a compile error, as is overriding something that doesn't exist.
- **Instances are reference types** - `var b = a` shares the object; there's no copy-on-assign for classes.
- **cmethods are immutable** once defined - you can't reassign `this::init` on an instance.
