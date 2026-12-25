# Dictionary Library

Dictionaries are created with `{("key") = value}` pairs or plain `{v1, v2}` value lists, read with `d<"key">`, and written with `d<"key"> = v` (which creates the key if missing). `len(d)` counts entries. The `dict.*` functions cover the operations `<>` can't express.

```gaug
var d = {
    ("host") = "localhost";
    ("port") = 8080;
};
print(d<"host">);        # localhost
d<"debug"> = true;       # creates the key
print(len(d));           # 3
```

::: fn dict.has
param d: dict
param key: any
returns boolean
> Whether the key exists.

```gaug
print(dict.has(d, "host"));    # true
print(dict.has(d, "missing")); # false
```
:::

::: fn dict.keys
param d: dict
returns list
> All keys, as a list.

```gaug
print(dict.keys(d));    # [host, port, debug]
```
:::

::: fn dict.values
param d: dict
returns list
> All values, as a list - order matches `dict.keys`.

```gaug
print(dict.values(d));  # [localhost, 8080, true]
```
:::

::: fn dict.set
param d: dict
param key: any
param value: any
> Sets a key - same as `d<"key"> = value` but works when the key is dynamic.

```gaug
var k = "dynamic";
dict.set(d, k, 42);
print(d<"dynamic">);    # 42
```
:::

::: fn dict.remove
param d: dict
param key: any
> Deletes a key. Removing a missing key is not an error.

```gaug
dict.remove(d, "debug");
print(dict.has(d, "debug"));    # false
```
:::

::: fn dict.copy
param d: dict
param deep?: boolean
returns dict
> Shallow copy by default; pass `true` as the second argument for a deep copy that clones nested lists and dicts too.

```gaug
var shallow = dict.copy(d);
var deep = dict.copy(d, true);
```
:::

::: warning
`==` on dicts compares identity, not contents - two equal dicts are not `==`. Compare `dict.keys`/`dict.values` or serialize to check equality.
:::

::: fn dict.merge
param target: dict
param source: dict
returns dict - `target`
> Copies every key from `source` into `target`, overwriting existing keys.

```gaug
var base = {("name") = "World", ("score") = 0};
var extra = {("score") = 10, ("level") = 2};
var merged = dict.merge(base, extra);
print(merged);    # {name: World, score: 10, level: 2}
```
:::
