# Unranking combinations — RECALL

## 60s recall prompt
Explain unranking in lex order using the “include-block size = C(n-1,k-1)” rule.

## Invariants / rules
- combinations = unordered subsets
- canonical order exists only to define rank
- include-block size = C(n-1,k-1)
- subtract r only when skipping the include-block

## Steps (very brief)
while k>0:
- t = C(n-1,k-1)
- if r < t: take element; k--; n--
- else: r -= t; n--

## Mini-example prompt
Unrank k=2 from n=5 with r=6 in lex order. Show only the include/skip decisions (no full listing).

## Common pitfalls
- thinking combinations “order matters”
- subtracting r in the include case
- using this for multisets without adjusting the model
