# Two Sum — Project 0

[![CI](https://github.com/Lelevinson/11402_CS351_Project0/actions/workflows/ci.yml/badge.svg)](https://github.com/Lelevinson/11402_CS351_Project0/actions/workflows/ci.yml)

A small but complete C++20 take on the classic Two Sum problem: two algorithms, a 48-test unit
suite, and a GitHub Actions pipeline that has to pass before anything merges. Built for CS351,
AI-Assisted Software Development.

Part of my CS351 coursework. See the [course front page](https://github.com/Lelevinson/11402_CS351).

## The problem

Given an array of integers and a target, return the indices of the two numbers that add up to the
target.

## Two implementations

Both live in [`src/twosum.cpp`](src/twosum.cpp), so the time/space trade-off is explicit in the code:

| Function | Approach | Time | Space | Good for |
| --- | --- | --- | --- | --- |
| `twoSumArray` | check every pair (brute force) | O(n²) | O(1) | small inputs |
| `twoSumHashTable` | one pass with a hash map of value to index | O(n) | O(n) | large inputs |

`twoSumHashTable` checks each element's complement (`target - nums[i]`) against the map and keeps the
first-seen index, so the result is deterministic.

## Build and run

Requires a C++20 compiler (g++ or clang).

```bash
g++ -std=c++20 -Wall -Wextra -o two_sum_program src/main.cpp src/twosum.cpp
./two_sum_program
```

Expected output:

```
Input: [2, 7, 11, 15], target = 9
TwoSumArray (brute force): [0, 1]
TwoSumHashTable (optimized): [0, 1]
```

The demo uses a fixed example in [`src/main.cpp`](src/main.cpp); edit it there to try other inputs.

## Tests

48 unit tests, 24 per algorithm, covering positive and negative pairs, empty and single-element
arrays, duplicates, target = 0, multiple solutions, no solution, and integer boundaries.

```bash
g++ -std=c++20 -Wall -Wextra -o test_program \
  tests/test_common.cpp tests/test_array.cpp tests/test_hashtable.cpp tests/main.cpp \
  src/twosum.cpp
./test_program
```

Full breakdown in [`tests/README.md`](tests/README.md).

## Build with CMake (optional)

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

A `Dockerfile` is also included for a reproducible containerised build.

## Continuous integration

Every push and pull request runs three jobs ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)):

1. **Build and test** — compile with g++, run the demo, run all 48 tests, plus a valgrind leak check.
2. **CMake build and test** — a second cross-platform build and a `ctest` run.
3. **Code quality** — a `-Wall -Wextra -Wpedantic` warning check, `cppcheck` static analysis, and
   guards that confirm both algorithms exist and that test coverage stays above 40 assertions.

A red check blocks the merge.

## Project structure

```
11402_CS351_Project0/
├── src/        # twosum.cpp (the two algorithms) + main.cpp (demo)
├── tests/      # 48-test unit suite + a small test harness
├── docs/       # plan, SRS, SDS, test plan, acceptance tests, traceability, deploy, known issues
├── .github/    # GitHub Actions CI
├── CMakeLists.txt
└── Dockerfile
```

## Tech

Modern C++20 with the STL (`vector`, `unordered_map`), compiled under `-Wall -Wextra -Wpedantic`,
with RAII and const-correctness throughout.

---

Levinson · ID 1123542 · CS351, Yuan Ze University
