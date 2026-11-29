---
type: interpretation
---

# INTERP: decomposing a linear map by its preserved directions

* For a [[construct-linear_map|linear map]] $T:V\to V$, which directions does it preserve, and how much of $V$ can we describe using them? Here $V$ is finite-dimensional. A nonzero vector gives a preserved direction when $T$ sends it into its own line, including the case where its image is zero.
  * EXPANSION: which directions does it preserve
    * The coordinate swap $S(x,y)=(y,x)$ on $\mathbb R^2$ fixes $u=(1,1)$ and reverses $v=(-1,1)$. Both lines are preserved. Yet $u+v=(0,2)$ is sent to $(2,0)$, so collecting all preserved directions together need not give a subspace.
    * Group the vectors by their scale factor. Within a group, linearity carries the same factor through every linear combination. Including zero gives the [[construct-eigenvector_eigenvalue_and_eigenspace|eigenspace]] for that factor.
  * EXPANSION: how much of $V$ can we describe using them
    * Distinct eigenspaces are linearly independent as a family. To see why, take a relation $u_1+\cdots+u_m=0$ with $u_i\in E_{k_i}$ and distinct $k_i$. For one summand the claim is immediate. Assume the claim for $m-1$ summands. Apply $T$ to the relation and subtract $k_m$ times the original relation. This gives $\sum_{i=1}^{m-1}(k_i-k_m)u_i=0$. Each term still belongs to its original eigenspace. The induction hypothesis forces each term to vanish, and $k_i\ne k_m$ gives $u_i=0$ for $i<m$. The original relation now gives $u_m=0$.
    * Consequently the [[construct-sum_of_subspaces|sum of the eigenspaces]] is direct. By the combined-basis argument for an [[tech-internal_direct_sum_decomposition|internal direct-sum decomposition]], choosing a basis in each eigenspace gives a basis of their sum. Does that sum fill $V$? Exactly when it does, $V$ has a basis of eigenvectors and $T$ is called **diagonalizable**.
      * INTERPRETATION: Does that sum fill $V$?
        * For the swap, $u$ and $v$ form a basis. Every input splits into a part that stays fixed and a part that reverses: $S(au+bv)=au-bv$.
        * For the shear $H(x,y)=(x+y,y)$ on $\mathbb R^2$, a vector with $y\ne0$ keeps its height, so any scaling of that vector with the same height must have factor $1$. But its first coordinate changes. Only the horizontal line contributes eigenvectors, and it leaves the plane unspanned.
