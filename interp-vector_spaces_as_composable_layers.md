---
type: interpretation
---

# INTERP: vector spaces as composable layers

* A vector space can be viewed as decomposable into composable “layers.” Choosing a [[construct-vector_space_basis_and_dimension|basis]] is one way to specify the layers. We can combine some of them and treat their sum as one layer in turn.
  * EXPANSION: specify the layers
    * For a basis $(u,v,w)$, take the lines spanned by $u$, $v$, and $w$. Each is a [[construct-subspace|subspace]]. Every vector has a unique expression $au+bv+cw$, so the three lines give an [[tech-internal_direct_sum_decomposition|internal direct-sum decomposition]].
  * EXPANSION: treat their sum as one layer
    * The [[construct-sum_of_subspaces|sum]] of the first two lines is the plane $P=\operatorname{span}(u,v)$. By [[tech-regrouping_a_direct_sum|regrouping the direct sum]], the same vector has a plane contribution $au+bv$ and a line contribution $cw$. Each can be recovered uniquely once the layers are specified.
  * INTERPRETATION: Choosing a basis
    * The choice matters. Replacing $w$ by $w+u$ keeps the same plane $P$ and gives a different third line. Both choices decompose the same space.
