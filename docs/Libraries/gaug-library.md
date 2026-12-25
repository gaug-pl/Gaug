# Gaug Library

Gaug-related constants and queries. Available without an import.

::: fn gaug.version
returns string
> The running interpreter's version string.

```gaug
print(gaug.version());    # e.g. 1.0.0
```
:::

::: fn gaug.safeMode
returns boolean
> `true` when the interpreter was started with `--safe` - file, network, environment, OS, and GUI access are restricted. Async calls, `task.*`, and `threads.*` remain available since they are pure in-process compute. Libraries can query this to degrade gracefully instead of failing at the first restricted call.

```gaug
if (gaug.safeMode()) -> (
    print("running in safe mode");
);
```
:::
