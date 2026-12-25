# Loops

Gaug has three loop forms. All of them support `break`, `continue`, labels, and `return`, and all propagate those controls correctly through `attempt`, `with`, and function calls.

## `while`

The general loop. The condition is re-evaluated before every iteration:

```gaug
var i = 0;
while (i < 10) -> (
    print(i);
    i += 1;
);
```

`while (true)` is the idiomatic infinite loop - break out with `break` or a label.

## `for x in list`

Iterates every element of a list (or any iterable value):

```gaug
var items = ["a", "b", "c"];
for item in items (
    print(item);
)
```

The loop variable keeps its last value after the loop ends.

## `for i in a..b`

Iterates a number from `a` up to **but not including** `b`:

```gaug
var total = 0;
for i in 0..10 -> (
    total += i;        # adds 0 through 9
)
```

Both bounds are full expressions, evaluated once, left to right:

```gaug
for i in start..end + 1 -> ( ... )
for i in compute(2)..compute(4) -> ( ... )
```

If `a >= b` the body never runs. Fractional bounds work - `for x in 0.5..3.5` yields `0.5`, `1.5`, `2.5`. Non-number bounds are a runtime error.

The `->` before the body is required for range loops (list `for ... in` takes the block directly) so the end bound can't be mistaken for a call.

## `break`, `continue`, and labels

Plain `break`/`continue` target the innermost loop. For nested loops, label the loop with `lab 'name'` after its closing paren and target it with `break lab 'name'` / `continue lab 'name'`:

```gaug
var outer = 0;
var inner = 0;
while (outer < 3) -> (
    outer += 1;
    var j = 0;
    while (j < 5) -> (
        j += 1;
        if (j == 2) -> ( continue lab 'inner'; );
        if (outer == 2 and j == 3) -> ( break lab 'outer'; );
        inner += 1;
    ) lab 'inner';
) lab 'outer';
```

Labels work on `while`, `for ... in`, and range loops alike, and they survive `attempt`/`except` - a `continue` inside an exception handler still reaches the right loop.

## Which loop to use

- Counting or stepping by a number → `for i in a..b` (or `while` when the step isn't 1)
- Visiting every element of a list → `for x in items`
- Everything else → `while`

Hot numeric loops are what the JIT accelerates, so `for i in 0..n` over packed numeric lists is the fastest idiom in the language.

## Counting loops collapse to O(1)

A range loop whose body only accumulates a constant into a variable doesn't iterate at all - the runtime multiplies once and adds the total:

```gaug
var count = 0;
for a in 0..100000000 -> (
    count += 5;        # becomes count += 5 * 100000000 - instant
)
```

This works for plain `+=`/`-=` of a number literal or loop-invariant value, including typed accumulators like `var count >>> int`. Once the body does anything else - reads the loop variable, calls a function, touches another variable - the loop runs normally.
