# HTTP Library

HTTP client. Fetch with:

```gaug
get gauglib http;
```

Built on `runtime.http.request`, with helpers for the common verbs and
a uniform response shape.

::: warning
HTTP requires network access - blocked in safe mode.
:::

## Response shape

Every request returns a dict:

```
{ ok: bool, status: number, body: string, headers: dict, error: string }
```

- `ok` is `true` when the request completed at the transport level -
  DNS, TLS and timeouts set it `false` and fill `error`.
- `ok` stays `true` for HTTP error statuses: a 404 or 500 is a
  successful *request* with `status` 404/500. Check `http.success(resp)`
  for "2xx only".
- `headers` is a dict of response header names to values.

```gaug
var resp = http.get("https://example.com/api");
if (resp.ok) -> (
    print("status ", resp.status);
    print(resp.body);
) else -> (
    print("request failed: ", resp.error);
);
```

## Requests

All functions take an optional `headers` dict (`{name: value}`) - pass
`null` or omit it for none.

::: fn http.get
param url: string
param headers?: dict
> Sends a GET request.
:::

::: fn http.post
param url: string
param body: string
param headers?: dict
> Sends a POST request with a string body.
:::

::: fn http.put
param url: string
param body: string
param headers?: dict
> Sends a PUT request with a string body.
:::

::: fn http.patch
param url: string
param body: string
param headers?: dict
> Sends a PATCH request with a string body.
:::

::: fn http.delete
param url: string
param body?: string
param headers?: dict
> Sends a DELETE request; the body is optional.
:::

::: fn http.head
param url: string
param headers?: dict
> Sends a HEAD request - headers only, empty body.
:::

::: fn http.options
param url: string
param headers?: dict
> Sends an OPTIONS request.
:::

::: fn http.request
param method: string
param url: string
param body: string or null
param headers: dict
> The generic form - any HTTP method. `body` must be `null` or a
> string; passing `""` would make the server see a body on methods
> like GET.
:::

## Convenience functions

::: fn http.ok
param resp: dict
returns boolean
> `resp.ok` - transport-level success.
:::

::: fn http.success
param resp: dict
returns boolean
> `ok` **and** status in 200-299 - the usual "did it work" check.
:::

::: fn http.status / http.body / http.headers / http.error
param resp: dict
> Field accessors returning `resp.status`, `resp.body`,
> `resp.headers`, `resp.error` respectively.
:::

::: fn http.postText
param url: string
param text: string
param contentType: string
param headers?: dict
> POST `text` with `Content-Type: <contentType>` merged into the
> headers. Useful for `postText(url, body, "application/json", null)`.
:::

::: fn http.getBody
param url: string
param headers?: dict
returns string
> GET a URL and return only the body (`""` on transport failure).
:::

## Utilities

::: fn http.generateUUID
returns string
> A random UUID v4 (`xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`).
:::

## Example

```gaug
get gauglib http;

var resp = http.postText(
    "https://api.example.com/items",
    "{\"name\": \"gaug\"}",
    "application/json",
    null
);

if (http.success(resp)) -> (
    print("created: ", resp.body);
) else -> (
    print("failed: status=", http.status(resp), " error=", http.error(resp));
);
```
