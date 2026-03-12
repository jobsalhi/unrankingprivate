# Stirling numbers of the 2nd kind — REF

## 60s explanation
S(n,k) counts the number of ways to partition n **distinct** elements into k **non-empty** **unlabeled** groups (sets).
It is NOT “choose k from n”. It is “cluster all n items into k groups”.

## What it counts (object)
- Use **all** n elements
- Split into k blocks
- Blocks are **identical** (unlabeled)
- Order inside blocks does NOT matter (sets)
- No empty block

## Canonical representation (for writing)
- Sort elements inside each block
- Sort blocks by their minimum element

## Recurrence (core identity)
S(n,k) = S(n-1,k-1) + k * S(n-1,k)

Reason:
Take element n.
1) n alone in a new block → S(n-1,k-1)
2) n joins one of existing k blocks → k * S(n-1,k)

## Mini sanity check
S(3,2)=3 because {1,2,3} into 2 blocks gives:
{1}|{2,3}, {2}|{1,3}, {3}|{1,2}
