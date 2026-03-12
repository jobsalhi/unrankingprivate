# Lah numbers L(n,k) — REF

## 60s explanation
L(n,k) counts the ways to split n distinct elements into k non-empty identical boxes,
where each box is an ordered list (order matters inside), and boxes are unlabeled.

## Closed formula (permutation + cuts idea)
L(n,k) = C(n-1, k-1) * n! / k!

Reason:
- write all n elements in a line: n!
- choose k-1 cut positions among n-1 gaps: C(n-1,k-1)
- blocks are identical, but cuts give ordered blocks left-to-right ⇒ divide by k!

## Recurrence (focus on element n)
L(n,k) = L(n-1,k-1) + (n+k-1)*L(n-1,k)

Case 1: n alone in a new block ⇒ L(n-1,k-1)
Case 2: insert n into an existing structure of (n-1 into k blocks)
Insertion positions = (n-1) + k = n+k-1 ⇒ (n+k-1)*L(n-1,k)

## Canonical representation (writing)
- keep order inside each block
- sort blocks by their minimum element
