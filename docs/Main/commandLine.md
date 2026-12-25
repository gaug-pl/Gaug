# Command Line

```
gaug <script.gaug> [args...]
gaug [--safe] [--vm|--tree] [--nowarn] [--debug] [--stats] <script.gaug> [args...]
gaug <command> [options]
gaug --help | --version
```

Everything after the script name is passed to the script and readable as `runtime.args`.

## Options

| flag | effect |
|---|---|
| `-h`, `--help` | print usage and exit |
| `-v`, `--version` | print the version and exit |
| `--safe` | safe mode: file, network, environment, OS, and GUI builtins are disabled. `async`/`await`, `task.*`, and `threads.*` remain available. Scripts can query it with `runtime.safeMode()` |
| `--vm` | run on the bytecode VM (the default) |
| `--tree` | run on the tree-walking interpreter - **deprecated**, kept for reference only |
| `--nowarn` | skip the `--tree` deprecation warning |
| `--debug` | dump tokens and trace execution |
| `--stats` | print an execution-statistics block after the run |

## `--tree` and the deprecation warning

The tree-walking interpreter exists only as a reference implementation; the VM is faster and is the supported path. Running with `--tree` interactively shows:

```
The tree-walking interpreter is deprecated and is only used for reference.
Using the Gaug VM ensures faster, better results by over 100x.
Do you wish to continue? [y/n]
```

- On a real terminal you must answer `y` to continue; anything else aborts.
- Under mintty (Git Bash, MSYS2, Cygwin terminals) and other non-console environments there is no prompt - a warning is printed to stderr and the script runs.
- Piped stdin (scripts, CI, test harnesses) runs silently with no warning at all.
- `--nowarn` suppresses the warning entirely.

## `--stats`

Prints the same counters as `runtime.stats()` after the script finishes:

```
-- execution statistics --
  engine:        vm
  instructions:  60000558
  function calls: 26
  jit loops:     10
  gc:            0 collections, 0 freed, 332 live
  run time:      1.9056s (total 1.9056s)
```

Low `instructions` with high `jit loops` means the hot work ran inside JIT-compiled loops, which bypass the dispatch counter by design.

## Package commands

`gaug package` manages the package registry (`~/.gaug/packages`):

| command | effect |
|---|---|
| `package install <name>` | install a package |
| `package remove <name>` | remove an installed package |
| `package list` | list installed packages |
| `package search <query>` | search the registry |
| `package update` | update installed packages |
| `package info <name>` | show package information |
| `package upload <path>` | upload a `.zip` or directory |
| `package login` / `package logout` | registry authentication |

Scripts load installed packages with `get gauglib name` - see [Modules](../Features/modules).
