# Buffer Library

A friendlier wrapper over `runtime.bytes` with named read/write
functions instead of `readU32`-style names. Fetch with:

```gaug
get gauglib buffer;
```

Buffers are mutable byte sequences (max 16 MiB). All multi-byte
integers and floats are **little-endian**.

## Creating and sizing

::: fn buffer.new
param size: number - whole number, 0 to 16777216
returns buffer
> A zero-filled buffer.
:::

::: fn buffer.size
param buf: buffer
returns number
> Number of bytes in the buffer (same as `len(buf)`).
:::

## Reading and writing integers

Each pair takes `(buf, offset)` to read and `(buf, offset, value)` to
write. Bounds are checked - reading past the end is a runtime error.

| Function | Size | Range |
|---|---|---|
| `buffer.readu8` / `writeu8` | 1 byte | unsigned 0-255 |
| `buffer.readu16` / `writeu16` | 2 bytes | unsigned |
| `buffer.readu32` / `writeu32` | 4 bytes | unsigned |
| `buffer.readi8` / `writei8` | 1 byte | signed -128-127 |
| `buffer.readi16` / `writei16` | 2 bytes | signed |
| `buffer.readi32` / `writei32` | 4 bytes | signed |

```gaug
var b = buffer.new(8);
buffer.writeu32(b, 0, 123456);
buffer.writei16(b, 4, -7);
print(buffer.readu32(b, 0));   # 123456
print(buffer.readi16(b, 4));   # -7
```

## Floats

| Function | Size |
|---|---|
| `buffer.readf32` / `writef32` | 4-byte float |
| `buffer.readf64` / `writef64` | 8-byte double |

```gaug
buffer.writef64(b, 0, 3.14);
print(buffer.readf64(b, 0));   # 3.14
```

## Bulk operations

::: fn buffer.copy
param dst: buffer
param dstOff: number
param src: buffer
param srcOff: number
param count: number
> Copies `count` bytes from `src` into `dst`. Overlapping ranges are safe.
:::

::: fn buffer.fill
param buf: buffer
param offset: number
param count: number
param value: number
> Fills `count` bytes at `offset` with `value` (0-255).
:::

::: fn buffer.slice
param buf: buffer
param start: number
param count: number
returns buffer
> A new buffer holding `count` bytes copied from `start`.
:::

::: fn buffer.concat
param list: list of buffers
returns buffer
> All buffers joined into one new buffer.
:::

## Strings and hex

::: fn buffer.encode
param text: string
returns buffer
> UTF-8 bytes of `text`.
:::

::: fn buffer.decode
param buf: buffer
returns string
> UTF-8 decode; fails on invalid UTF-8 or NUL bytes.
:::

::: fn buffer.fromString / buffer.toString
> `fromString(text)` is `encode`; `toString(buf)` is `decode`.
:::

::: fn buffer.writestring
param buf: buffer
param offset: number
param text: string
> Writes `text`'s UTF-8 bytes at `offset` (no bounds pre-check beyond
> the copy itself - the buffer must be large enough).
:::

::: fn buffer.readstring
param buf: buffer
param offset: number
returns string
> Reads a NUL-terminated UTF-8 string starting at `offset`. If no NUL
> is found before the end, reads to the end of the buffer.

```gaug
var b = buffer.new(64);
buffer.writestring(b, 0, "hello");
print(buffer.readstring(b, 0));   # hello
```
:::

::: fn buffer.fromHex / buffer.toHex
> Hex string → buffer, and buffer → lowercase hex string.

```gaug
var b = buffer.fromHex("deadbeef");
print(buffer.toHex(b));   # deadbeef
```
:::

## Comparing

::: fn buffer.equals
param a: buffer
param b: buffer
returns boolean
> `true` when both buffers are byte-for-byte identical.
:::

::: note
This package wraps `runtime.bytes` - everything it offers is also
available directly as `runtime.bytes.new`, `runtime.bytes.readU32`,
`runtime.bytes.fromHex`, and so on. Use whichever naming you prefer;
the builtins need no import.
:::
