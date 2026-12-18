# Divergence theorem on a bounded domain in ℝ³ with C¹ boundary

The integral of the divergence of a continuously differentiable vector field over a bounded open set with $C^1$ boundary equals the flux of the field through the boundary.

Let $\Omega \subseteq \mathbb R^3$ be a bounded open set with $C^1$ boundary and outward unit normal field $\nu$: every point $x$ of its boundary $\partial \Omega$ has an open neighbourhood $W$ and a continuously differentiable function $\rho : W \to \mathbb R$ with $\rho(x) = 0$, $\nabla \rho(x) \neq 0$ and $\Omega \cap W = \{y \in W : \rho(y) < 0\}$, and $\nu(x) = \nabla \rho(x) / |\nabla \rho(x)|$. Let $G \subseteq \mathbb R^3$ be an open set containing the closure $\overline{\Omega}$, and let $X : G \to \mathbb R^3$ be continuously differentiable. Then $\nabla \cdot X$ is integrable on $\Omega$ with respect to Lebesgue measure, $X \cdot \nu$ is integrable on $\partial \Omega$ with respect to the surface measure $dA$ of $\partial \Omega$, which is normalized two-dimensional Hausdorff measure restricted to $\partial \Omega$, and

$$\int_{\Omega} (\nabla \cdot X)(x)\, dx = \int_{\partial \Omega} X(x) \cdot \nu(x)\, dA(x).$$

## Depends on

- [Has C1 Boundary With Normal](../../../Physics/fields-electromagnetism/electrostatics/has-c1-boundary-with-normal.md): the $C^1$ boundary and its outward unit normal.
- [Continuous differentiability on a set](../../calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md)
- [Divergence](../../partial-differential-equations/singularity-formation-for-the-euler-equations/div.md)
- [Bochner integral](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/lebesgue-integral/integral.md)
- [Surface measure of $\partial \Omega$](../../../Biology/cancer-genomics/branching-and-phenotype-structured-tumour-models/phenotype-structured-models-of-tumour-evolution/part-02/surface-measure.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)

## Proof depends on

- [Inverse function theorem](../../calculus-in-normed-spaces/inverse-function-theorem.md): near a boundary point $x$ with defining function $\rho$, the map $y \mapsto \big(L(y - x), -\rho(y)\big)$, where $L : \mathbb R^3 \to \mathbb R^2$ is a linear map whose kernel is spanned by $\nabla \rho(x)$, has an invertible derivative at $x$, so it is a $C^1$ diffeomorphism of a neighbourhood of $x$ onto an open set; on a small enough neighbourhood it maps $\Omega$ onto the part with positive third coordinate and $\partial \Omega$ onto the part with third coordinate zero, as in the source's definition of a $C^1$ boundary, and the source's outward unit normal is $\nabla \rho / |\nabla \rho|$.
- [Integral of a derivative on an ordered interval](../integration/integral-of-a-derivative-on-an-ordered-interval.md) and [the product integral as an iterated integral](../../../MeasureTheory/integration/iterated-integrals/product-integral-as-an-iterated-integral.md): the case of a field supported in a compact subset of a coordinate half-space.
- [Change of variables on an injective differentiable image](change-of-variables-on-an-injective-differentiable-image.md): the identity is unchanged under a $C^1$ change of coordinates.
- [Smooth partition of unity on a set](../../../Geometry/differential-geometry/differentiable-manifolds/smooth-bump-functions-and-partitions-of-unity/smooth-partition-of-unity/smooth-partition-of-unity-on-a-set.md): the local identities are added together.
- [Hausdorff measure on an embedded C¹ submanifold](../../../MeasureTheory/geometric-measure-theory/euclidean-hausdorff-measure/hausdorff-measure-on-an-embedded-c1-submanifold.md), with $n = 2$ and $k = 1$: the source defines the surface measure of $\partial \Omega$ in a local parametrization $\Psi$ of the boundary as $\sqrt{\det(D\Psi^{\mathsf T} D\Psi)}\, dy$, which this page identifies with $dA$. Since $\partial \Omega$ is compact and covered by finitely many such parametrizations, each restricted to a compact set on which its density is bounded, $dA(\partial \Omega)$ is finite.

## Remarks

The source's claims beyond the statement above. The source states the theorem for bounded open subsets of $\mathbb R^n$ in every dimension $n$ (Theorem 1.46, p. 17), and notes that it also applies to a cube and to other regions whose boundary is piecewise smooth (p. 18).

## Sources

- J. K. Hunter, *Notes on Partial Differential Equations*, University of California, Davis, revised 18 June 2014, [§1.12, Theorem 1.46, p. 17](https://www.math.ucdavis.edu/~hunter/pdes/pde_notes.pdf#page=23), stated for a field in $C^1(\overline{\Omega})$, that is, a continuous field whose partial derivatives of order at most one are uniformly continuous in $\Omega$ (§1.2, p. 2), which includes the restriction to $\Omega$ of a field that is continuously differentiable on an open set containing $\overline{\Omega}$, with an outline of its proof: the case of fields supported in a half-space, invariance under a $C^1$ change of coordinates, and a partition of unity. The $C^1$ boundary is defined in §1.10, Definition 1.35, p. 13, by local $C^1$ diffeomorphisms that flatten the boundary; the outward unit normal and the surface measure $\sqrt{\det(D\Psi^{\mathsf T} D\Psi)}\, dy$ in a local parametrization $\Psi$ of the boundary are given in §1.10.2, p. 15; and §1.10.3, p. 16, represents a $C^1$ boundary locally as a graph by the implicit function theorem.
- L. Simon, *Introduction to Geometric Measure Theory*, lecture notes, version © 2017, 2018, PDF dated 7 March 2018, [Chapter 2, §3, Example 3.5(2), pp. 60–61](https://math.stanford.edu/~lms/ntu-gmt-text.pdf), through the linked page, for the identification of the surface measure with normalized two-dimensional Hausdorff measure.
