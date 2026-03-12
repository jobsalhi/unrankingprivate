# Project: Unranking partitions (Twentyfold Way)

## Start here (5 minutes)
1) Read current state: see `session_closure.md`
2) Pick one next task: see `todo.md`
3) Work only from the canonical notebook: `notebooks/Unranking-Algos/init.ipynb`
4) When in doubt about definitions/order: see `references/index.md`

## Goal (current)
Build a small web demo (React) for:
- counting combinatorial objects
- unranking (given n,k,r → structure)

## Canonical locations (single source of truth)
- Progress snapshot + risks: `session_closure.md`
- Next tasks (short list only): `todo.md`
- Canonical code (counts + unranking): `notebooks/Unranking-Algos/init.ipynb`
- Archived scratchpad (do not edit): `notebooks/init_legacy.ipynb`
- Definitions / ordering / recall cards: `references/index.md`

## What exists (today)
- Counting implemented (DP + memo): Stirling + Lah (at least)
- Unranking implemented: Stirling (needs correctness lock via small-n tests)

## Model (one-screen summary)
- Representation: canonical form + a fixed total order on structures
- Unranking pattern: recurrence splits into disjoint cases
	- compute case sizes
	- choose branch by rank interval
	- decode local choice with `divmod`

## Current “definition debt” (must decide once)
- Canonicalization rule for partitions (Stirling) and Lah structures
- Ordering used by the paper vs ordering used by the implementation

## Next tasks (pick one)
### A) Correctness lock (recommended)
- Implement `is_valid_partition(part, n, k)`
- For all small n ≤ 6 and each k:
	- generate `{canonical(unranking(n,k,r)) for r in range(count(n,k))}`
	- assert size == count(n,k)

### B) Lah unranking
- Decide representation + canonical order first
- Then mirror the same case-split + `divmod` style as Stirling

## Open risks / questions (short)
- Ordering / canonicalization mismatch may create duplicates or gaps
- Need tests before expanding to more families