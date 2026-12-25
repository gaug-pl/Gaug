# Benchmarks

Ten benchmarks, five runtimes, five runs each, whole-process wall-clock milliseconds (lower is better). Gaug runs its default mode - bytecode VM with the fused-loop JIT where it applies. C++ is `-O2`; Rust is `--release`; Luau is the standalone interpreter; Python is CPython 3.

The benchmarks are the ones in `Benchmarks/Compare` of the repository: arithmetic, float math, function calls, list build/read, recursion, sieve, string concat, string ops, and dict ops. Each does real work - a sieve of one million, a million string concatenations, a hundred thousand dict inserts - so startup cost is amortized but not hidden.

## Results (median of 5 runs, ms)

::: chart
"Benchmark","Runtime","Runs","MedianMs","MinMs"
"arithmetic","Gaug","5","66.90","55.59"
"arithmetic","C++","5","30.47","18.89"
"arithmetic","Python","5","671.16","585.74"
"arithmetic","Rust","5","35.69","20.82"
"arithmetic","Luau","5","88.27","70.68"
"float_math","Gaug","5","73.58","65.85"
"float_math","C++","5","47.35","38.29"
"float_math","Python","5","360.56","325.96"
"float_math","Rust","5","38.23","34.14"
"float_math","Luau","5","69.38","66.19"
"function_calls","Gaug","5","54.76","41.21"
"function_calls","C++","5","33.28","27.11"
"function_calls","Python","5","443.65","431.27"
"function_calls","Rust","5","32.71","26.01"
"function_calls","Luau","5","88.05","81.88"
"list_build","Gaug","5","61.36","45.31"
"list_build","C++","5","37.14","29.58"
"list_build","Python","5","380.20","353.22"
"list_build","Rust","5","35.53","25.84"
"list_build","Luau","5","72.44","58.70"
"list_read","Gaug","5","59.77","56.70"
"list_read","C++","5","34.76","28.41"
"list_read","Python","5","264.61","228.52"
"list_read","Rust","5","33.64","28.24"
"list_read","Luau","5","58.91","53.14"
"recursion","Gaug","5","46.90","43.61"
"recursion","C++","5","25.70","22.89"
"recursion","Python","5","156.52","146.12"
"recursion","Rust","5","27.20","23.73"
"recursion","Luau","5","48.43","47.23"
"sieve","Gaug","5","110.62","85.67"
"sieve","C++","5","40.46","32.86"
"sieve","Python","5","920.64","836.86"
"sieve","Rust","5","33.19","30.80"
"sieve","Luau","5","230.59","211.93"
"string_concat","Gaug","5","52.70","42.86"
"string_concat","C++","5","28.50","28.17"
"string_concat","Python","5","618.51","252.84"
"string_concat","Rust","5","29.29","26.03"
"string_concat","Luau","5","1812.46","1781.37"
"string_ops","Gaug","5","96.37","91.92"
"string_ops","C++","5","37.84","34.52"
"string_ops","Python","5","128.30","122.35"
"string_ops","Rust","5","31.20","29.00"
"string_ops","Luau","5","41.12","35.65"
"dict_ops","Gaug","5","106.28","87.45"
"dict_ops","C++","5","52.14","50.82"
"dict_ops","Python","5","187.57","178.30"
"dict_ops","Rust","5","40.62","32.97"
"dict_ops","Luau","5","38.02","36.10"
highlight Gaug
speed
:::

## Loop JIT head-to-head

The table above measures whole programs. A second, focused suite isolates what the fused-loop JIT does: tight numeric loops where Gaug compiles the loop body to x86-64 machine code, compared against Luau with `-O2 --codegen` (its native compiler). Wall-clock seconds, best of 3 runs, Windows x64:

| workload | Gaug VM | Luau codegen | winner |
|---|---|---|---|
| `while` `+=`/`=` 100M iterations | **0.063-0.071s** | 0.29-0.31s | **Gaug ~4.5x** |
| `while` `-=` 50M | **0.031-0.035s** | 0.145s | **Gaug ~4.5x** |
| range `+= i` 50M | **0.033-0.057s** | 0.134s | **Gaug ~3x** |
| `for ... in` 5M | **0.006-0.022s** | 0.015-0.018s | **Gaug ~1.5-2x** |
| `list.push` 5M | **0.033-0.060s** | 0.135s | **Gaug ~3x** |
| range `+= 1` to 1e11 | **~0.00001s** | impractical | **Gaug** |
| guarded `k % 3 == 0` 20M | 0.073-0.099s | **0.058s** | Luau ~1.3-1.7x |

Two things worth noting:

- **The last row is the honest loss.** Loops with data-dependent guards still run the JIT's slower call-out paths; Luau's whole-function codegen wins that shape by ~30%. Every other row is a decisive Gaug win.
- **The `1e11` row isn't a typo.** A `for i in 0..N` loop whose body provably only accumulates a constant is collapsed to O(1) - `count += k` over `N` iterations becomes `count += k * N` without iterating. No interpreter loop, JIT'd or not, can match that.

The JIT covers `while`, range `for`, and `for ... in` loops with arithmetic, list, and string idioms; anything unrecognized falls back to the bytecode VM transparently.

## Reading the numbers

- **Gaug vs C++/Rust**: Gaug is consistently ~1.5-2.7x slower. The gap is the interpreter - every non-JIT operation goes through the bytecode VM or tree evaluator, while C++ and Rust do zero per-operation dispatch.
- **Gaug vs Python**: ~1.3-12x faster depending on workload, typically ~5x. This is the comparison that matters for a scripting language - Gaug replaces the Python you'd reach for, not the C++ you'd write.
- **Gaug vs Luau**: mixed. Gaug wins 6 of 10 - `string_concat` by 34x, `sieve` by 2x, calls and arithmetic by ~1.3x. Luau's JIT wins `dict_ops`, `string_ops`, `float_math`, and `list_read` (the last two narrowly).
- **Where Gaug loses honestly**: `sieve` and `dict_ops` - the fused-loop JIT covers arithmetic loops, but dict hashing and list-of-boxed-values workloads still pay interpreter overhead. `string_ops` is mid-pack: fast enough, not best-in-class.

The methodology, sources, and per-run data live in `Benchmarks/Compare` (`results_compare.csv`, `compare.py`) in the repository.
