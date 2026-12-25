# runtime Library

The `runtime.*` namespace is the interpreter's own surface - everything that isn't a pure computation lives here. All of it is available without an import. Several sub-namespaces have dedicated pages: [runtime.bytes](bytes-library), [runtime.dll and runtime.cc](dll-library), [runtime.hash](hash-library), and [runtime.gui](#runtimegui) is covered in depth by the [game library](game-library).

::: fn runtime.time
returns number
> Seconds on a monotonic clock with sub-millisecond precision. Use it for benchmarking and frame timing - it never goes backwards and is unaffected by wall-clock changes.

```gaug
var t0 = runtime.time();
doWork();
print("took " + (runtime.time() - t0) + "s");
```
:::

::: fn runtime.stats
returns dict
> Execution and resource counters for the current interpreter - same data as `gaug_stats()` in C and the `gaug --stats` output.

```gaug
var st = runtime.stats();
print(st.instructions, st.jitInvocations, st.gcObjectsLive);
```
:::

| field | meaning |
|---|---|
| `instructions` | VM instructions dispatched (tree mode counts AST evaluations); work inside JIT-compiled loops doesn't appear here |
| `functionCalls` | script-level function calls |
| `jitInvocations` | loops compiled and run by the JIT |
| `gcCollections` / `gcObjectsFreed` / `gcObjectsLive` | garbage collector activity |
| `lastRunSeconds` / `totalRunSeconds` | wall time of the most recent / all runs |
| `vm` | `true` when the bytecode VM is active |

The same data is available to embedders via `gaug_stats()` and to the CLI via `gaug --stats` - see [Embedding Gaug](../Main/embedding).

::: fn runtime.safeMode
returns boolean
> `true` when the interpreter runs with file, network, environment, OS, and GUI access restricted (`gaug --safe` or `GaugConfig.safe_mode`). Pure compute - `async`/`await`, `task.*`, `threads.*`, math, strings - stays available. Also exposed as `gaug.safeMode()`.
:::

## runtime.file and runtime.args

`runtime.file` is a read-only dict describing the running source: `path` (the label errors report), `name` (the file name portion), and `pragma` (`"typechecker"` or `"None"` - the active `!typechecker` directive). `runtime.args` is the list of arguments passed after the script name on the command line.

```gaug
print(runtime.file.path);    # e.g. main.gaug or <script>
print(runtime.args);         # ["--flag", "value"] for: gaug main.gaug --flag value
```

Embedders set both with `gaug_set_filename`/`gaug_iam` and `gaug_set_args` - see [Embedding Gaug](../Main/embedding).

## runtime.os

Platform and process information. All return plain values; `runtime.os.exit` terminates the interpreter at the next checkpoint.

| function | returns | notes |
|---|---|---|
| `runtime.os.platform()` | string | `"windows"`, `"macos"`, `"linux"`, `"web"`, or `"posix"` |
| `runtime.os.arch()` | string | `"x86_64"`, `"arm64"`, `"x86"`, `"arm"`, or `"unknown"` |
| `runtime.os.cwd()` | string | current working directory |
| `runtime.os.exepath()` | string or null | path of the running executable |
| `runtime.os.homedir()` | string | user home directory |
| `runtime.os.tmpdir()` | string | system temp directory |
| `runtime.os.hostname()` | string | machine hostname |
| `runtime.os.username()` | string | current user name |
| `runtime.os.exit(code)` | null | exits with `code` at the next checkpoint |

## runtime.env

Process environment variables:

- `runtime.env.get(name)` - value as string, or `null` if unset
- `runtime.env.set(name, value)` - set a variable
- `runtime.env.unset(name)` - remove a variable
- `runtime.env.keys()` - list of all variable names

The friendlier `env.get`/`env.has`/`env.getOr` wrappers live in the [env library](env-library).

## runtime.fs

Low-level file I/O on top of `FILE*` handles. `runtime.fs.open(path, mode)` returns a handle; modes are `"read"`, `"write"`, `"append"`, and `"readwrite"`. The higher-level `file.*` API covers most use cases - reach for `runtime.fs` when you need handles, binary I/O, seeking, or `defer`/`with` cleanup (see [Resource Management](../Features/resources)).

| function | returns | notes |
|---|---|---|
| `runtime.fs.open(path, mode)` | handle | mode: `read`, `write`, `append`, `readwrite` |
| `runtime.fs.close(handle)` | null | flush and close; safe on an already-closed handle |
| `runtime.fs.read(handle, count)` | bytes | up to `count` bytes; fewer at EOF |
| `runtime.fs.readAll(handle)` | bytes | the rest of the file |
| `runtime.fs.write(handle, bytes)` | number | single write, bytes actually written |
| `runtime.fs.writeAll(handle, bytes)` | number | loops until all bytes are written |
| `runtime.fs.flush(handle)` | null | flush write buffers |
| `runtime.fs.seek(handle, offset, origin?)` | null | origin: `"start"` (default), `"current"`, `"end"` |
| `runtime.fs.tell(handle)` | number | current position |
| `runtime.fs.exists(path)` | boolean | `false` for missing files, errors on bad paths |
| `runtime.fs.stat(path)` | dict | `{size, modified, isDirectory, isFile}`; `modified` is a Unix timestamp |
| `runtime.fs.list(path)` | list | entries as `{name, isDirectory, isFile, size}` dicts |
| `runtime.fs.remove(path)` | null | deletes a file or an empty directory |
| `runtime.fs.mkdir(path)` | null | create a directory |
| `runtime.fs.rename(old, new)` | null | move/rename |
| `runtime.fs.copy(src, dst)` | null | copy a file |

```gaug
with runtime.fs.open("data.bin", "read") as f -> (
    var data = runtime.fs.readAll(f);
    print(len(data));
);
```

## runtime.random

All values come from the operating system's cryptographically secure RNG - there is no seed to set, so sequences differ between runs.

| function | returns | notes |
|---|---|---|
| `runtime.random.int(lo, hi)` | number | whole number in `[lo, hi]`, inclusive |
| `runtime.random.float()` | number | in `[0, 1)` |
| `runtime.random.choice(list)` | any | random element; errors on an empty list |
| `runtime.random.shuffle(list)` | list | Fisher-Yates in place, returns the same list |
| `runtime.random.bytes(count)` | bytes | `count` cryptographically random bytes |
| `runtime.random.uuid()` | string | random UUIDv4 |

## runtime.image

`runtime.image.load(path)` loads a PNG/BMP/TGA/JPEG/GIF via stb_image and returns `{width, height, pixels}` where `pixels` is a `runtime.bytes` buffer of RGBA data (4 bytes per pixel). See the [game library](game-library) for blitting images to a canvas.

## runtime.audio

Windows-only (returns an error elsewhere):

- `runtime.audio.play(path)` - play a WAV file, non-blocking
- `runtime.audio.beep(freq, ms)` - synthesize a sine tone; `freq` 20-20000 Hz, `ms` 1-60000
- `runtime.audio.stop()` - stop playback

## runtime.gui

Windows (Win32) and Linux (GTK3) only. `runtime.gui.available()` reports whether a backend exists and `runtime.gui.backend()` names it. The full widget/canvas/event API - windows, labels, buttons, text fields, drawing canvases, key/mouse polling, `on`/`off` event handlers, `pump`/`run` - is documented with examples in the [game library](game-library) under "runtime primitives it sits on". For most applications `get gauglib game` is the friendlier entry point.

## Neighboring namespaces

- `runtime.bytes.*` - binary buffers: [bytes library](bytes-library)
- `runtime.dll.*` / `runtime.cc.*` - dynamic libraries and C compilation: [dll library](dll-library)
- `runtime.hash.*` - SHA-256, SHA3-256, Argon2id: [hash library](hash-library)
- `gc.*` - garbage collector controls: [Garbage Collection](../Features/garbage-collector)
- `task.*` / `threads.*` / `async`/`await` - concurrency: [Asynchronous Calls](../AdvancedFeatures/asyncCall)
- `gaug.*` - version and safe-mode queries: [gaug library](gaug-library)
