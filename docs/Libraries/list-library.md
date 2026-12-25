# List Library

Lists are created with `[v1, v2, ...]` literals or `list.new()`, read and written with `l[i]` / `l[i] = v`, iterated with `for x in l`, and measured with `len(l)`. The `list.*` functions cover everything `[]` can't express. `==` on lists compares identity - use `list.indexOf`/`list.contains` or element-wise checks for equality.

## Constructors

::: fn list.new
param size?: number - optional capacity reservation
returns list
> An empty list. A numeric argument reserves capacity up front (range 0 to 2^28).

```gaug
var l = list.new();
print(l);    # []
```
:::

::: fn list.filled
param size: number
param value: any
returns list
> A list of `size` copies of `value`. Numeric fills use a packed number representation internally - the fastest way to build large numeric arrays (sieves, score tables, buffers of doubles):

```gaug
var sieve = list.filled(1000000, 1);
sieve[0] = 0;                  # still packed - element access stays fast
var words = list.filled(3, "x");   # [x, x, x]
```
:::

## Adding and removing

::: fn list.push
param l: list
param value: any
> Appends `value` to `l` - mutates in place.

```gaug
var l = [];
list.push(l, "a");
list.push(l, "b");
print(l);    # [a, b]
```
:::

::: fn list.insert
param l: list
param index: number
param value: any
> Inserts `value` at `index`, shifting later elements right.

```gaug
var l = [5, 6];
list.insert(l, 1, 99);
print(l);    # [5, 99, 6]
```
:::

::: fn list.pop
param l: list
param index?: number
returns value
> Removes and returns an element - the last one by default, or `index` if given.

```gaug
var l = [1, 2, 3];
print(list.pop(l));      # 3
print(list.pop(l, 0));   # 1
print(l);                # [2]
```
:::

::: fn list.remove
param l: list
param index: number
> Removes the element at `index` without returning it.

```gaug
var l = [1, 2, 3];
list.remove(l, 1);
print(l);    # [1, 3]
```
:::

## Reading

::: fn list.get
param l: list
param index: number
returns value
> Element at `index` - same as `l[index]` but as a function call.

```gaug
print(list.get([10, 20], 1));    # 20
```
:::

::: fn list.slice
param l: list
param start: number
param end?: number
returns list
> A new list with elements `start` through `end` (exclusive). Negative indices count from the end.

```gaug
var l = [1, 2, 3, 4];
print(list.slice(l, 1, 3));      # [2, 3]
print(list.slice(l, -2));        # [3, 4]
```
:::

::: fn list.indexOf
param l: list
param value: any
returns number
> Index of the first `==`-equal element, or `-1`.

```gaug
print(list.indexOf([5, 6, 7], 6));    # 1
print(list.indexOf([5, 6, 7], 9));    # -1
```
:::

::: fn list.contains
param l: list
param value: any
returns boolean
> Whether any element equals `value`.

```gaug
print(list.contains([5, 6, 7], 6));    # true
```
:::

## Transforming

::: fn list.map
param l: list
param f: function - called with each element
returns list
> Applies `f` to every element; returns a new list, same order. `l` is not modified.

```gaug
print(list.map([1, 2, 3], (x) -> ( return x * 10; )));    # [10, 20, 30]
```
:::

::: fn list.filter
param l: list
param f: function - truthy keeps the element
returns list
> Elements where `f` returns truthy.

```gaug
print(list.filter([1, 2, 3, 4], (x) -> ( return x % 2 == 0; )));    # [2, 4]
```
:::

::: fn list.find
param l: list
param f: function
returns value or null
> First element where `f` returns truthy, or `null`.

```gaug
print(list.find([1, 2, 3], (x) -> ( return x > 1; )));    # 2
```
:::

::: fn list.findIndex
param l: list
param f: function
returns number
> Index of the first match, or `-1`.

```gaug
print(list.findIndex([10, 20, 30], (x) -> ( return x > 15; )));    # 1
```
:::

::: fn list.reduce
param l: list
param f: function - called as `f(acc, element)`
param init?: any - seeds `acc`; without it the first element is the seed
returns value
> Folds the list left to right. Errors on an empty list with no `init`.

```gaug
print(list.reduce([1, 2, 3, 4], (a, x) -> ( return a + x; ), 0));    # 10
print(list.reduce([1, 2, 3, 4], (a, x) -> ( return a + x; )));       # 10
print(list.reduce([1, 2, 3], (a, x) -> ( return a * x; )));          # 6
```
:::

## Ordering and copying

::: fn list.sort
param l: list
param cmp?: function
returns list - `l` itself
> Sorts `l` **in place** and returns it. Without `cmp`, orders by type rank (null < bool < number < string < list < dict) then by value. With `cmp`, the comparator must return a *number* - negative keeps `a` before `b`, positive puts `a` after (qsort-style, not a boolean):

```gaug
var l = [3, 1, 2];
list.sort(l);
print(l);    # [1, 2, 3]

list.sort(l, (a, b) -> (
    if (a > b) -> ( return 1; );
    return -1;
));
```
:::

::: fn list.reverse
param l: list
returns list - `l` itself
> Reverses `l` in place and returns it.

```gaug
var l = [1, 2, 3];
list.reverse(l);
print(l);    # [3, 2, 1]
```
:::

::: fn list.copy
param l: list
param deep?: boolean
returns list
> Shallow copy by default; `true` as the second argument deep-copies nested lists and dicts.

```gaug
var copy = list.copy(l);
var deep = list.copy(l, true);
```
:::

::: fn list.concat
param a: list
param b: list
returns list
> A new list with `a`'s elements followed by `b`'s. Neither input is modified.

```gaug
print(list.concat([1, 2], [3, 4]));    # [1, 2, 3, 4]
```
:::
