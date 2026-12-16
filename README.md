# radix-sort

Pure-Python implementations of radix sort, compared against merge sort, quick sort, heap sort and Python's built-in `sorted`, and an experiment to try and improve bogo sort while keeping its spirit.

Everything sorts lists of non-negative integers and has no dependencies beyond the standard library.

## Requirements

Python 3.10 or newer (`itertools.pairwise` is used in the bogosort variants).

## Layout

| Path | What it is |
| --- | --- |
| `radix_sort.py` | `naive_radix_sort` (base 10 via `log10`), `radix_sort(values, base=10)` (LSD, any base), `radix_sort_pow2(values, base=256)` (bit shifts and masks, base must be a power of 2) |
| `merge_sort.py` | `merge_sort` (top-down, returns a new list) |
| `quick_sort.py` | `quick_sort` (random pivot, three-way partition, not in place) |
| `heap_sort.py` | `heap_sort` (in-place sift-down on a copy) |
| `harness.py` | Benchmark harness: input generators, correctness check, timing (median of several trials) |
| `bogosort/` | Bogosort variants, see below |

Every sort takes any iterable of ints and returns a new sorted list; the input is not modified.

## Usage

```python
from radix_sort import radix_sort, radix_sort_pow2

radix_sort([170, 45, 75, 90, 802, 24, 2, 66])           # base 10
radix_sort([170, 45, 75, 90, 802, 24, 2, 66], base=16)  # any base >= 2
radix_sort_pow2([170, 45, 75, 90, 802, 24, 2, 66])      # base 256
```

### Benchmark harness

```python
from harness import verify_all, run_benchmarks

verify_all()                  # every algorithm vs. sorted() on a few thousand numbers
rows = run_benchmarks()       # [name, input kind, size, max value, seconds] per run
```

`run_benchmarks` sweeps sizes 10^3 to 10^6 and maximum values 10^2, 10^5 and 10^9, on random and already-sorted input. Trial counts shrink as sizes grow (15 at 10^3, 5 at 10^6) and the reported time is the median. The default sweep up to 10^6 elements takes a while in pure Python; pass smaller `sizes` / `max_vals` for a quick run (sizes must be keys of `TRIALS` in `harness.py`: 10^3, 10^4, 10^5 or 10^6).

## Findings

Setup: random integers in [0, 10^9], fixed seed, CPython 3.14 on a Ryzen 5 5600H pinned to one
core. Extra runs under PyPy 3.11 and on an i3-7020U. Each result is the median of 15 to 301
trials on fresh copies, and every output was checked against `sorted()`. The raw data, charts
and runner scripts are not in this repo. Absolute times at n = 10^6 varied by 33-54% between
runs, ratios much less, so compare ratios.

Median time:

| n | radix (b = 256) | radix (b = 10) | quick | merge | heap | `sorted()` (C) |
| --- | --- | --- | --- | --- | --- | --- |
| 10^3 | **0.41 ms** | 0.71 ms | 1.07 ms | 1.61 ms | 1.68 ms | 0.04 ms |
| 10^6 | **1.00 s** | 2.13 s | 2.50 s | 3.63 s | 5.72 s | 0.28 s |

- Radix (b = 256) is the fastest hand-written sort at n = 10^3 and 10^6, 2.5x ahead of quick at
  10^6. The ranking is the same on sorted input, on the second machine and under PyPy.
- Per element at 10^6, radix does 4 digit extractions (one per pass). Merge does 18.7
  comparisons, heap 36.8, quick 37-40.
- b = 256 beats b = 10 only because it needs 4 passes instead of 10. `//` and `%` run as fast as
  `>>` and `&` at the same b. The best b grows with n: about 64 at 10^3, 4,096 at 10^5,
  1,024-32,768 at 10^6. 256 is close to best everywhere.
- Radix loses below about 30-100 elements (n = 10: 74 us against 6 us for quick), because every
  pass allocates b buckets.
- The pass count grows with the maximum value, and comparison sorts are unaffected. At n = 10^6
  radix falls behind quick at about 10^30, merge at 10^40 and heap at 10^60. Under PyPy it falls
  behind at 10^24 for every base tested, just past 64 bits.
- Radix time is the same on random, sorted, reversed and nearly sorted input (40-44 ms at
  n = 10^5) and with 10 to 100,000 distinct values. Quick sort is about 10x faster with 10
  distinct values.
- A quick sort with a last-element pivot and a two-way partition is O(n^2) on sorted input:
  1,070 ms at n = 5,000, against 5.8 ms for this version and 2.7 ms for radix.
- Radix, merge and this quick sort kept tied elements in order. Heap sort broke 59% of ties.
  Quick sort's stability is accidental. Radix is only correct if each pass is stable.
- Extra bytes per element at n = 10^6: heap 8, radix 25, merge 32, quick 82 (67-100).
- PyPy is 5-18x faster than CPython at n = 10^6. Heap sort gained most, from slowest comparison
  sort to fastest. Radix against `sorted()` under PyPy: 147 ms vs. 164 ms at 10^6 and 1.6 s vs.
  1.9 s at 10^7. The 11% margin at 10^6 is within run-to-run variation (about 15%), so read it
  as level. Under CPython `sorted()` is 3.6x faster.
- Radix costs about 370 ns per element at 3,000-10,000 elements and about 1,000 ns at 10^6, with
  the same pass count. It is not the garbage collector (no change with it off) and not page
  faults (constant). Reading ints in shuffled memory order costs 71 ns at 10^6 against 17-19 ns
  in allocation order, and the rise starts at n = 100,000 on the i3 (3 MB L3) and 300,000 on the
  Ryzen (16 MB L3). Probably cache misses, not confirmed.

## Bogosort variants

An exercise in making the worst sorting algorithm slightly less bad. Each file in `bogosort/` defines `bogo_sort`:

| File | Idea |
| --- | --- |
| `bogo_sort_v0.py` | Classic: check if sorted, otherwise shuffle everything |
| `bogo_sort_v1_1.py` | Scan left to right; on the first out-of-order pair, shuffle the tail and step back one position |
| `bogo_sort_v1_2.py` | Same code as v1_1 with a TODO for a "wait instead of unwinding immediately" variant |
| `bogo_sort_v2.py` | Selection-sort-like: only advance when the element before `i` is no larger than everything after it |
| `bogo_sort_v3.py` | **Unfinished** sketch of a merge-sort-like version; it does not terminate or return a result |
| `bogo_sort_v4_1.py` | Lock every element that is already in its final position; shuffle all unlocked elements together |
| `bogo_sort_v4_2.py` | Same locking, but shuffle each segment between locked elements separately |

```python
from bogosort.bogo_sort_v4_2 import bogo_sort

bogo_sort([5, 2, 9, 1, 7, 3])
```

Keep inputs small. v0 is factorial in the list length, and the others only help up to a point.

## Known drawbacks

- Radix sort only handles non-negative integers. Negative values are not supported and are not rejected: they produce an incorrectly ordered result without raising an error.
