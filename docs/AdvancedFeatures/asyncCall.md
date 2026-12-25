# Asynchronous Calls and Tasks

Gaug has two kinds of concurrency: **tasks** - cooperative workers managed by the runtime - and **threads** - real OS threads. Both are first-class values you can store, pass, and await.

::: warning
Async calls, `yield`, `task.*`, and `threads.*` are pure in-process compute, so they stay available in safe mode (`gaug --safe`) - they cannot reach the blocked file, network, or OS builtins.
:::

## `async` / `await`

Prefix a call with `async` to run it on a worker task instead of the current one. The result is a `task` value; `await` unwraps it - returning the result or propagating the task's error:

```gaug
func fetch() -> (
    return http.get("https://example.com");
)

var t = async fetch();
print(await t);            # the response, or the error propagates here
```

`await` works on the task directly or nested: `await async compute(9)` is legal. A task's error surfaces at the `await`, not at the spawn - catch it with `attempt ... except` like any other error.

## `yield` - cooperative scheduling

`yield` inside an async function suspends it until the scheduler runs it again, letting other tasks proceed. `yield until cond` suspends until `cond` becomes true - the idiomatic way to wait for shared state without burning a core:

```gaug
var counter = 0;
func bump() -> (
    var i = 0;
    while (i < 5) -> (
        counter += 1;
        i += 1;
        yield;                     # let other tasks run
    );
    return counter;
);

var worker = async bump();
yield until counter == 5;           # main task waits cooperatively
print(await worker);                # 5
```

## The `task` API

| Function | Effect |
|---|---|
| `task.spawn(f, args...)` | Start `f(args...)` on a worker; returns the task |
| `task.spawn_list(f, [args])` | Same, args as a list of argument-lists |
| `task.await(t)` | Wait for `t`; result or propagated error (same as `await t`) |
| `task.done(t)` | `true` once `t` has produced a result |
| `task.is_finished(t)` | `true` once `t` has finished for any reason, including error |
| `task.is_alive(t)` | `true` while `t` has not finished |
| `task.wait_timeout(t, ms)` | Wait up to `ms`; reports whether it finished |
| `task.kill(t)` | Request that `t` stop |
| `task.detach(t)` | Detach `t` from result tracking - fire-and-forget |
| `task.parent(t)` | The task that spawned `t`, or `null` |
| `task.map(f, items)` | Run `f` over every element on workers; returns results **in input order** |
| `task.all(tasks)` | Await a list of tasks; returns results in order |

```gaug
var double = (x) -> ( return x * 2; );
var results = task.map(double, [1, 2, 3]);   # [2, 4, 6]

var ts = [task.spawn(f, 1), task.spawn(f, 2)];
var all = task.all(ts);
```

`task.map` processes items in chunks so large inputs can't exhaust threads, and propagates the first error through `attempt`. Tasks are capped at 1024 per interpreter run.

## Copy-on-share arguments

When a task starts - `async` calls, `threads.new`, `task.spawn`, `task.spawn_list` - plain `list` and `dict` arguments are **deep-copied** for the worker. Mutations inside the task never touch the caller's values, and two tasks can never race on the same container:

```gaug
func worker(items) -> (
    list.push(items, 99);       # pushes onto the task's private copy
    return len(items);          # 4
)

var items = [1, 2, 3];
var t = async worker(items);
print(await t);                 # 4
print(len(items));              # still 3
```

Values that keep reference semantics (they have identity or capabilities a copy can't preserve):

- class instances and class objects
- `readonly`, typed, and strict-type dictionaries
- strings, numbers, booleans, `null` (immutable anyway)
- buffers, handles, tasks, functions

If you need genuinely shared mutable state between tasks, wrap it in a class instance - instances pass by reference. `await`ing the same task from two places is safe; both get the same result.

## `threads` - real OS threads

`threads.new` and `threads.list` spawn actual OS threads - true parallelism, not cooperative scheduling. They take the same copy-on-share arguments:

```gaug
func worker(items, cfg) -> (
    # runs on its own OS thread
    return process(items);
)

var t = threads.new(worker, items, cfg);
var result = await t;
```

`threads.list(f, [args1, args2, ...])` spawns one thread per argument list. Thread helpers: `threads.sleep(seconds)` - note **seconds**, unlike `wait(ms)` - `threads.current()` returns the calling thread's task value (or `null` on the main thread), and `threads.parent(t?)` walks the spawn chain.

Use threads for CPU-bound parallelism; use tasks for I/O-bound concurrency. A thread that raises an error propagates it through `await` like a task.

## Choosing

- **I/O, timers, many small jobs** → `async`/`await`, `task.map`
- **CPU-bound parallelism** → `threads.new`
- **Waiting on shared flags** → `yield until cond`
- **Fire-and-forget with cleanup guarantees** → `async` + `with`/`defer` inside the function
