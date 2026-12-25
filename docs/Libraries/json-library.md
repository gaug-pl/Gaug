# JSON Library

JSON encoding and decoding. JSON lives in a package, not the core -
fetch it with:

```gaug
get gauglib json;
```

If `gauglib` does not list `json` in your registry, load a local copy
instead:

```gaug
get gaugpathlib "./libs/json";
```

## `json.encode`

::: fn json.encode
param value: any Gaug value
returns string
> Serializes a value to a JSON string.

Gaug lists become JSON arrays, dictionaries become JSON objects, and
strings/numbers/booleans map to their JSON counterparts.

```gaug
json.encode({("name") = "gaug", ("tags") = {"lang", "fast"}});
# {"name":"gaug","tags":["lang","fast"]}
```
:::

## `json.decode`

::: fn json.decode
param text: string
returns Gaug value
> Parses a JSON string back into Gaug values - objects become
> dictionaries, arrays become lists.

```gaug
var data = json.decode("{\"status\": \"ok\", \"count\": 3}");
print(data.status);    # ok
print(data.count);     # 3
```
:::

::: warning
`json.decode` raises an error on malformed JSON - wrap it in
`attempt`/`except` when parsing untrusted input:

```gaug
var parsed = attempt () -> (
    json.decode(resp.body);
) except (msg) -> (
    {("error") = msg};
);
```
:::

## Working with HTTP

JSON and HTTP pair naturally - send `json.encode` output through
`http.postText` and parse replies with `json.decode`:

```gaug
get gauglib http;
get gauglib json;

var resp = http.postText(
    "https://api.example.com/items",
    json.encode({("name") = "gaug"}),
    "application/json",
    null
);

if (http.success(resp)) -> (
    var data = json.decode(resp.body);
    print(data.name);
);
```
