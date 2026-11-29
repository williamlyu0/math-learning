---
type: construct
---

# sum of subspaces

* Given [[construct-subspace|subspaces]] $U_1,\ldots,U_m$ of the same vector space $V$, their **sum** is $U_1+\cdots+U_m=\{u_1+\cdots+u_m : u_i\in U_i\}$. It is the smallest subspace of $V$ containing all the $U_i$.
  * EXPANSION: the smallest subspace
    * The sum contains zero. Addition and scalar multiplication can be performed contribution by contribution, since each $U_i$ is a subspace.
    * The sum contains every $U_i$: choose a vector from $U_i$ and take zero from each other subspace. Conversely, any subspace containing all the $U_i$ contains every sum of their vectors.
  * INTERPRETATION:
    * This is the span of the union. In a [[construct-linear_combination|linear combination]] of vectors from the union, assign each term to one subspace containing it, then collect the terms assigned to each subspace.
    * A vector can have several decompositions. If $0\ne w\in U_1\cap U_2$, both $w+0$ and $0+w$ express $w$ in $U_1+U_2$.
