# Embedding Gaug

Gaug embeds two ways: the **C API** (`gauglanguage.h`, linked statically or through `gaug.dll`) for native hosts, and **pygaug** for Python. Both expose the same interpreter - one process-global instance, serialized execution, and the same diagnostics.

## C API

Link against `libgaug.dll.a` on Windows (with `gaug.dll` beside your executable) or compile `GaugLanguage.c` + friends directly. The canonical header ships in every release under `api/C/gauglanguage.h`, with a ready-made wrapper `api/C/gaug_embed.c/.h` for DLL consumers.

### Lifecycle and execution

```c
GaugConfig cfg = { .safe_mode = 0 };
gaug_init(&cfg);

int rc = gaug_run_string("print(1 + 1);");
/* GAUG_OK (0), GAUG_PARSE_ERROR (1), or GAUG_RUNTIME_ERROR (2) */

gaug_shutdown();
```

| function | purpose |
|---|---|
| `gaug_init(config)` / `gaug_shutdown()` | initialize / tear down the interpreter |
| `gaug_api_version()` | embed ABI version (currently 1; exports are append-only) |
| `gaug_run_string(source)` | parse and run source; returns the status code above |
| `gaug_set_vm_enabled(0)` | switch to the deprecated tree-walker (VM is default) |
| `gaug_set_debug(1)` | trace tokens and execution |
| `gaug_exit_code()` | the code passed to `runtime.os.exit` / `exit` |
| `gaug_cancel()` / `gaug_cancelled()` | cooperative cancellation from any thread |

Execution is serialized by an internal lock: scripts from multiple threads queue safely, but value/global APIs are not internally locked - call them between runs or on the thread that runs scripts.

### Errors

`gaug_last_error()` returns the formatted human-readable report (file, line, caret, hints, stack). For programmatic consumption use the structured snapshot:

```c
const GaugError *e = gaug_last_error_info();
/* e->kind    - GAUG_ERROR_* code, same values as enum.errors.* plus
                GAUG_ERROR_PARSE (1) for syntax errors
   e->file    - source label (see gaug_iam below)
   e->line, e->column, e->pos
   e->message - "file:line:col: Label: text" header, no snippet
   e->stack[] - innermost-first frames "func @ file:line:col" */
```

The snapshot is captured when the error is raised, so it survives `attempt`/`except` handling and remains valid until the next run or error.

### Statistics

```c
const GaugStats *s = gaug_stats();
/* instructions, function_calls, jit_invocations, gc_collections,
   gc_objects_freed, gc_objects_live, last_run_seconds, total_run_seconds */
```

Cumulative since `gaug_init()`; mirrors `runtime.stats()` inside scripts.

### Naming the source and passing arguments

```c
gaug_iam("script.gaug");          /* errors report "script.gaug:2:13: ..." */
gaug_set_filename("C:/app/main.gaug");  /* absolute-path variant */
gaug_set_args(2, (const char *[]){"--verbose", "out.txt"});
```

`gaug_iam` keeps the label **verbatim** (no path resolution) - use it for embedded sources that have no real file. `runtime.file` and `runtime.args` inside the script reflect both.

### VM handles

`gaug_vm_create()` / `gaug_vm_destroy()` / `gaug_vm_run_source()` isolate bytecode state per handle (compiled code, stacks, frames). Handles share the interpreter globals and serialize through the same lock. `gaug_vm_serialize`/`gaug_vm_deserialize` export/import compiled bytecode - blobs round-trip within a process/session.

### Host functions and values

```c
GaugValue *(*fn)(void *user, GaugValue *const *args, int argc,
                 const char **error);
gaug_register_host_function("host.greet", fn, NULL);
```

Scripts call registered names like builtins (`host.greet(...)`). `gaug_override_builtin` can replace an existing builtin. `gaug_set_global`/`gaug_get_global` bridge values both ways (dotted names publish namespaces); `gaug_value_*` constructs, inspects, and frees boxed values; `gaug_call_function` invokes script functions synchronously; `gaug_get_exports` reads a run's `export` surface.

### Customization

- `gaug_set_module_resolver` - serve `get`/`import` module sources from memory
- `gaug_register_type` / `gaug_register_type_ex` / `gaug_register_type_validator` - host-defined types for `>>> Name` annotations, including strict `*Name` validators
- `gaug_pragma_get` / `gaug_pragma_set` / `gaug_set_typecheck_default` - `!typechecker` and `!unused` defaults

## gaug_embed.h - the DLL-friendly wrapper

`api/C/gaug_embed.h` + `gaug_embed.c` mirror the full API with `gaug_embed_*` names and `GaugEmbedValue` types, so a C++ or plain-C consumer can `#include` one header and link only `gaug.dll`. Every `gaug_*` function has a `gaug_embed_*` counterpart, including `gaug_embed_last_error_info()`, `gaug_embed_stats()`, and `gaug_embed_iam()`.

## pygaug (Python)

`pip install pygaug` (or build from source - it bundles `gaug.dll`/`libgaug`). The module is `pygaug`:

```python
import pygaug

pygaug.init()
pygaug.iam("script.gaug")        # diagnostics report "script.gaug:2:13: ..."
pygaug.set_args(["--verbose"])

rc = pygaug.run(source)          # raises RuntimeError on failure
# or: rc = pygaug.run_no_raise(source)

err = pygaug.last_error()        # formatted report string
pygaug.exit_code()
pygaug.cancelled()
pygaug.shutdown()
```

Notable functions beyond the basics:

- `pygaug.set_vm_enabled(False)` - tree-walker; `pygaug.set_debug(True)` - tracing
- `pygaug.call_function(name, *args)` / `call_function_value` - invoke script functions from Python
- `pygaug.set_global` / `get_global` / `value` - move values across the boundary (`GaugValue` boxes mirror the C API)
- `pygaug.register(kind, name, value)` - publish Python callables as Gaug host functions (`kind="func"`), values as globals (`"var"`/`"const"`), or dict-shaped classes (`"class"`)
- `pygaug.list_functions()` / `exports()` / `exports_value()` / `list_types()` - introspection
- `pygaug.pragma` - get/set `!typechecker` and `!unused` defaults (`pygaug.pragma.typechecker`, `.unused`)
- `pygaug.api_version()` - embed ABI version

Runtime errors surface as Python `RuntimeError` with the full Gaug diagnostic (file, line, caret, hints, stack) in the message; `run_no_raise` returns the status code instead.
