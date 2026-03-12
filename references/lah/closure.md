# Lah — CLOSURE

Use this page to “close” Lah: what must be decided once, what to test, and what to avoid.

## One-time decisions (must match code + tests)
- Representation: a Lah object is a set of k ordered lists (blocks are unlabeled)
- Canonicalization rule (writing only): sort blocks by their minimum element
- Ordering for ranking/unranking: explicitly define a total order compatible with the recurrence

## Pitfalls (common sources of bugs)
- Mixing up *unlabeled blocks* with *left-to-right blocks* from the “cuts in a permutation” proof
	- the proof introduces an order; the combinatorial object does not have one
	- if your algorithm uses a left-to-right order, you must quotient/canonicalize consistently
- Forgetting the `/ k!` factor in the closed form
- Using `k` instead of `n+k-1` insertion positions in the recurrence case 2
- Comparing outputs without canonicalization (you’ll think you have duplicates/gaps)

## Sanity checks to run (small n)
- Base cases: L(n, n) = 1 and L(n, 1) = n!
- Recurrence check for n ≤ 6 across all k
- Enumeration check:
	- unrank all `r in range(L(n,k))`
	- canonicalize
	- assert number of unique objects equals L(n,k)

## If unranking is failing
- First confirm the exact ordering you’re unranking into
- Then add 1–2 fully worked examples (n=3..4) including rank intervals per case
