---
type: technique
---

# TECH: regrouping a direct sum

* Given an [[tech-internal_direct_sum_decomposition|internal direct-sum decomposition]] $V=U_1\oplus\cdots\oplus U_m$, partition the indices into groups. Replace the subspaces in each group by their [[construct-sum_of_subspaces|sum]]. These group sums again form an internal direct-sum decomposition of $V$.
  * EXPANSION:
    * Write $v=u_1+\cdots+u_m$ and add the contributions within each group. This gives an expression for $v$ in the group sums.
    * To see why the grouped expression is unique, expand each proposed group contribution into its original subspaces. Any two grouped expressions now give decompositions of $v$ in the original direct sum. Their individual $u_i$ agree by uniqueness, so their group sums agree as well.
  * INTERPRETATION:
    * If $V=U\oplus W\oplus Z$, set $P=U\oplus W$. In $V=P\oplus Z$, the $P$ contribution is exactly the sum of the original $U$ and $W$ contributions.
