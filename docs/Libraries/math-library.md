# Math Library

All `math.*` functions take and return numbers (doubles). For remainders use the `%` operator - there is no `math.modulo`.

## Constants

::: const math.pi
type number
value 3.141592653589793
:::

::: const math.inf
type number
value +infinity
:::

::: const math.low
type number
value -9223372036854775808 (LLONG_MIN)
> The lowest integer value.
:::

## Rounding

::: fn math.floor
param x: number
returns number
> Round toward -infinity.

```gaug
print(math.floor(3.7));    # 3
```
:::

::: fn math.ceil
param x: number
returns number
> Round toward +infinity.

```gaug
print(math.ceil(3.2));     # 4
```
:::

::: fn math.round
param x: number
returns number
> Round to nearest.

```gaug
print(math.round(3.5));    # 4
```
:::

::: fn math.abs
param x: number
returns number
> Absolute value.

```gaug
print(math.abs(-5));       # 5
```
:::

::: fn math.sign
param x: number
returns number
> `-1`, `0`, or `1`.

```gaug
print(math.sign(-5));      # -1
```
:::

To truncate toward zero use the core `integerify(x)` builtin, not a math function.

## Powers and roots

::: fn math.sqrt
param x: number
returns number
> Square root - errors on negative input.

```gaug
print(math.sqrt(16));              # 4
```
:::

::: fn math.pow
param x: number
param y: number
returns number
> `x` to the `y`.

```gaug
print(math.pow(2, 10));            # 1024
```
:::

::: fn math.hypot
param ...args: number - 2 to 64 arguments
returns number
> Euclidean norm of the arguments.

```gaug
print(math.hypot(3, 4));           # 5
```
:::

## Trigonometry

Angles are radians; `math.deg`/`math.rad` convert.

::: fn math.sin
param x: number
returns number
> Sine.

```gaug
print(math.sin(math.pi / 2));      # 1
```
:::

::: fn math.cos
param x: number
returns number
> Cosine.
:::

::: fn math.tan
param x: number
returns number
> Tangent.
:::

::: fn math.asin
param x: number
returns number
> Arc sine.
:::

::: fn math.acos
param x: number
returns number
> Arc cosine.
:::

::: fn math.atan
param x: number
returns number
> Arc tangent.
:::

::: fn math.atan2
param y: number
param x: number
returns number
> Two-argument arctangent, correct quadrant.

```gaug
print(math.atan2(1, 1));           # 0.785398
```
:::

::: fn math.deg
param r: number - radians
returns number
> Convert radians to degrees.

```gaug
print(math.deg(math.pi));          # 180
```
:::

::: fn math.rad
param d: number - degrees
returns number
> Convert degrees to radians.
:::

## Logarithms and exponentials

::: fn math.log
param x: number
returns number
> Natural logarithm.

```gaug
print(math.log(10));                              # 2.302585
print(math.log(100) / math.log(10));              # log10(100) = 2
```
:::

There is no `math.e` or `math.exp` - `math.pow` covers exponentials:

```gaug
print(math.pow(2.718281828459045, 2));            # e^2 ≈ 7.389056
```

## Min, max, clamp, lerp

::: fn math.min
param ...args: number - 1 to 64 arguments
returns number
> Smallest argument.

```gaug
print(math.min(3, 1, 2));        # 1
```
:::

::: fn math.max
param ...args: number - 1 to 64 arguments
returns number
> Largest argument.

```gaug
print(math.max(3, 1, 2));        # 3
```
:::

::: fn math.clamp
param x: number
param lo: number
param hi: number
returns number
> `x` bounded to `[lo, hi]`.

```gaug
print(math.clamp(15, 0, 10));    # 10
```
:::

::: fn math.lerp
param a: number
param b: number
param t: number
returns number
> Linear interpolation `a + (b-a)*t`.

```gaug
print(math.lerp(0, 10, 0.5));    # 5
```
:::

## Predicates

::: fn math.isNaN
param x: number
returns boolean
> Whether `x` is NaN (`0/0` produces one).

```gaug
print(math.isNaN(0/0));     # true
```
:::

::: fn math.isInf
param x: number
returns boolean
> Whether `x` is ±infinity (`1/0` produces one).

```gaug
print(math.isInf(1/0));     # true
```
:::

## Random

::: fn math.random
returns number
> Uniform double in `[0, 1)`.
:::

::: fn math.randomseed
param n: number
> Seed the generator for reproducible sequences.

```gaug
math.randomseed(42);
var roll = math.floor(math.random() * 6) + 1;    # die: 1-6
```
:::
