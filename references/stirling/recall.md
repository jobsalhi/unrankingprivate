# Stirling — RECALL

## 60s recall prompt
Explain what S(n,k) counts and why it’s not C(n,k). Give a 3-element example.

## Invariants / rules (say them out loud)
- n distinct elements, k non-empty unlabeled groups
- use all elements
- recurrence: S(n,k)=S(n-1,k-1)+kS(n-1,k)

## Steps (very brief)
Take element n:
- new block → S(n-1,k-1)
- join existing block (k choices) → kS(n-1,k)

## Mini-example prompt (no full solution)
List all partitions of {1,2,3,4} into 2 blocks in canonical form.

## Common pitfalls
- mixing with combinations
- accidentally labeling boxes
- allowing empty blocks
