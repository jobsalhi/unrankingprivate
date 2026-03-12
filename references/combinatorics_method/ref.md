# Combinatorics method — REF (your universal pattern)

## 60s explanation
For counting/unranking combinatorial objects, first identify the object precisely:
- distinct vs identical elements
- distinct vs identical boxes
- order matters inside? order matters between boxes?
- empty allowed?

Then:
1) choose a canonical representation (to avoid duplicates when boxes identical)
2) count by “last element n” split into cases (like Stirling/Lah)
3) for unranking: walk block-by-block using “block size” comparisons

## Two master moves
1) Last element decomposition:
- Case A: n is special (alone / new block)
- Case B: n joins existing structure (count choices: block choices or insertion positions)

2) Block-size unranking:
- compute how many objects start with a prefix
- if rank is outside that block, subtract and skip prefix
