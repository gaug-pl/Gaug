# Enums Library

`enum.errors` holds the error categories used by `error()`, `assert()`, and `except enum.errors.X` filtering. Available without an import.

## Error categories

::: const enum.errors.RUNTIME_ERROR
type number
value 2
> Generic failures - most interpreter errors land here.
:::

::: const enum.errors.TYPE_ERROR
type number
value 3
> Type mismatches and wrong argument types.
:::

::: const enum.errors.VALUE_ERROR
type number
value 4
> Bad values - parse failures, invalid input.
:::

::: const enum.errors.NAME_ERROR
type number
value 5
> Name-resolution failures.
:::

::: const enum.errors.INDEX_ERROR
type number
value 6
> Out-of-range indexing.
:::

::: const enum.errors.KEY_ERROR
type number
value 7
> Missing dictionary keys.
:::

::: const enum.errors.IO_ERROR
type number
value 8
> File and stream failures.
:::

::: const enum.errors.IMPORT_ERROR
type number
value 9
> Module/package load failures.
:::

::: const enum.errors.NETWORK_ERROR
type number
value 10
> HTTP and socket failures.
:::

The category is a label, not a guarantee: the interpreter raises `RUNTIME_ERROR`, `TYPE_ERROR`, `VALUE_ERROR`, and `IMPORT_ERROR` for its own failures; the rest exist so *your* code can classify errors precisely.

```gaug
func checkPort(port) -> (
    if (port < 0 or port > 65535) -> (
        error("bad port", enum.errors.VALUE_ERROR, func::lineNumber);
    );
);

attempt () -> (
    checkPort(70000);
) except enum.errors.IO_ERROR (msg) -> (
    print("io failed: " + msg);
) except (msg) -> (
    print("something else: " + msg);
);
```

`except (msg)` with no category catches everything; a category clause catches only that kind and lets the rest propagate to later clauses or the caller.
