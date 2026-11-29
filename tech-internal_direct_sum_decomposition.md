---
type: technique
---

# TECH: internal direct-sum decomposition

* To decompose $V$ as an **internal direct sum** $V=U_1\oplus\cdots\oplus U_m$, choose subspaces of $V$ and show that every $v\in V$ has a unique expression $v=u_1+\cdots+u_m$ with $u_i\in U_i$.
  * EXPANSION: a unique expression
    * For existence, show that the [[construct-sum_of_subspaces|sum of the subspaces]] is $V$.
    * For uniqueness, show that $u_1+\cdots+u_m=0$ forces every $u_i=0$. Subtracting two decompositions reduces uniqueness to this test. Conversely, uniqueness applied to the zero vector gives the test.
  * INTERPRETATION:
    * Combining a [[construct-vector_space_basis_and_dimension|basis]] from each $U_i$ gives a basis of $V$. The combined collection spans by existence. To check [[construct-linear_independence|linear independence]], group a relation by subspace. The zero-sum test makes every group sum zero. Independence within each basis then makes every coefficient zero.
