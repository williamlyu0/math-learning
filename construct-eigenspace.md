---
type: construct
---

# eigenspace

* Fix an [[construct-eigenvector_and_eigenvalue|eigenvalue]] $k$ of a linear map $T:V\to V$. Its **eigenspace** is $E_k=\{w\in V:T(w)=kw\}$.
  * EXPANSION: eigenspace
    * $E_k$ contains zero since $T(0)=0$. Its nonzero members are exactly the eigenvectors with eigenvalue $k$.
    * Fixing $k$ makes $E_k$ a [[construct-subspace|subspace]]: for $u,v\in E_k$ and scalars $a,b$, linearity gives $T(au+bv)=ak u+bk v=k(au+bv)$.
