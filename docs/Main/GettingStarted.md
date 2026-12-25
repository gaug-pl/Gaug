# Getting Started

Install Gaug from the [installation page](../installation), then follow along - every example on this page is a complete program you can save as `main.gaug` and run with `gaug main.gaug`.

## Your first program

```gaug
# main.gaug
print("Hello World!");
```

```
> Hello World!
```

Statements end with `;`. Comments start with `#`. `print` takes any number of arguments and separates them with spaces.

## Variables and values

```gaug
var name = "World";          # var can be reassigned
const pi = 3.14159;          # const cannot
var score = 42;              # numbers are doubles: 42 and 42.0 are the same type
var ok = true;               # booleans
var nothing = null;          # null is the absence of a value

print("Hello {name}, score {score}");   # strings interpolate {expr}
```

## Functions

`func name(params) -> ( body )` - the `func` keyword is optional for top-level definitions, and functions are values you can pass around:

```gaug
func greet(who: string) -> (
    return "Hello, " + who + "!";
)

print(greet("Gaug"));                        # Hello, Gaug!

var twice = (x) -> ( return x * 2; );        # anonymous function
print(twice(21));                            # 42

func makeAdder(n) -> (
    return (x) -> ( return x + n; );
)
var add5 = makeAdder(5);
print(add5(10));                             # 15
```

## Collections

Lists hold ordered items, dictionaries hold key-value pairs:

```gaug
var items = [10, 20, 30];
print(items[0]);            # 10 - zero-based indexing
items[1] = 99;
print(items);               # [10, 99, 30]

var config = {
    ("host") = "localhost";
    ("port") = 8080;
};
print(config<"host">);      # localhost
config<"port"> = 9090;
```

Note the asymmetry: lists index with `[]`, dictionaries use `<"key">`. Strings and buffers index with `[]` too - `"hello"[1]` is `"e"`.

## Control flow

```gaug
var i = 0;
while (i < 3) -> (
    print("while: " + i);
    i += 1;
);

for x in ["a", "b", "c"] (
    print("for-in: " + x);
);

for n in 0..3 -> (
    print("range: " + n);   # 0, 1, 2 - end is exclusive
);

if (i == 3) -> (
    print("done");
) else -> (
    print("not done");
);
```

`break`, `continue`, and labeled forms (`break lab 'name';`) work in every loop.

## Errors you can catch

```gaug
attempt () -> (
    var d = {};
    print(d<"missing">);        # Key error: missing key
) except (msg) -> (
    print("caught: " + msg);
);

var port = attempt readConfig() except (e) -> ( 8080 );   # expression form
```

Every error - yours or the runtime's - shows the file, line, the source line with a caret, and a `hint:` suggesting the fix. See [Errors and Safe Calls](../Features/attempt) for `except enum.errors.X`, `success`, and `finally`.

## Your first module

Split code across files with `get` and `export`:

```gaug
# math_utils.gaug
func add(a, b) -> ( return a + b; );
const VERSION = "1.0";

export add;
export VERSION;
```

```gaug
# main.gaug
get "math_utils.gaug" as utils;
print(utils.add(2, 3));        # 5
print(utils.VERSION);          # 1.0

get [add] from "math_utils.gaug";    # or bind names directly into this file
print(add(4, 5));                     # 9
```

`get gauglib name` loads approved packages from `~/.gaug/packages` - install them with `gaug package install <name>`.

## Where next

- [Command line](commandLine) - flags, safe mode, `--stats`, package commands
- [Types](../Features/types) - dictionaries in depth, custom types, strict types
- [Classes](../Features/classes) - `class`, `extends`, `override`, reflection
- [Asynchronous calls](../AdvancedFeatures/asyncCall) - `async`/`await`, tasks, threads
- [Resource management](../Features/resources) - `defer` and `with`
- [Libraries](../Libraries/string-library) - every builtin namespace, function by function
- [Embedding Gaug](embedding) - run scripts from C, C++, or Python

If you want an editor, the VS Code extension gives syntax highlighting, completion, and one-key runs.
