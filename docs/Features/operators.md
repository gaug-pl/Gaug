# Operators

Gaug has four operator families: arithmetic, assignment, logical, and relational - plus indexing. All binary operators are left-associative; parentheses override precedence as usual.

## Arithmetic

| Operator | Meaning | Notes |
|---|---|---|
| `a + b` | add | if either side is a string, both convert to text and concatenate |
| `a - b` | subtract | |
| `a * b` | multiply | |
| `a / b` | divide | floating-point; `x / 0` yields `inf`, not an error |
| `a % b` | remainder | result takes the sign of the divisor: `-7 % 3` is `2`; division by zero is an error |
| `-a` | negate | unary minus, numbers only |

```gaug
print(5 + 10);          # 15
print("n=" + 5);        # "n=5" - string concatenation
print(17 % 5);          # 2
print(-7 % 3);          # 2
print(20 / 0);          # inf
```

## Assignment

`=` assigns; `+=` and `-=` read, operate, and store back. Both work on plain variables and on index targets (`l[0]`, `d<"k">`).

```gaug
var a = 5;
a += 3;                 # 8
a -= 1;                 # 7

var l = [1, 2, 3];
l[0] += 10;             # [11, 2, 3]

var d = {("k") = 1};
d<"k"> += 4;            # {("k") = 5}
```

There are no `*=`/`/=`/`%=` forms - write `a = a * 2`. `const` bindings reject every assignment form.

## Logical

`and`, `or`, and `not` return strict booleans and short-circuit. Falsy values are `false`, `null`, and `0`; everything else - including `""` - is truthy.

```gaug
print(1 and 2);              # true
print(0 or "fallback");     # true - or returns a boolean, not the operand
print(null and 5);           # false
print("" and true);          # true - empty string is truthy

if (name and score > 0) -> ( print("both truthy"); );
if (not done) -> ( print("still going"); );
```

## Relational

| Operator | Meaning |
|---|---|
| `a == b` | equal - lists and dicts compare by identity, not contents |
| `a != b`, `a ~= b` | not equal (`~=` can invoke an `init::nequal` overload on class instances) |
| `a < b`, `a <= b`, `a > b`, `a >= b` | ordering - **numbers only**; strings and other types raise a runtime error |

```gaug
if (score >= 100) -> ( print("century"); );
if (name == "gaug") -> ( print("hi"); );
if (l1 == l2) -> ( ... )   # same list object? identity, not contents
```

`==`/`!=` accept any pair of values; ordering operators require numbers on both sides.

## Bitwise

`&`, `|`, `^`, `<<`, and `>>` operate on the low 32 bits of each operand, treated as an **unsigned** 32-bit value. Operands are converted with ToUint32 semantics: non-integers truncate toward zero, negatives wrap modulo 2^32, NaN/Inf become 0. The result is always in `[0, 4294967295]`. Shift counts are masked with `& 31`, and `>>` is a **logical** (zero-fill) shift.

| Operator | Meaning |
|---|---|
| `a & b` | bitwise and |
| `a \| b` | bitwise or |
| `a ^ b` | bitwise xor |
| `a << b` | shift left |
| `a >> b` | shift right (logical) |

Both operands must be numbers - bools and other types raise a runtime error, same as arithmetic.

```gaug
print(5 & 3);        # 1
print(5 | 3);        # 7
print(5 ^ 3);        # 6
print(1 << 4);       # 16
print(256 >> 4);     # 16
print(-1 & 0xFF);    # 255 - -1 wraps to 0xFFFFFFFF first
print(1 << 31);      # 2147483648
print(2147483648 >> 31);  # 1 - logical shift keeps the top bit's place value
```

Precedence follows C: `<<`/`>>` bind tighter than comparisons but looser than `+`/`-`; `&` binds tighter than `^`, which binds tighter than `|`, all looser than `==`/`!=` and tighter than `and`/`or`.

## Indexing

| Syntax | Works on | Example |
|---|---|---|
| `a[i]` | list, string, buffer | `l[0]`, `"hi"[1]` → `"i"` |
| `a[i] = v` | list only | `l[0] = 9` |
| `a[i] op= v` | list only | `l[0] += 1` |
| `d<"key">` | dict | `d<"host">` |
| `d<"key"> = v` / `op=` | dict | `d<"port"> += 1` |

```gaug
var l = [10, 20, 30];
print(l[1]);            # 20

var d = {("name") = "gaug"};
print(d<"name">);       # gaug
d<"name"> = "world";
```

Indices are zero-based and bounds-checked; out-of-range access is a runtime error with a hint. Dictionaries must use `<"key">` - `d["key"]` is a parse-level type error.
