# Errors and Safe Calls

Gaug errors are values you can catch. `error()` raises one, `attempt ... except` catches it, and every error - raised or runtime - produces a report that shows the line, the cause, and a hint for the fix.

## Raising errors

```gaug
error("bad input", enum.errors.VALUE_ERROR, 1);
```

`error(message, kind, line)` takes a message, an `enum.errors.*` category, and the line number to report (inside a function, `func::lineNumber` gives you the current one). `assert(cond, msg, kind, line)` is the same thing conditioned on a check.

The categories are `RUNTIME_ERROR`, `TYPE_ERROR`, `VALUE_ERROR`, `NAME_ERROR`, `INDEX_ERROR`, `KEY_ERROR`, `IO_ERROR`, `IMPORT_ERROR`, and `NETWORK_ERROR`.

## What an error looks like

```
main.gaug:3:9: Runtime error: list index 10 out of range (size 3)
     3 | print(l[10]);
       |         ^
  hint: indices are 0-based; valid range is 0 to size-1 - check the length first
  in 'sieve' (called at main.gaug:9:5)
```

Every report has the file, line, and column; the source line with a caret under the offending token; up to two `hint:` lines suggesting the fix; and the call stack. Hints are display-only - code that catches the error sees just the message.

For embedders, the same error is available programmatically: `gaug_last_error_info()` (C) returns a `GaugError` with the `enum.errors.*`-compatible kind, position, a clean message, and the call stack - see [Embedding Gaug](../Main/embedding). Inside a script, `runtime.stats()` and the error categories above are the observability surface.

## `attempt ... except`

`attempt` runs a function body and catches errors inside it. The body can be a lambda `() -> (...)` or a call to a named function:

```gaug
attempt () -> (
    var d = {};
    print(d<"missing">);        # Key error
) except (msg) -> (
    print("caught: " + msg);    # caught: ...
);

attempt fetchData();           # a plain call works too
```

`except (msg)` binds the error message; `except () -> (...)` catches without binding it. `except enum.errors.X (msg)` catches only that category - an uncaught category propagates. Clauses chain to handle several categories:

```gaug
attempt () -> (
    error("value problem", enum.errors.VALUE_ERROR, 1);
) except enum.errors.TYPE_ERROR (msg) -> (
    print("type problem");
) except enum.errors.VALUE_ERROR (msg) -> (
    print("value problem");   # this one runs
);
```

A handler can also be a function call instead of a block: `except fallback(msg)`.

## `attempt` as an expression

In expression position, `attempt` yields the try body's value - or the matching handler's value when it caught an error. This is the idiomatic fallback:

```gaug
var port = attempt config.getPort() except (e) -> ( 8080 );
var name = attempt user.displayName() except (e) -> ( "anonymous" );
```

## `success`

`success() -> (...)` runs only when the attempt completed without an error - attached after the clauses or after a `;`:

```gaug
attempt mightFail() except (e) -> (
    print("failed: " + e);
);
success() -> (
    print("only runs when the attempt did not throw");
);
```

## `finally`

`finally` runs on **every** exit path - success, handled error, and before an unhandled error propagates. It accepts a block or a call:

```gaug
var result = attempt risky() except (e) -> ( "fallback"; )
    finally cleanup();

attempt () -> (
    work();
) except (e) -> (
    log("failed: " + e);
) finally () -> (
    release();
);
```

`finally` runs for its side effects; its value is discarded, and if it throws, that error wins.

## Control flow inside handlers

`return`, `break`, and `continue` propagate correctly through `attempt` - including labeled breaks out of enclosing loops, even from inside an `except` handler.

```gaug
while (true) -> (
    attempt () -> ( error("retry", enum.errors.RUNTIME_ERROR, 1); )
    except (msg) -> (
        if (attempts < 3) -> ( continue; );
        break;
    );
);
```
