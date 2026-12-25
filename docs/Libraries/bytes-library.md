# Bytes Library (`runtime.bytes`)

`runtime.bytes` creates and manipulates raw byte buffers. A buffer is a mutable sequence of bytes (values 0-255) with a hard limit of 16 MiB. Buffers are useful for binary file formats, network protocols, hashing input, and FFI calls via [`runtime.dll`](dll-library.md).

All multi-byte integers and floats are stored **little-endian**.

## Creating buffers

::: fn runtime.bytes.new
param count: number
param fill?: number - 0-255, default 0
returns buffer
> Creates a buffer of `count` bytes, optionally filled with `fill`.

```gaug
var b = runtime.bytes.new(16);        # 16 zeroed bytes
var c = runtime.bytes.new(4, 255);    # four 0xFF bytes
```
:::

::: fn runtime.bytes.encode
param string: string
param encoding?: string - only `utf8`/`utf-8`, the default
returns buffer
> Encodes a string to its UTF-8 bytes.

```gaug
var b = runtime.bytes.encode("héllo"); # 6 bytes
```
:::

::: fn runtime.bytes.decode
param buffer: buffer
param encoding?: string - only `utf8`/`utf-8`, the default
returns string
> Decodes a buffer back to a string. Fails if the buffer is not valid UTF-8 or contains NUL bytes.

```gaug
var s = runtime.bytes.decode(runtime.bytes.encode("hi")); # "hi"
```
:::

::: fn runtime.bytes.fromHex
param string: string
returns buffer
> Parses a hex string (e.g. `"deadbeef"`) into bytes.

```gaug
var b = runtime.bytes.fromHex("cafebabe");
```
:::

::: fn runtime.bytes.toHex
param buffer: buffer
returns string
> The lowercase hex representation of a buffer.

```gaug
print( runtime.bytes.toHex(runtime.bytes.fromHex("AB12")) ); # "ab12"
```
:::

::: fn runtime.bytes.toBase64
param buffer: buffer
returns string
> Standard base64 encoding (with `=` padding).
:::

::: fn runtime.bytes.fromBase64
param string: string
returns buffer
> Decodes base64; whitespace and `=` padding are ignored.

```gaug
var b = runtime.bytes.fromBase64("aGVsbG8="); # "hello" as bytes
```
:::

## Reading and writing bytes

::: fn runtime.bytes.len
param buffer: buffer
returns number
> Number of bytes in the buffer (same as `len(buffer)`).
:::

::: fn runtime.bytes.get
param buffer: buffer
param index: number
returns number
> Reads the unsigned byte (0-255) at `index`. You can also index a buffer with `b[i]` for reads.
:::

::: fn runtime.bytes.set
param buffer: buffer
param index: number
param value: number - 0-255
> Writes a single unsigned byte.

```gaug
var b = runtime.bytes.new(2);
runtime.bytes.set(b, 0, 200);
print( runtime.bytes.get(b, 0) ); # 200
```
:::

## Multi-byte accessors

All take `(buffer, offset)` for reads and `(buffer, offset, value)` for writes. `U` variants are unsigned, `I` variants are signed. Bounds are checked.

| Function | Size | Type |
|---|---|---|
| `runtime.bytes.readU16` / `writeU16` | 2 bytes | unsigned 16-bit |
| `runtime.bytes.readU32` / `writeU32` | 4 bytes | unsigned 32-bit |
| `runtime.bytes.readI8` / `writeI8` | 1 byte | signed 8-bit (-128-127) |
| `runtime.bytes.readI16` / `writeI16` | 2 bytes | signed 16-bit |
| `runtime.bytes.readI32` / `writeI32` | 4 bytes | signed 32-bit |
| `runtime.bytes.readF32` / `writeF32` | 4 bytes | 32-bit float |
| `runtime.bytes.readF64` / `writeF64` | 8 bytes | 64-bit float |

```gaug
var b = runtime.bytes.new(12);
runtime.bytes.writeU32(b, 0, 123456);
runtime.bytes.writeF64(b, 4, 3.14);
print( runtime.bytes.readU32(b, 0) ); # 123456
print( runtime.bytes.readF64(b, 4) ); # 3.14
```

## Buffer operations

::: fn runtime.bytes.slice
param buffer: buffer
param start: number
param count?: number
returns buffer
> Copies `count` bytes starting at `start` into a new buffer. `count` defaults to the rest of the buffer.
:::

::: fn runtime.bytes.concat
param listOfBuffers: list of buffers
returns buffer
> Concatenates a list of buffers into one new buffer.

```gaug
var joined = runtime.bytes.concat([runtime.bytes.encode("a"), runtime.bytes.encode("b")]);
```
:::

::: fn runtime.bytes.copy
param dst: buffer
param dstOffset: number
param src: buffer
param srcOffset: number
param count: number
> Copies `count` bytes from `src` into `dst`. Overlapping ranges are safe.
:::

::: fn runtime.bytes.fill
param buffer: buffer
param offset: number
param count: number
param value?: number - 0-255, default 0
> Fills `count` bytes starting at `offset` with `value`.
:::

::: fn runtime.bytes.resize
param buffer: buffer
param size: number
returns buffer
> A new buffer of `size` bytes; existing content is kept and the rest zeroed. The original is unchanged.
:::

::: fn runtime.bytes.reverse
param buffer: buffer
returns buffer
> A new buffer with the bytes in reverse order.
:::

::: fn runtime.bytes.indexOf
param buffer: buffer
param needle: number or buffer - a byte value or a buffer to search for
param start?: number
returns number
> The index of the first occurrence of `needle`, or `-1`.

```gaug
var b = runtime.bytes.fromHex("0102ff0102");
print( runtime.bytes.indexOf(b, runtime.bytes.fromHex("ff")) ); # 2
```
:::

::: fn runtime.bytes.compare
param a: buffer
param b: buffer
returns number
> Byte-wise comparison: `-1`, `0`, or `1`.
:::
