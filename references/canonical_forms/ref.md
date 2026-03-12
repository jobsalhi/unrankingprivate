# Canonical representations — REF

Goal: remove duplicates caused by “identical boxes” or “order inside doesn’t matter”.

## Core rule
Your object is defined by:
1) Are elements distinct or identical?
2) Are boxes distinct (labeled) or identical?
3) Does order matter inside each box?

Then canonicalize accordingly.

## Key cases
1) Distinct elements, identical boxes, order inside NO (Stirling/partitions):
- sort inside each block
- sort blocks by minimum element

2) Distinct elements, identical boxes, order inside YES (Lah):
- keep internal order
- sort blocks by minimum element

3) Distinct boxes (labeled):
- boxes already ordered by label → no block sorting needed
- inside sorting depends on “set vs list”

4) Identical elements, distinct boxes (stars and bars):
- canonical = k-tuple (x1,...,xk)

5) Identical elements, identical boxes (integer partitions):
- canonical = parts sorted (usually descending)
