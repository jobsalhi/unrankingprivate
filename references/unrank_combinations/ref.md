# Unranking k-combinations — REF

## 60s explanation
Unranking a k-combination means: given (n, k, rank r) in a fixed canonical order (often lex),
reconstruct the unique k-subset of {1..n} at position r.

At each step, test whether we include the current candidate element.
The number of combinations that include it is C(n-1, k-1) (“include-block size”).

- If r < C(n-1,k-1): include it, go to (n-1, k-1, r)
- Else: skip it, set r := r - C(n-1,k-1), go to (n-1, k, r)
Stop when k=0.

## Key correction
In combinations: order does NOT matter.
We only impose a canonical order to rank/unrank.

## Tiny concrete example
All 2-subsets of {1,2,3,4} in lex ranks:
0 [1,2]
1 [1,3]
2 [1,4]
3 [2,3]
4 [2,4]
5 [3,4]
Unrank r=4 → [2,4]
