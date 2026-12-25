# Hash Library

Hashing and password verification. Two equivalent surfaces exist:

- **`get gauglib hash;`** — a pure-Gaug package (`packages/hash`)
  implementing SHA-256, SHA-1, MD5, SHA3-256, Keccak-256 and Argon2id.
- **`runtime.hash.*`** — builtins backed by the C runtime. Faster, and
  always available without importing the package.

Both produce identical output for the shared algorithms.

## Package functions

Fetch with:

```gaug
get gauglib hash;
```

| Function | Signature | Notes |
|---|---|---|
| `hash.sha256(data)` | `string|buffer → hex string` | SHA-256 |
| `hash.sha1(data)` | `string|buffer → hex string` | SHA-1 (legacy) |
| `hash.md5(data)` | `string|buffer → hex string` | MD5 (legacy) |
| `hash.sha3_256(data)` | `string|buffer → hex string` | SHA3-256 |
| `hash.keccak256(data)` | `string|buffer → hex string` | Keccak-256 (pre-NIST padding) |
| `hash.argon2id(pwd, salt, t, m, lanes, outlen?)` | → PHC string | Argon2id, `outlen` defaults to 32 |
| `hash.argon2idVerify(pwd, phc)` | → `boolean` | Verifies a PHC string |

```gaug
get gauglib hash;
print(hash.sha256("abc"));
# "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"

var phc = hash.argon2id("pw", "somesalt", 3, 65536, 1);
print(hash.argon2idVerify("pw", phc));   # true
```

## `runtime.hash.sha256`

::: fn runtime.hash.sha256
param text: string
returns string
> Lowercase hex SHA-256 of `text`.

```gaug
runtime.hash.sha256("Hello!");
# "334d016f755cd6dc58c53a86e183882f8ec14f52fb05345887c8a5edd42c87b7"
```
:::

## `runtime.hash.sha3_256`

::: fn runtime.hash.sha3_256
param text: string
returns string
> Lowercase hex SHA3-256 of `text`.
:::

## Argon2id

::: fn runtime.hash.argon2id
param password: string or buffer
param salt: string or buffer - 8 to 65536 bytes
param timeCost: number - 1 to 100000 iterations
param memoryKiB: number - 8 to 4194304 KiB
param lanes: number - 1 to 256 parallelism
param outLen?: number - 4 to 4096 bytes, default 32
returns string
> A self-contained Argon2id hash in PHC format
> (`$argon2id$v=19$m=...,t=...,p=...$<salt>$<hash>`). The salt and cost
> parameters are embedded, so the string alone is enough to verify.

```gaug
var salt = runtime.random.bytes(16);
var stored = runtime.hash.argon2id("pw", salt, 3, 65536, 1);
# "$argon2id$v=19$m=65536,t=3,p=1$...$..."
```
:::

::: fn runtime.hash.argon2idVerify
param stored: string
param password: string or buffer
returns boolean
> `true` when `password` matches the Argon2id hash in `stored` -
> parameters are read from the PHC string itself.

```gaug
runtime.hash.argon2idVerify(stored, "pw");    # true
runtime.hash.argon2idVerify(stored, "no");    # false
```
:::

::: note
SHA-256/SHA3-256 are for checksums and fingerprints - never for
passwords. Use `argon2id` + `argon2idVerify` for anything credential-
related; they are memory-hard and resist GPU cracking.
:::
