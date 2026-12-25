# Types

Gaug is dynamically typed: every value carries its type at run time, and the same variable can hold anything. What the type system adds is *checking* - annotations, a typechecker that runs at compile time, named types, generics, and strict types that validate values when they are assigned.

## Values

The primitive types are `number`, `string`, `boolean`, `null`, `list`, `dict`, `function`, `task`, and `buffer` (from `runtime.bytes`).

```gaug
var n = 42;             # number - all numbers are doubles
var s = "hello";        # string - double or single quotes
var b = true;           # boolean
var z = null;           # null - the absence of a value
var l = [1, "two", 3.0];# list - mixed types allowed
var d = {("k") = 1};    # dict - key-value pairs
var f = (x) -> ( return x; );   # function - a first-class value
```

`type(x)` returns the type name; `supertype(x)` also recognizes user-defined types.

## Strings and interpolation

Strings interpolate `{expr}` directly - no concatenation needed:

```gaug
var name = "World";
var score = 42;
print("Hello {name}, score is {score}!");   # Hello World, score is 42!
```

Write `{{` and `}}` for literal braces. The expression inside `{...}` cannot contain the same quote character as the surrounding string.

## Lists

Lists are ordered, zero-indexed collections. They read and write with `[]`:

```gaug
var l = [10, 20, 30];
print(l[0]);        # 10
l[1] = 99;
l[2] += 1;          # compound assignment works on indices
print(l);           # [10, 99, 31]

for x in l ( print(x); );    # iterate every element
```

`list.new()`, `list.filled(n, v)`, `list.push`, `list.get`, `list.len`, and friends are in the [list library](../Libraries/list-library). Out-of-range indexing is a runtime error - the error message tells you the valid range.

## Dictionaries

Dictionaries are the workhorse: keyed entries of any type, created with `{("key") = value}` pairs or plain `{v1, v2}` lists of values. Entries are read and written with `<"key">` - not `[]`:

```gaug
var config = {
    ("host") = "localhost";
    ("port") = 8080;
    const ("version") = "1.0";    # const entries can't be reassigned
};

print(config<"host">);      # localhost
config<"port"> = 9090;
config<"debug"> = true;     # new keys are created on write
```

`dict.set`, `dict.has`, `dict.keys`, `dict.values`, `dict.len`, and iteration are in the [dict library](../Libraries/dict-library).

## Indexing

`a[i]` reads element `i` of a list, character `i` of a string, or byte `i` of a buffer. `a[i] = v` writes - lists only; strings and buffers are immutable through `[]`. Dictionaries always use `d<"key">`. Out-of-range and wrong-type indexes raise errors, not sentinel values.

## Type annotations

`>>>` annotates a binding and opts it into compile-time checking:

```gaug
var score >>> int = 10;
var items >>> list{int} = [1, 2, 3];
var config >>> dict{("host") >>> string;} = {("host") = "localhost"};

func repeat(s: string, n: number) -> ( ... ) >>> string;
```

Annotations work on variables, parameters, return types, class fields, dict entries, and collection elements (`list{T}`, `dict{("k") >>> T;}`). Unions use `|` (`int | string`), optionals use `?` (`int?` is `int` or `null`), and generics use `<T>`.

The typechecker runs by default. `!typechecker: off` on line 1 disables it for a file; `!typechecker` or `!typechecker: on` enables it. Multiple pragmas can share line one.

## Pragmas

First-line `!name` directives tune the compiler per file. They must precede all statements and only work on line 1:

| pragma | values | effect |
|---|---|---|
| `!typechecker` | `on`/`off` (bare = on) | enable or disable compile-time type checking for this file |
| `!unused` | `off`, `warn` (default), `error` (aliases: `warning`, `strict`, `1`/`2`) | dead-code check severity - uncalled `func`s and unread `var`s |

```gaug
!typechecker: off !unused: error
# ... rest of file ...
```

Package modules under `~/.gaug/packages` are exempt from the unused check. Embedders can change the defaults with `gaug_pragma_set` / `pygaug.pragma` - see [Embedding Gaug](../Main/embedding).

## Custom types

`type new` declares a named type - a record of fields, a function signature, or an interface that classes can `implements`:

```gaug
type new Point = {
    ("x") >>> int;
    ("y") >>> int;
}

var p >>> Point = {("x") = 1, ("y") = 2};
print(p<"x"> + p<"y">);     # 3
```

```gaug
type new Pair<A, B> = {
    First >>> A;
    Second >>> B;
};

func pick<T>(x: T, flag: bool) -> (
    if (flag) -> ( return x; );
    return x;
) >>> T;
```

`type modify Name = { ... }` extends an existing type - `...` keeps the old fields. Fields and methods can carry attributes like `@[required = true]` and `@[deprecated = "newName"]`.

## Strict types

Prefix a type name with `*` to make it strict: assignments then run a runtime `requirement` predicate, not just a shape check.

```gaug
type new *Even = number with requirement(n: number) -> (
    return math.modulo(n, 2) == 0, "must be even";
)

var ok >>> *Even = 4;     # passes
var bad >>> *Even = 5;    # Type error: must be even
var loose >>> Even = 5;   # passes - no star, no requirement
```

The requirement is a normal Gaug function - it can close over its scope and return `[ok, "custom message"]`. Requirements apply at assignment and reassignment, in parameters, return types, unions, optionals, and collection specs.

Built-in strict types cover the integer widths and char: `*i8`-`*i64`, `*u8`-`*u64`, `*int`, `*uint`, `*byte`, `*ubyte`, `*char`. Since numbers are doubles internally, the 64-bit types enforce true bounds but integer precision above 2^53 is already fuzzy.

## Tasks

A `task` is a unit of concurrent work - see [Asynchronous Function Calls](../AdvancedFeatures/asyncCall). `type(x)` reports `task`; `await` unwraps it.
