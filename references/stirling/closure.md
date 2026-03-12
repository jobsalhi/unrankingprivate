# Stirling — CLOSURE (pitfalls you had)

## Pitfall 1: confusing Stirling with combinations
- C(n,k): choose k elements and ignore the rest.
- S(n,k): use all n elements, and partition into k groups.

Kill test:
If the problem says “split / partition / divide into groups” → Stirling.
If it says “choose/select k elements” → binomial.

## Pitfall 2: forgetting “unlabeled boxes”
Blocks have no names, so {A}|{B} == {B}|{A}.
If boxes are labeled → multiply by k! (surjections count).

## Pitfall 3: forgetting “non-empty”
Stirling requires k non-empty blocks.
