# DLL Library

This library lets you load native shared libraries (DLLs on Windows, `.so` files on Linux/Android) and call their exported C functions directly from Gaug.

::: warning
Calling into native code is unsafe - a wrong signature can crash the process. `runtime.dll` is not available in safe mode.
:::

::: fn runtime.dll.load
param path: string
returns handle
> Loads a library and returns a handle. The library stays loaded until the handle is closed or garbage-collected.

```gaug
var lib = runtime.dll.load("user32.dll");
var libc = runtime.dll.load("libc.so.6");
```
:::

::: fn runtime.dll.call
param handle: the value from `runtime.dll.load`
param name: string - exported function name
param signature: string
param ...args: values matching the signature
returns the function's result
> Looks up the exported function `name` and calls it.

The signature is a string whose **first character is the return type** and whose remaining characters give **one type per argument**:

| Char | C type | Gaug value |
|------|--------|------------|
| `i` | `int32_t` | number |
| `I` | `uint32_t` | number |
| `l` | `int64_t` / `long` | number |
| `L` | `uint64_t` / `unsigned long` | number |
| `d` | `double` | number |
| `p` | `void *` | number (pointer as integer) |
| `s` | `char *` | Gaug string |
| `b` | `unsigned char *` | `runtime.bytes` buffer |
| `v` | `void` | return only |

```gaug
var k = runtime.dll.load("kernel32.dll");
var pid = runtime.dll.call(k, "GetCurrentProcessId", "l");
print(pid);  # this process id

var u = runtime.dll.load("user32.dll");
var w = runtime.dll.call(u, "GetSystemMetrics", "ii", 0);  # screen width
print(w);

var m = runtime.dll.load("msvcrt.dll");
print(runtime.dll.call(m, "sqrt", "dd", 2.0));  # 1.41421...

# 's' return: the callee's char* is copied into a Gaug string
var f = runtime.dll.load("./ffitest.dll");
print(runtime.dll.call(f, "greet", "ss", "gaug"));  # hi gaug!
```

Notes:
- Pointers are passed as numbers - values above 2^53 lose precision.
- Up to 8 arguments. The signature length must equal the argument count + 1.
- `float`/`short`/struct arguments and returns are not supported - use `d`, `i`, `l`.
- The call releases the GIL while the native code runs, so other Gaug threads keep working.
:::

::: fn runtime.dll.close
param handle: the value from `runtime.dll.load`
> Unloads the library immediately. The handle becomes invalid afterwards.

```gaug
var lib = runtime.dll.load("foo.dll");
runtime.dll.call(lib, "Init", "v");
runtime.dll.close(lib);
```
:::

::: fn runtime.dll.available
returns boolean
> `true` when native library loading is supported on this platform.
:::

## Compiling C at runtime

`runtime.cc` compiles C source into a native library at runtime and returns the same kind of handle `runtime.dll.load` produces, so `runtime.dll.call` works on it unchanged.

Two compiler backends are tried in order:

1. **TinyCC (`libtcc`)** — an embedded in-process compiler. Gaug ships `libtcc` under `native/tcc/` next to the sources; it is also found via the `GAUG_TCC_DIR` environment variable, the default library search (the executable's directory and `PATH`), or `<exe dir>/native/tcc/`. Compiles take milliseconds and need no external toolchain. TinyCC is LGPL-2.1 — see `native/tcc/COPYING.txt`.
2. **System compiler** — `cc`, `gcc`, `clang`, or `tcc` on `PATH` (well-known MSYS2 locations are also probed on Windows), or an explicit path in `GAUG_CC`. Slower (process spawn + full optimization) but produces higher-quality code.

::: warning
Compiled code is arbitrary native code with full process access — pointers are unchecked and a bad signature or bug can crash the process. `runtime.cc` is **not** available in safe mode.
:::

::: fn runtime.cc.available
returns boolean
> `true` when a C compiler backend is available — embedded TinyCC or a system compiler on `PATH`/`GAUG_CC`.
:::

::: fn runtime.cc.compile
param source: string - C source code
returns handle
> Compiles `source` to a temporary shared library and loads it.

```gaug
var lib = runtime.cc.compile(
    "int add(int a, int b) { return a + b; }\n"
    + "double hypot2(double x, double y) { return x*x + y*y; }\n"
);
print(runtime.dll.call(lib, "add", "iid", 2, 3));       # 5
print(runtime.dll.call(lib, "hypot2", "ddd", 3.0, 4.0)); # 25
runtime.dll.close(lib);
```

Note: `{` inside a Gaug string starts interpolation, so literal braces in C code must be doubled (`{{`/`}}`). The escapes are only processed in string literals that also contain `{`, so keep each C function inside a single string literal (or balance the braces within each piece).
:::

::: fn runtime.cc.compileFile
param path: string - path to a `.c` file
returns handle
> Same as `runtime.cc.compile`, but reads the source from a file. Prefer this for larger sources — it avoids string escaping entirely.

```gaug
var lib = runtime.cc.compileFile("native/fastpath.c");
print(runtime.dll.call(lib, "checksum", "ip", ptr, len));
runtime.dll.close(lib);
```
:::

Compilation errors are reported as runtime errors with the compiler's diagnostics. Unload the result with `runtime.dll.close` when done.
