# Lah — RECALL

## 60s recall prompt
Explain what L(n,k) counts + derive the formula using “permutation + cuts + divide by k!”.

## Invariants / rules
- n distinct, k identical boxes, non-empty
- order matters inside (lists)
- closed form: C(n-1,k-1)*n!/k!
- recurrence: L(n,k)=L(n-1,k-1)+(n+k-1)L(n-1,k)

## Steps (very brief)
- formula: permutation → cuts → divide by k!
- recurrence: element n either alone or inserted (n+k-1 positions)

## Mini-example prompt
Compute L(3,2) using the recurrence only (show the two terms).

## Common pitfalls
- forgetting /k!
- using k instead of n+k-1
- sorting inside blocks
