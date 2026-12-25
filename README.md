<img src="nakedgaug.png" width="120" alt="Gaug Icon">

# Gaug

A small, fast, dynamically-typed scripting language with a garbage collector, real threads, and a JIT - written in C, shipped as one executable. There is no VM to install, no runtime dependencies, and no transpile step: you write `.gaug` files and you run them.

Gaug is meant for the scripts you actually ship: tools, game logic, automation, small services. It has a typechecker, classes, modules, a package registry, structured concurrency, and error messages that tell you what went wrong and how to fix it.

Tutorial · Features · Libraries · Command Line · Embedding · Benchmarks · Installation · Compatibility

## Why Gaug?

- **Fast for a dynamic language.** A fused-loop JIT compiles hot numeric loops to x86-64 machine code. On the bundled benchmarks Gaug runs ~1.6x behind C++ on arithmetic and sieves, matches C++ on call-heavy workloads, and is roughly an order of magnitude faster than Python. (Numbers below; it loses to C++ everywhere and to Luau's codegen on some loops - this is a scripting language, not a replacement for Rust.)
- **Errors that help.** Every error shows the file, line, column, the offending source line with a caret, and up to two `hint:` lines suggesting the fix - "indices are 0-based", "declare it with `var`", "did you mean 'xy'?". The compiler also rejects dead code: an uncalled `func` or an unread `var` is a compile error, not a warning.
- **Concurrency without footguns.** `async`/`await` for tasks, `threads.new` for OS threads, `task.map`/`task.all` for structured concurrency over lists. Task arguments that are plain lists and dicts are deep-copied at spawn, so workers can't race on your containers.
- **Errors you can catch.** `error()` raises categorized errors (`enum.errors.*`), `attempt ... except` catches them - as a statement or an expression with a fallback value - `finally` runs on every exit path, and `defer`/`with` guarantee cleanup for files, DLLs, and anything with a `close()`.
- **Typed when you want it.** `var score >>> int`, generics, `class`es with `extends`/`override`, named types with `type new`, and strict types (`type new *Even = number with requirement(...)`) that check values at runtime. The typechecker is on by default and can be tuned per file with `!typechecker` pragmas.
- **Batteries included.** `math`, `string`, `list`, `dict`, `json`, `http`, `runtime.fs`, `runtime.env`, `runtime.os`, `runtime.hash` (SHA-256, SHA3-256, Argon2id), `runtime.bytes`, `runtime.gui`, `threads`, `task`, and more - all built in or one `gaug package install` away.
- **One file, two platforms.** The interpreter is a single C translation unit. `gaug.exe` on Windows, `./gaug` on Linux. Safe mode (`gaug --safe`) disables file, network, environment, OS, and GUI access for scripts you don't fully trust; async and thread compute remain available.

## Quick example

```gaug
# sieve.gaug - the JIT turns this loop into machine code
var sieve = list.filled(1000000, 1);
for i in 2..1000 -> (
    if (sieve[i] == 1) -> (
        var j = i * i;
        while (j < 1000000) -> ( sieve[j] = 0; j += i; );
    );
);
var count = 0;
for i in 2..1000000 -> ( if (sieve[i] == 1) -> ( count += 1; ); );
print(count);   # 78498
```

## Honest limitations

- **Numbers are doubles.** No arbitrary-precision integers; integer precision above 2^53 is already fuzzy.
- **The JIT is narrow.** It accelerates numeric list/loop patterns; everything else runs on the bytecode VM or the tree evaluator. String-heavy and dict-heavy code is interpreter speed.
- **No closures over locals.** Gaug functions don't capture their enclosing scope's locals; shared state goes through globals, dicts, or class instances.
- **Compile-time strictness cuts both ways.** The unused-code check flags scaffolding you haven't wired up yet (warning by default; `!unused: error` makes it fatal, `!unused: off` disables it per file).
- **The package registry is small and curated.** `gauglib` has an approval list on purpose.

## Install

- **Windows**: download `Gaug-v1.0.0-Windows-x64.zip` from the [downloads page](https://gaug-pl.github.io/Gaug/#/versions) and run `gaug.exe`; or build the MSI (`installer/GaugMsi.wixproj`, WiX) for a per-machine install with `.gaug` file association.
- **Linux**: `sudo apt install ./gaug_1.0.0-1_amd64.deb`, built with `package_deb.sh` (Ubuntu 24.04+/Debian 13+, glibc >= 2.38). Or build from source: `./build_linux.sh`.

```sh
gaug main.gaug
```

## Documentation

Full docs at **[gaug-pl.github.io/Gaug](https://gaug-pl.github.io/Gaug/)**: [getting started](docs/Main/GettingStarted.md), [features](docs/Features/builtins.md), [libraries](docs/Libraries/string-library.md), [benchmarks](docs/Main/benchmarkGaugBeta.md), and the [compatibility policy](https://github.com/gaug-pl/GaugNew/blob/main/COMPAT.md) that freezes what 1.x promises not to break.

## License

G.A.U.G. License; see [LICENSE.md](LICENSE.md). Please credit Gaug by linking to the [official documentation](https://gaug-pl.github.io/Gaug/) in projects that use it.
