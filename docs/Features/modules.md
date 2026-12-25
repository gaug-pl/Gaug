# Modules

A module is a `.gaug` file that other files import with `get`. Modules share the language - no separate module system, no compile step.

## Exporting

A module makes names available by listing them in `export` statements. Anything not exported stays private to the file.

```gaug
# math_utils.gaug
func add(a, b) -> ( return a + b; );
func double_it(x) -> ( return x * 2; );
const VERSION = "1.0";
var internal_state = 0;          # not exported - invisible outside

export add;
export double_it;
export VERSION;
```

A module with no `export` statements exports nothing. (`get` on such a module binds `null`.)

## Importing

Three forms, all starting with `get`:

```gaug
# 1. Bind the module as a name - members via .name
get "math_utils.gaug" as utils;
print(utils.add(2, 3));           # 5
print(utils.VERSION);             # 1.0

# 2. Bind specific names directly into this file
get [add, double_it] from "math_utils.gaug";
print(add(1, 2) + double_it(3));  # 3 + 6 = 9

# 3. Same thing, names after the path
get from "math_utils.gaug" [VERSION];
print(VERSION);                   # 1.0
```

Paths resolve relative to the importing file. Modules are cached - `get`-ing the same file twice returns the same module object, so its state is shared.

## Packages

`get gauglib name` loads an approved library; `get gaugpathlib "name"` loads any installed package. Packages live in `~/.gaug/packages/<name>/` (`%USERPROFILE%\.gaug\packages` on Windows) and are managed with the `gaug package` command:

```text
gaug package install <name>   # download and install
gaug package list             # list installed packages
gaug package remove <name>    # uninstall
gaug package upload <path>    # publish a package (.zip or directory)
```

The approved gauglibs are `buffer`, `env`, `file`, `game`, `gui`, `hash`, `http`, `runtime`, and `threads`. `runtime` and `threads` are built in; the rest must be installed first.

## Compile-time checks on modules

Modules go through the same compile pipeline as your main file - including the unused-code check, which reports dead functions and unread variables as warnings (`file:line:col: warning: unused ...`). The run continues regardless; `!unused: error` on line 1 of a module restores fatal behavior, `!unused: off` silences it. Package modules under `~/.gaug/packages` are exempt (they're versioned artifacts); your own modules are not.

## `embed()` - compile-time file inclusion

`embed("path")` inlines a text file's contents as a string literal when the script is *parsed* - the file doesn't need to exist at run time:

```gaug
var config = embed("config.json");
var shader  = embed("shaders/crt.glsl");
```

Paths resolve relative to the file being parsed, so it works inside modules too. Limits: text files only (NUL bytes rejected), 4 MiB maximum. Because `embed("literal")` is always treated as the directive, a user function named `embed` can still be called with non-literal arguments - but not with a single string literal.

## Rules that bite

- **`export` lists names, not definitions** - `export add;`, not `export func add(...)`.
- **Imported names are bindings** - they behave like `var`s in the importing file for the purposes of the unused check; an import you never read draws a warning. Bind throwaway imports to `_`: `get "x.gaug" as _x;`.
- **Circular `get`s don't deadlock** - a module that (transitively) imports itself gets `null` back for the in-progress module rather than hanging.
- **Modules are cached** - `get`-ing the same file twice returns the same module object, so its top-level state is shared for the life of the program.
