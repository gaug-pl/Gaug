# Why Gaug?

**G.A.U.G. — Granular, Application-oriented, Universal, General-purpose Language.**

Gaug is a dynamically-typed scripting language with a garbage collector, real OS threads, and a JIT - written in C and shipped as a single executable. It exists for the scripts you actually ship: tools, game logic, automation, and small services that need to be fast, readable, and safe enough to run unattended.

## Fast where it counts

A fused-loop JIT recognizes hot numeric loops and compiles them to x86-64 machine code. The interpreter itself is a single C translation unit, so startup is instant and there is nothing to install but the binary.

```gaug
var total = 0;
for i in 0..10000000 -> ( total += i * i % 97; );
print(total);
```

On the bundled benchmarks Gaug runs ~1.6x behind C++ on arithmetic and sieves, matches C++ on call-heavy code, and is roughly an order of magnitude faster than Python. It loses to C++ everywhere and to Luau's codegen on some loops - see [benchmarks](benchmarkGaugBeta) for the honest numbers.

## Errors that tell you what to do

Every error report shows the file, line, and column, prints the offending source line with a caret, and adds up to two `hint:` lines suggesting the fix. "Did you mean 'xy'?", "indices are 0-based", "declare it with `var`" - the compiler explains itself.

```text
main.gaug:3:9: Runtime error: list index 10 out of range (size 3)
     3 | print(l[10]);
       |         ^
  hint: indices are 0-based; valid range is 0 to size-1 - check the length first
```

The compiler also flags dead code: an uncalled `func` or an unread `var`/`const`/`get` binding produces a warning, so scaffolding can't silently pile up. `!unused: off` on line 1 silences the check per file; `!unused: error` makes it fatal.

## Concurrency without races on your data

`async`/`await` runs functions on worker tasks, `threads.new` spawns real OS threads, and `task.map`/`task.all` give you structured concurrency over lists. When a task starts, plain `list` and `dict` arguments are deep-copied for the worker - mutations inside a task can never touch the caller's containers, and two tasks can't race on the same data.

```gaug
var double = (x) -> ( return x * 2; );
var results = task.map(double, [1, 2, 3]);   # [2, 4, 6]
```

If you need genuinely shared mutable state, wrap it in a class instance - instances keep reference semantics.

## Errors you can catch, resources you can trust

`error()` raises categorized errors, `attempt ... except` catches them as a statement or an expression with a fallback, `finally` runs on every exit path, and `defer`/`with` guarantee cleanup for files, DLLs, GUI objects, and anything with a `close()` method.

```gaug
var port = attempt config.getPort() except (e) -> ( 8080 );

with runtime.fs.open("data.txt", "write") as f -> (
    runtime.fs.writeAll(f, runtime.bytes.encode("hello"));
)
# f is closed here - on success, on error, on early return.
```

## Typed when you want it

Annotations use `>>>` and work on variables, parameters, return values, class fields, and collection elements. Generics, `class`es with `extends`/`override`, named types, and strict types with runtime `requirement` predicates are all supported. The typechecker is on by default; `!typechecker: off` on line 1 turns it off per file.

```gaug
type new *Even = number with requirement(n: number) -> (
    return math.modulo(n, 2) == 0, "must be even";
)

var ok >>> *Even = 4;     # passes
var bad >>> *Even = 5;    # Type error: must be even
```

## Batteries included

`math`, `string`, `list`, `dict`, `json`, `http`, `runtime.fs`, `runtime.env`, `runtime.os`, `runtime.hash` (SHA-256, SHA3-256, Argon2id), `runtime.bytes`, `runtime.gui`, `threads`, `task`, and more. HTTPS works out of the box. `gaug --safe` disables file, network, environment, OS, and GUI access for scripts you don't fully trust.

## Honest limitations

- **Numbers are doubles.** No arbitrary-precision integers; precision above 2^53 is already fuzzy.
- **The JIT is narrow.** It accelerates numeric list/loop patterns; string-heavy and dict-heavy code runs at interpreter speed.
- **No closures over locals.** Functions don't capture enclosing locals; shared state goes through globals, dicts, or class instances.
- **Dead code is a warning.** The unused check means unfinished scaffolding gets flagged until you wire it up, opt out with `!unused: off`, or make it fatal with `!unused: error`.

Ready to try it? Start with [Getting Started](GettingStarted).
