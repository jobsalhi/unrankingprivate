# Unranking combinations — CLOSURE

## Your confusion: “when r < C(n-1,k-1) shouldn’t we decrease r?”
No. If r is inside the include-block, we KEEP r unchanged because we stay inside that block.
We only subtract when we SKIP the block (r is beyond it).

Mental picture:
- The list is made of blocks.
- First block = all combos that start with the candidate element.
- If you jump over a whole block, subtract its size.

## Duplicate elements question (like 1,1,2,3)
Classic unranking combinations assumes distinct set {1..n}.
If you have multiset (repeated elements), that’s a different object (multiset combinations) and needs a different counting/unranking.
So your “keep rank as is?” depends on the model — but standard algo is for distinct elements only.
