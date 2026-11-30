---
type: interpretation
---

# INTERP: decomposing a linear map by its preserved directions

* For a [[construct-linear_map|linear map]] $T:V\to V$ on a finite-dimensional space, which directions does $T$ preserve? A nonzero input $v$ gives a preserved direction when $T(v)=kv$ for some scalar $k$, including $k=0$ when the line collapses to zero.

* The nonzero inputs whose directions are preserved split into groups according to their scale factor. Each belongs to exactly one group, since $v\ne0$ determines $k$ uniquely in $T(v)=kv$. Adjoining zero to the group for each eigenvalue $k$ gives its [[construct-eigenspace|eigenspace]] $E_k$. On the whole of $E_k$, $T$ acts by the same scaling.
  * INTERPRETATION: according to their scale factor
    * The coordinate swap $S(x,y)=(y,x)$ on $\mathbb R^2$ fixes $u=(1,1)$ and reverses $v=(-1,1)$. Both lines are preserved. Yet $u+v=(0,2)$ is sent to $(2,0)$. Within a single group, linearity carries the same scale factor through every linear combination.

* The eigenspaces for distinct eigenvalues are linearly independent as a family. Their [[construct-sum_of_subspaces|sum]] is therefore direct and equals the span of all the preserved directions. Every vector in this span decomposes uniquely into contributions $u_k\in E_k$, and $T$ acts on it as $T(\sum_k u_k)=\sum_k k u_k$.
  * EXPANSION: linearly independent as a family
    * Take a relation $u_1+\cdots+u_m=0$ with $u_i\in E_{k_i}$ and distinct $k_i$. For one summand the claim is immediate. Assume the claim for $m-1$ summands. Apply $T$ to the relation and subtract $k_m$ times the original relation. This gives $\sum_{i=1}^{m-1}(k_i-k_m)u_i=0$. Each term still belongs to its original eigenspace. The induction hypothesis forces each term to vanish, and $k_i\ne k_m$ gives $u_i=0$ for $i<m$. The original relation now gives $u_m=0$.

* Combining bases of the eigenspaces gives a basis of their span by the [[tech-internal_direct_sum_decomposition|internal direct-sum decomposition]] argument. Exactly when that span is all of $V$, every vector can be expressed in a basis of eigenvectors and $T$ is **diagonalizable**.
  * INTERPRETATION: that span is all of $V$
    * For the swap, $u$ and $v$ form a basis of the plane. Every input splits into a part that stays fixed and a part that reverses: $S(au+bv)=au-bv$.
    * For the shear $H(x,y)=(x+y,y)$ on $\mathbb R^2$, a vector with $y\ne0$ keeps its height, so any scaling of that vector with the same height must have factor $1$. But its first coordinate changes. The horizontal line is the only eigenspace, and its span is only that line.
