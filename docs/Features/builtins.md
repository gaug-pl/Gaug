# Builtins

Core functions available in every Gaug program without an import. For the library namespaces (`string.*`, `math.*`, `list.*`, `dict.*`, `json.*`, `runtime.*`, `gc.*`, `task.*`, `threads.*`) see the [Libraries](../index) section.

::: fn print
param ...vals: any
> Prints its arguments to stdout, separated by spaces, followed by a newline. Any value can be printed - lists, dicts, functions, and tasks all have a readable form.

```gaug
print("Hello", "World");        # Hello World
print(1, "two", [3, 4]);         # 1 two [3, 4]
```
:::

::: fn ask
param prompt: string
returns string or null
> Prints the prompt and reads a line from stdin. Returns `null` on EOF.

```gaug
var name = ask("What's your name? ");
print("Hello, " + name);
```
:::

::: fn wait
param ms: number
> Sleeps the current thread for `ms` milliseconds. For real concurrency use `async`/`await` or `threads` - `wait` blocks.

```gaug
wait(500);      # pause half a second
```
:::

::: fn len
param v: string or list or dict or buffer
returns number
> Length in characters, elements, entries, or bytes respectively.

```gaug
print(len("hello"));        # 5
print(len([1, 2, 3]));      # 3
print(len({("a") = 1}));    # 1
```
:::

::: fn type
param v: any
returns string
> The builtin type name: `number`, `string`, `boolean`, `list`, `dict`, `function`, `task`, `null`.

```gaug
print(type(42));            # number
print(type([1]));           # list
```
:::

::: fn supertype
param v: any
returns string
> Like `type`, but reports user-defined type names for class instances; returns `"super"` for everything else.

```gaug
print(supertype(player));   # Player, if player has a named type
```
:::

::: fn error
param message: string
param kind: number - an `enum.errors.*` value
param line: number - the source line the error should point at
> Raises an error that `attempt ... except` can catch. Use `func::lineNumber` inside a function to point at the caller's line.

```gaug
error("bad input", enum.errors.VALUE_ERROR, 1);
```
:::

::: fn assert
param cond: any - truthy check
param message: string
param kind: number - an `enum.errors.*` value
param line: number - the source line the error should point at
> Returns quietly when `cond` is truthy; otherwise raises `message` as a `kind` error at `line`. The standard way to write checked preconditions and tests.

```gaug
assert(len(items) > 0, "items must not be empty", enum.errors.VALUE_ERROR, 1);
```
:::

::: fn stringify
param v: any
returns string
> Converts any value to its printable string form. Covered in [Converting Data Types](dataTypesConversion) along with `numberify`, `integerify`, `floatify`, and `booleanify`.
:::
