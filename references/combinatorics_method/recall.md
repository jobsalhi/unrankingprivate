# Method — RECALL

## 60s recall prompt
Given a counting problem, identify the object (distinct/identical, order, empty) and propose:
(1) canonical representation
(2) a recurrence using last element n

## Checklist
- elements distinct?
- boxes labeled?
- order inside matters?
- empty allowed?
- what are the two cases for element n?
- if n joins: how many choices (k blocks? or n+k-1 insertion positions?)

## Mini prompt
Explain the difference between:
- Stirling recurrence “k choices”
- Lah recurrence “n+k-1 choices”
