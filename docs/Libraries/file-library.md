# File Library

File and path operations. Fetch with:

```gaug
get gauglib file;
```

Every function is available without a prefix once imported - `file` is a
class whose `const global func`s are called as `file.read(...)`,
`file.write(...)`, and so on.

::: warning
File access is blocked in safe mode - every function raises an error
when `gaug.safeMode()` is true.
:::

## Reading and writing

::: fn file.exists
param path: string
returns boolean
> `true` when a file or directory exists at `path`.

```gaug
file.exists("./config.gaug");   # true / false
```
:::

::: fn file.stat
param path: string
returns dict `{size, modified, isDirectory, isFile}`
> Metadata about a path. Raises an error when the path does not exist.
:::

::: fn file.read
param path: string
returns string
> The whole file decoded as UTF-8 text. Fails if the file does not exist
> or is not valid UTF-8.

```gaug
var src = file.read("./main.gaug");
```
:::

::: fn file.readBytes
param path: string
returns buffer
> The whole file as a `runtime.bytes` buffer - the right choice for
> binary files.
:::

::: fn file.readRange
param path: string
param offset: number
param count: number
returns buffer
> `count` bytes starting at `offset`. `offset` and `count` must be
> non-negative integers.
:::

::: fn file.write
param path: string
param data: string or buffer
> Writes `data`, replacing the file. Strings are UTF-8 encoded;
> `runtime.bytes` buffers are written raw. Creates the file if needed.

```gaug
file.write("./out.bin", runtime.bytes.fromHex("deadbeef"));
```
:::

::: fn file.writeString
param path: string
param text: string
> Same as `file.write` but requires a string.
:::

::: fn file.append
param path: string
param data: string or buffer
> Appends `data` to the end of the file, creating it if needed.
:::

::: fn file.appendString
param path: string
param text: string
> Same as `file.append` but requires a string.
:::

## Directories and names

::: fn file.mkdir
param path: string
> Creates a directory (and missing parents where the platform allows).
:::

::: fn file.remove
param path: string
> Deletes a file or empty directory.
:::

::: fn file.rename
param from: string
param to: string
> Renames or moves a file.
:::

::: fn file.list
param path: string
returns list of dicts `{name, isDirectory, isFile, size}`
> Entries in a directory. Order is not guaranteed.
:::

::: fn file.listNames
param path: string
returns list of strings
> Just the entry names in a directory - cheaper than `file.list` when
> you only need names.

```gaug
var names = file.listNames("./src");
for name in names (
    print(name);
);
```
:::

## Path helpers

These are pure string operations - they never touch the filesystem, so
they work in safe mode too.

| Function | Returns |
|---|---|
| `file.cwd()` | the process working directory |
| `file.platform()` | `"windows"`, `"linux"`, ... |
| `file.join(a, b)` | `a` and `b` joined with the right separator |
| `file.dirname(path)` | everything before the last separator |
| `file.basename(path)` | the part after the last separator |
| `file.stem(path)` | basename without its extension |
| `file.extension(path)` | the extension including the dot, or `""` |
| `file.hasExtension(path)` | whether the basename contains a `.` |

```gaug
file.join("src", "main.gaug");        # "src/main.gaug" (or "src\\main.gaug")
file.dirname("src/main.gaug");       # "src"
file.basename("src/main.gaug");      # "main.gaug"
file.extension("main.gaug");         # ".gaug"
file.stem("main.gaug");              # "main"
```

::: note
For lower-level streaming I/O - open a handle, seek, read chunks -
use `runtime.fs.*` (`open`, `read`, `write`, `seek`, `tell`, `flush`,
`close`, `copy`, `stat`, `exists`, `list`, `mkdir`, `remove`, `rename`,
`readAll`, `writeAll`). The `file` package is the friendlier
whole-file/path API on top of similar primitives.
:::
