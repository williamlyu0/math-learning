---
type: construct
---

# eigenvector, eigenvalue, and eigenspace

* Let $T:V\to V$ be a [[construct-linear_map|linear map]] over a field $\mathbb F$. A nonzero vector $v$ is an **eigenvector** of $T$ if $T(v)=kv$ for some $k\in\mathbb F$. The scalar $k$ is the corresponding **eigenvalue**. For each eigenvalue $k$, its **eigenspace** is $E_k=\{w\in V:T(w)=kw\}$.
  * EXPANSION: the corresponding eigenvalue
    * The scale factor is unique for each eigenvector: if $kv=\ell v$, then $(k-\ell)v=0$, and $v\ne0$ gives $k=\ell$. The value $k=0$ is allowed.
  * EXPANSION: eigenspace
    * $E_k$ contains zero since $T(0)=0$. Its nonzero members are exactly the eigenvectors with eigenvalue $k$.
    * Fixing $k$ makes $E_k$ a [[construct-subspace|subspace]]: for $u,v\in E_k$ and scalars $a,b$, linearity gives $T(au+bv)=ak u+bk v=k(au+bv)$.
