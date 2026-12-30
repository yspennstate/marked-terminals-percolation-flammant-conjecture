# Marked terminals in percolation and a conjecture of Flammant

Paper: [main.pdf](main.pdf)

Yitzchak Shmalo

Run Bernoulli percolation on a finite graph with a root o and a set B of terminals. Each terminal carries a mark, an event that fails with probability at most ε. Flammant conjectured that, given that o is connected to some terminal, the probability that every terminal reached from o has a failed mark is at most Cε for a universal constant C. The conjecture is open. This paper proves bounds for several classes of marks; edge probabilities may differ from edge to edge.

- Marks of the form "some edge of a given set is open": the bound √ε, and trees on which no bound Cε^a with a > 1 − 1/e holds.
- Marks of the form "all edges of a given set are open": the bound 2ε − ε², where the coefficient 2 cannot be lowered.
- Marks with certificates of at most m edges: a bound that tends to 0 with ε at a rate depending on m.
- Marks that depend on at most m edges: the bound (m+1)(2+√3)^m ε, the exact value 2ε/(1+ε) for m = 1, and no constant below 2^m.
- Any increasing marks when the cluster of o has cycle rank r: a bound of order r√ε, from Flammant's theorem for planar graphs.

The main tool is an inequality for edge deletions that separate terminals from each other.

The last section of the paper lists open questions.

The proofs were found by AI agents and read by another AI agent. No mathematician has checked them yet.

The paper is `main.pdf`, with source `main.tex`.
