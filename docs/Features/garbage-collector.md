# Garbage Collection

Gaug uses a tracing garbage collector. Strings, lists, dicts, buffers, class instances, tasks, and closures are heap-allocated; numbers, booleans, and `null` are not. When the number of allocations since the last collection reaches a threshold, the collector marks everything reachable from environments, the operand stack, and tracked tasks, then sweeps the rest.

You never need to free anything - but the collector can be observed and tuned.

## `gc` namespace

::: fn gc.enable
> Re-enable automatic collection. On by default.
:::

::: fn gc.disable
> Stop automatic collection. Manual `gc.collect()` still works. Only disable around code that allocates heavily and collect immediately after - everything allocated while it is off leaks until then.
:::

::: fn gc.collect
> Force a full collection now, whether or not the collector is enabled or the threshold was reached.

```gaug
gc.disable();

var i = 0;
while (i < 5000) -> (
    var s = "item " + i;          # garbage accumulates
    i += 1;
);

gc.collect();                     # reclaim it all at once
print(gc.count());                # live objects after collection
```
:::

::: fn gc.count
returns number
> Number of live GC objects.
:::

::: fn gc.setthreshold
param threshold: number - must be non-negative
> Set the allocation threshold; collection runs when allocations since the last collection reach it.

```gaug
print(gc.getthreshold());         # 4096
gc.setthreshold(10000);           # collect less often
```
:::

::: fn gc.getthreshold
returns number
> The current allocation threshold. Defaults to 4096 and grows with the live object count, so collection frequency self-adjusts: small scripts collect at a fixed cadence regardless of heap size, large heaps collect roughly when the heap could double.
:::

::: warning
`gc.disable()` without a matching `gc.collect()` leaks everything allocated while it is off. Only disable it around code that allocates heavily and collect immediately after.
:::

## What is and isn't collected

- **Collected**: strings, lists, dicts, buffers, class instances, tasks, function closures - anything reachable only through other garbage.
- **Roots**: every environment's variables (globals, function locals, `except` bindings), the operand stack, deferred calls, `with` resources, and pending task arguments.
- **Not GC'd**: numbers, booleans, `null`, and handles into the C runtime (open files, DLL handles) - those are closed by `with`/`defer`, not the collector.

There are no finalizers: a collected object simply disappears. If a resource needs deterministic cleanup - a file, a DLL, a GUI window - use [`with` or `defer`](resources), which the GC never waits for.
