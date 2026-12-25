# Resource Management

The garbage collector reclaims memory, but some resources need *deterministic* cleanup: open files, loaded DLLs, GUI windows, and anything with a `close()` method. `defer` and `with` guarantee that cleanup on every exit path - success, early `return`, `break`, `continue`, and errors.

## `defer` - function-scoped cleanup

`defer` registers a call to run when the current function exits, in LIFO order. It can only appear inside a function.

```gaug
func saveAll(path: string) -> (
    var f = runtime.fs.open(path, "write");
    defer runtime.fs.close(f);

    runtime.fs.writeAll(f, runtime.bytes.encode("data"));
    return early_if_needed();    # the file still closes
)
```

Deferred calls run even when the body raises an error, and one failing cleanup doesn't prevent the rest from running. The call's arguments are evaluated **at exit time**, not at `defer` time - `defer mark(message)` sees `message`'s final value. To snapshot an earlier value, copy it to a variable the deferred call reads: `var m = message; defer mark(m);`.

## `with` - block-scoped cleanup

`with` evaluates an expression once, binds it for the block, and closes it when the block ends - normally, via `return`/`break`/`continue`, or through an error:

```gaug
with runtime.fs.open("data.txt", "write") as f -> (
    runtime.fs.writeAll(f, runtime.bytes.encode("hello"));
)
# f is closed here - no close() call needed.
```

The `as name` binding is restored after the block, so it doesn't leak into the surrounding scope. Without `as`, the resource is still closed - you just don't get a name for it.

### What can be `with`-ed

| Resource | Closed by |
|---|---|
| File handle (`runtime.fs.open`) | `runtime.fs.close` |
| DLL handle (`runtime.dll.load`) | `runtime.dll.close` |
| GUI object (`runtime.gui.*`) | `runtime.gui.close` |
| Dict with a callable `close` member | `d.close()` |
| Class instance with a `close` method | called with `this` bound |

Anything else fails fast at `with` entry: `with: number has no close() to run at scope exit`. Cleanup errors are reported like any other runtime error; if the body also failed, the body's error takes precedence.

### Nesting

`with` blocks nest freely; each resource closes at its own scope exit:

```gaug
with runtime.dll.load("a.dll") as libA -> (
    with runtime.dll.load("b.dll") as libB -> (
        # use both
    )
    # libB unloaded, libA still loaded
)
# libA unloaded
```

::: note
`with` is a statement and is unrelated to `with requirement(...)` in strict type declarations (`type new *Name = ... with requirement(n: T) -> (...)`). The two never appear in the same position.
:::

## `defer` vs `with`

- **`with`** when the resource's lifetime is a block - the common case for open files and handles.
- **`defer`** when cleanup must happen at function exit regardless of which block acquired the resource, or when you need LIFO ordering across several resources.
- Both run cleanup on error paths; for error handling itself see [Errors and Safe Calls](attempt).
