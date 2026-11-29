---
type: technique
---

# TECH: internal direct-sum decomposition

* To decompose $V$ as an **internal direct sum** $V=U_1\oplus\cdots\oplus U_m$, choose subspaces of $V$ and show that every $v\in V$ has a unique expression $v=u_1+\cdots+u_m$ with $u_i\in U_i$.
  Equivalently, the subspaces span $V$ together and are **linearly independent as a family**.
  * EXPANSION: a unique expression
    * For existence, show that the [[construct-sum_of_subspaces|sum of the subspaces]] is $V$.
    * For uniqueness, check independence of the whole family: whenever $u_i\in U_i$ and $\sum_i u_i=0$, every $u_i$ must be zero. Equivalently, $U_i\cap\sum_{j\ne i}U_j=\{0\}$ for each $i$: any relation expresses $u_i$ as $-\sum_{j\ne i}u_j$.
      * EXPANSION: For uniqueness
        * Given two expressions $\sum_i u_i=\sum_i u_i'$, their differences $u_i-u_i'\in U_i$ sum to zero. Family independence gives $u_i=u_i'$ for every $i$.
        * Conversely, if expressions are unique, comparing any expression for zero with $0+\cdots+0$ gives the family independence condition.
  * INTERPRETATION:
    * Combining a [[construct-vector_space_basis_and_dimension|basis]] from each $U_i$ gives a basis of $V$. The combined collection spans by existence. To check [[construct-linear_independence|linear independence]], group a relation by subspace. The zero-sum test makes every group sum zero. Independence within each basis then makes every coefficient zero.
