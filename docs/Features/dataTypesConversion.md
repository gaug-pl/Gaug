# Converting Data Types

The `*ify` builtins convert between strings and values. Each takes exactly one argument and, for class instances, dispatches to the matching `this::*ify` cmethod - so `stringify(c)` on a `Circle` calls `Circle`'s `this::stringify`.

## `stringify(v)` → string

Renders any value as text - the same representation `print` uses.

```gaug
print(stringify(true));          # true
print(stringify([1, 2]));        # [1, 2]
print(stringify({("a") = 1}));   # {a: 1}
```

String interpolation `"{v}"` does the same thing inline.

## `numberify(v)` → number

Accepts a number (returned unchanged) or a string containing a number. Unparseable strings are an error.

```gaug
print(numberify("42.5"));    # 42.5
print(numberify(7));         # 7
print(numberify("abc"));     # error: cannot parse 'abc' as a number
```

## `integerify(v)` → number

Truncates a number toward zero. Requires a number (or a class with `this::integerify`).

```gaug
print(integerify(7.9));      # 7
print(integerify(-7.9));     # -7
```

## `floatify(v)` → number

Returns the numeric value; for whole numbers it is effectively a no-op since all Gaug numbers are doubles. Requires a number.

```gaug
print(floatify(3));          # 3
```

## `booleanify(v)` → boolean

Returns the truthiness of the value - `false` only for `false`, `null`, and `0`.

```gaug
print(booleanify("true"));    # true
print(booleanify("false"));   # true - non-empty strings are truthy
print(booleanify(0));         # false
print(booleanify("") );       # true - empty string is truthy too
```

## Inspecting instead of converting

When you need to know what a value *is* rather than convert it, use `type(v)` and `supertype(v)` - see [Builtins](builtins).
