# Rust notes

## Output formatting

Printing floating point numbers with fixed precision:
```rust
println!("{:.4}", 0.01); // "0.0100"

```

Printing numbers with leading zeroes:
```rust
println!("{:0>4}", 19); // "0019"
```

More information on formatting is in [the `std::fmt` docs](https://doc.rust-lang.org/std/fmt/).

## Taking first/last (which are also min/max) element in BTreeMap/BTreeSet in O(1) amortized

Unless [`map_first_last`](https://github.com/rust-lang/rust/issues/62924) feature is stabilised use double-ended iterator:
```rust
let s: BTreeSet<E> = BTreeSet::new();
let first: Option<&E> = s.iter().next();
let last: Option<&E> = s.iter().next_back();
```

# C++ notes

## Output formatting

Setting fixed precision for floating point numbers on `cout`:
```c++
#include <iostream>
#include <iomanip>
cout.setf(ios::fixed);
cout.precision(10);
cout << number;
// or
cout << fixed << setprecision(4);
cout << number;
```

Setting fixed width buffer with filling on `cout`:
```c++
#include <iostream>
#include <iomanip>
cout.width(5);
cout.fill('x');
cout << something;
// or
cout << setw(2) << setfill('0') << something;
```
_Note: The buffer width will be reset to 0 after each output!_

# Algorithms notes

## Arrays

* Majority element can be found in _O(n)_ using [Boyer-Moore algo](https://www.cs.ou.edu/~rlpage/dmtools/mjrty.pdf) (called MJRTY). See Timus [1510](https://acm.timus.ru/problem.aspx?space=1&num=1510) and its [solution](https://github.com/907th/code-challenges/blob/master/Timus/1510/solution.cpp).

## Graphs

* Shortest cycle can be found in _O(n^3)_ using modification of Floyd-Warshall algo to find all cycles of form _... -> a -> k -> b -> ..._ where path from _a_ to _b_ is the shortest one consisting of vertices _1 .. k - 1_ only. The idea was found in [this Quora answer](https://www.quora.com/Can-Floyd-Warshall-algorithm-be-used-to-find-shortest-cycle-in-an-undirected-graph/answer/Jay-Chu-28). See my Timus [1004](https://acm.timus.ru/problem.aspx?space=1&num=1004) problem [solution](https://github.com/907th/code-challenges/blob/master/Timus/1004/solution.cpp) for the implementation.
