# Gaug Documentation

Gaug is a small, fast, dynamically-typed scripting language with a garbage collector, real threads, and a JIT - written in C, shipped as one executable. There is no VM to install and no transpile step: you write `.gaug` files and you run them.

## Start here

- **[Why Gaug?](Main/whyGaug.md)** - what the language is for and what distinguishes it.
- **[Getting Started](Main/GettingStarted.md)** - install, run your first script, and a tour of the core features.
- **[Installation](installation.md)** - Windows, Linux, and building from source.
- **[Command Line](Main/commandLine.md)** - every flag, safe mode, `--stats`, and the package commands.
- **[Embedding Gaug](Main/embedding.md)** - the C API, `gaug.dll`/`gaug_embed.h`, and pygaug for Python.

## Features

- **[Types](Features/types.md)** - values, strings and interpolation, dictionaries, lists, indexing, custom types, strict types.
- **[Operators](Features/operators.md)** - arithmetic, assignment, logical, relational, and indexing operators.
- **[Loops](Features/loops.md)** - `while`, `for ... in` over lists, and `for i in a..b` range loops.
- **[Builtins](Features/builtins.md)** - `print`, `ask`, `len`, `wait`, `error`, `type`, `supertype`.
- **[Errors and Safe Calls](Features/attempt.md)** - `error()`, `attempt ... except`, `success`, `finally`, and what an error report looks like.
- **[Classes](Features/classes.md)** - `class`, `extends`, `override`, `cmethod`, `this::`, `super`, reflection.
- **[Converting Data Types](Features/dataTypesConversion.md)** - `stringify`, `numberify`, `integerify`, `floatify`, `booleanify`.
- **[Resource Management](Features/resources.md)** - `defer` and `with` for deterministic cleanup.
- **[Garbage Collection](Features/garbage-collector.md)** - the GC and the `gc.*` controls.
- **[Modules](Features/modules.md)** - `get`, `export`, packages, and `embed()`.

## Advanced

- **[Asynchronous Function Calls](AdvancedFeatures/asyncCall.md)** - `async`/`await`, tasks, threads, copy-on-share, `task.map`/`task.all`.

## Libraries

Reference for every builtin namespace: [math](Libraries/math-library.md), [string](Libraries/string-library.md), [list](Libraries/list-library.md), [dict](Libraries/dict-library.md), [json](Libraries/json-library.md), [http](Libraries/http-library.md), [file](Libraries/file-library.md), [.env](Libraries/env-library.md), [hash](Libraries/hash-library.md), [gaug](Libraries/gaug-library.md), [enums](Libraries/enums-library.md), [bytes](Libraries/bytes-library.md), [dll](Libraries/dll-library.md), [runtime](Libraries/runtime-library.md), [game](Libraries/game-library.md).

## Benchmarks

[Benchmark results](Main/benchmarkGaugBeta.md) - Gaug against C++, Luau, and Python on arithmetic, calls, strings, and sieves.

## Compatibility

The [COMPAT.md](https://github.com/gaug-pl/GaugNew/blob/main/COMPAT.md) policy freezes the syntax, builtin namespaces, concurrency semantics, and error categories that Gaug 1.x promises not to break.
