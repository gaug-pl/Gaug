# env Library

Environment variables - process env, not `.env` files. Load with `get gauglib env;` (install first with `gaug package install env` if needed).

```gaug
get gauglib env;

var path = env.get("PATH");
if (not path) -> ( print("PATH is not set"); );

if (env.has("HOME")) -> ( print("home is set"); );

var editor = env.getOr("EDITOR", "notepad");    # fallback when unset
```

::: fn env.get
param name: string - must be non-empty
returns string or null
> Value of the environment variable `name`, or `null` when unset.
:::

::: fn env.has
param name: string
returns boolean
> Whether the variable is set.
:::

::: fn env.getOr
param name: string
param fallback: any
returns value
> `env.get(name)` with a fallback for unset variables.
:::

For lower-level control - listing all variables, setting, unsetting - the built-in `runtime.env.*` namespace does that directly: `runtime.env.get`, `runtime.env.set`, `runtime.env.unset`, `runtime.env.keys`.
