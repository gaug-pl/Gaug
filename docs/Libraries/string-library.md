# String Library

Strings are immutable sequences of characters created with `"..."` or `'...'` - both interpolate `{expr}`. Indexing `s[i]` reads a single-character string; `len(s)` counts characters. The `string.*` functions cover the rest.

## Inspecting

::: fn string.find
param s: string
param sub: string
returns number
> Index of the first occurrence of `sub`, or `-1`.

```gaug
print(string.find("hello", "ll"));    # 2
print(string.find("hello", "z"));     # -1
```
:::

::: fn string.startswith
param s: string
param prefix: string
returns boolean

```gaug
print(string.startswith("hello", "he"));    # true
```
:::

::: fn string.endswith
param s: string
param suffix: string
returns boolean

```gaug
print(string.endswith("hello", "lo"));    # true
```
:::

::: note
There is no `string.len` - `len(s)` is a core builtin and works on strings, lists, dicts, and buffers.
:::

## Extracting and building

::: fn string.sub
param s: string
param start: number
param end?: number
returns string
> Substring from `start` to `end` (exclusive). `end` defaults to the string's length. Out-of-range indexes clamp to the string bounds - negative `start` becomes `0`, oversized `end` becomes the length.

```gaug
print(string.sub("hello world", 6));       # world
print(string.sub("hello world", 0, 5));    # hello
print(string.sub("hello", -3));            # hello - negative start clamps to 0
```
:::

::: fn string.split
param s: string
param sep: string - cannot be empty
returns list of strings
> Splits on `sep`.

```gaug
print(string.split("a,b,c", ","));    # [a, b, c]
print(string.split("one two", " "));  # [one, two]
```
:::

::: fn string.join
param list: list of strings
param sep: string
returns string
> Joins with `sep` between elements - **list first, separator second**.

```gaug
print(string.join(["a", "b", "c"], "-"));    # a-b-c
```
:::

::: fn string.repeat
param s: string
param n: number
returns string
> `s` repeated `n` times.

```gaug
print(string.repeat("ab", 3));    # ababab
```
:::

::: fn string.replace
param s: string
param from: string
param to: string
returns string
> Replaces **every** occurrence of `from` with `to`.

```gaug
print(string.replace("aaa", "a", "b"));              # bbb
print(string.replace("a-b-c", "-", "+"));           # a+b+c
```
:::

::: fn string.reverse
param s: string
returns string
> Reversed copy.

```gaug
print(string.reverse("gaug"));    # guag
```
:::

## Padding

::: fn string.padStart
param s: string
param width: number - whole number, 0 to 1000000
param pad?: string - defaults to a single space
returns string
> Pads `s` on the left with `pad` until it is `width` characters long. Returns `s` unchanged when it already meets `width`.

```gaug
print(string.padStart("5", 3, "0"));    # 005
```
:::

::: fn string.padEnd
param s: string
param width: number - whole number, 0 to 1000000
param pad?: string - defaults to a single space
returns string
> Same as `padStart` but pads on the right.

```gaug
print(string.padEnd("5", 3));           # "5  "
```
:::

## Case

::: fn string.upper
param s: string
returns string

```gaug
print(string.upper("hello"));    # HELLO
```
:::

::: fn string.lower
param s: string
returns string

```gaug
print(string.lower("HeLLo"));    # hello
```
:::

::: fn string.trim
param s: string
returns string
> Strips leading and trailing whitespace.

```gaug
print(string.trim("  hi  "));    # hi
```
:::

## Formatting

::: fn string.format
param template: string
param ...args: any - positional values, or one dict for `{name}` placeholders
returns string
> `{0}`, `{1}`, ... placeholders take positional arguments; `{name}` placeholders take a single dict argument. `{{` and `}}` escape literal braces - and because `{...}` is *also* Gaug's string interpolation, the template itself needs `{{`/`}}` escapes in source:

```gaug
print(string.format("{{0}} plus {{1}} equals {{2}}", 1, 2, 3));
# 1 plus 2 equals 3

print(string.format("Hello {{name}}!", {("name") = "gaug"}));
# Hello gaug!
```

For simple cases, `"text {expr} text"` interpolation is shorter - `string.format` earns its keep with positional reuse (`{0}` twice) and dict-driven templates.
:::

## Characters

::: fn string.ord
param s: string
returns number
> Unicode code point of the first character.

```gaug
print(string.ord("A"));    # 65
```
:::

::: fn string.chr
param n: number
returns string
> Single-character string for code point `n`.

```gaug
print(string.chr(66));    # B
```
:::

## URL encoding

::: fn string.urlencode
param s: string
returns string
> Percent-encoding for query strings and paths - alphanumerics and `-_.~` pass through, everything else becomes `%XX`.

```gaug
print(string.urlencode("a b&c"));     # a%20b%26c
```
:::

::: fn string.urldecode
param s: string
returns string

```gaug
print(string.urldecode("a%20b%26c")); # a b&c
```
:::
