# Monotonic

[![License](https://img.shields.io/github/license/cschladetsch/CppMonotonic.svg?label=License&maxAge=86400)](./LICENSE)

A region-based monotonic allocator for C++, originally proposed for Boost. See the original [Boost documentation](https://htmlpreview.github.io/?https://github.com/cschladetsch/CppMonotonic/blob/develop/libs/monotonic/doc/html/index.html) and the [Boost sandbox code](https://svn.boost.org/svn/boost/sandbox/monotonic/libs/monotonic/doc/html/index.html).

Allocation bumps a pointer within a region; individual deallocation is a no-op, and the whole region is released at once in O(1). For workloads that build many short-lived objects together and drop them together, this beats general-purpose allocators by a wide margin. The [results](libs/monotonic/test/results/) going back to 2009 show by how much.

The library is header-only: add the repository root to your include path.

## Building

### Boost dependencies

Build only the Boost libraries the tests need.

##### Windows
```
b2 address-model=64 link=static threading=multi runtime-link=shared build-dir=build\x86 install --prefix="c:\lib\boost\" filesystem chrono regex threading
```

##### Ubuntu
```
sudo apt-get install libboost-filesystem-dev libboost-chrono-dev libboost-regex-dev
```

Then build the test and performance harnesses:
```bash
mkdir -p build && cd build && cmake .. && make
```

## Platforms

Tested on Windows 7, 8 and 10, Ubuntu and macOS.

## Results

Results from August 2021 (MSVC), from [compare_memory_pool.cpp](libs/monotonic/test/compare_memory_pool.cpp). Each figure is `std::allocator`'s elapsed time divided by Monotonic's (stack-local region) on the same test, so a figure of 3.6 means `std::allocator` was 3.6 times slower.

```
    scheme      mean   std-dev       min       max
       std       3.6      3.04       0.5        11
```

The Boost pool allocators are disabled in that build (see [AllocatorTypes.h](libs/monotonic/test/AllocatorTypes.h)), so the `fast` and `pool` rows in the 2021 log are not meaningful. Earlier runs that include them are in [results](libs/monotonic/test/results).

The full 2021 run is in [results/2021](libs/monotonic/test/results/2021).
