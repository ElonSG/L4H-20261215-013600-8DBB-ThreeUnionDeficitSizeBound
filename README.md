# A size bound when every triple leaves three points uncovered

## Original statement

Let $r\ge 3$ and let $n\ge 1$ be the size of the ground set. Suppose the family is covering, is $r$-wise union, and the union of any three members omits at least three ground points. Then its size is at most $7\cdot 2^n/64$.

## Source or original work

Peter Frankl supplied the cited multiply intersecting family result.

## Definitions and assumptions

Covering means every ground point occurs in some member. The union condition at arity $r$ says every choice of $r$ members omits a ground point. Both the arity-$r$ and the three-member choices allow repetitions.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

The Minimum Degree of Four-wise Union Families

https://arxiv.org/pdf/2612.09658v1

File SHA-256: 8ea0b08f718add929d01346db26b05f2f97e18e9dbec32cada4c351dac46649c

Section 1, Theorem 1.3 part (ii), page 2

(ii) If $|F_{1}\cup F_{2}\cup F_{3}|\leq n-3$ for all $F_{1},F_{2},F_{3}\in\mathcal{F}$ , then $|\mathcal{F}|\leq 7\cdot 2^{n-6}=\tfrac{7}{8}\,2^{n-3}.$
