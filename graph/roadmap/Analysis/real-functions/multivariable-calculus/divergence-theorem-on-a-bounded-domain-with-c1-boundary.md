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

- [Implicit function theorem](implicit-function-theorem.md): near each boundary point, after relabelling the coordinates, $\Omega$ lies on one side of the graph of a $C^1$ function $h$ of the other two coordinates, as in the local graph representation of the source.
- [Heine–Borel theorem](../../../Topology/metric-spaces/heine-borel.md): $\overline{\Omega}$ is closed and bounded, hence compact, so finitely many of the neighbourhoods below, with $\Omega$, cover it.
- [Smooth partitions of unity subordinate to a finite open cover](../../distributions/test-function-partition-of-unity.md): for a finite open cover of the compact set $\overline{\Omega}$ by such neighbourhoods and $\Omega$ itself, it splits $X$ on $\overline{\Omega}$ into finitely many $C^1$ fields, each supported in one set of the cover.
- [Scalar multiplication of continuously differentiable maps on sets](../../calculus-in-normed-spaces/smooth-maps/scalar-multiplication-on-sets.md): each piece $\varphi_i X$ is continuously differentiable on $G$.
- [Product rule for partial derivatives](../../../Probability/stochastic-calculus/fokker-planck-equation/pderiv-mul.md): each piece satisfies $\nabla \cdot (\varphi_i X) = \nabla \varphi_i \cdot X + \varphi_i\, \nabla \cdot X$, and the divergences of the pieces add up to $\nabla \cdot X$ on $\overline{\Omega}$.
- [Fréchet derivative of a composition](../../calculus-in-normed-spaces/frechet-derivatives/fr-chet-differentiability/composition.md), [composition of continuously differentiable maps on sets](../../calculus-in-normed-spaces/smooth-maps/composition-on-sets.md) and [change of variables on an injective differentiable image](change-of-variables-on-an-injective-differentiable-image.md): the shear that moves the graph of $h$ to a coordinate plane has Jacobian determinant $1$, and each piece composed with its inverse is continuously differentiable.
- [Divergence is the trace of the Jacobian](../../../ComputerScience/machine-learning/diffusion-and-flow-generative-models/divergence-eq-trace-jacobian.md): the linked definition of divergence is the trace of the derivative, and the computation below integrates its expression $\sum_i \partial_i X_i$ one coordinate at a time.
- [Product integral as an iterated integral](../../../MeasureTheory/integration/iterated-integrals/product-integral-as-an-iterated-integral.md) and [integral of a derivative on an ordered interval](../integration/integral-of-a-derivative-on-an-ordered-interval.md): the integral of the divergence of each piece, whose support may meet the boundary.
- [Hausdorff measure on an embedded C¹ submanifold](../../../MeasureTheory/geometric-measure-theory/euclidean-hausdorff-measure/hausdorff-measure-on-an-embedded-c1-submanifold.md), with $n = 2$ and $k = 1$: on the graph of $h$, $dA = \sqrt{1 + |\nabla h|^2}$ times the area element of the plane, which with the source's formula for $\nu$ in terms of $h$ gives the boundary integral.

## Remarks

The source's claims beyond the statement above. The source states the theorem for bounded open subsets of $\mathbb R^n$ in every dimension $n$ (Theorem 1.46, p. 17), and notes that it also applies to a cube and to other regions whose boundary is piecewise smooth (p. 18).

The page [Unification of Green's, Stokes', divergence, and Cauchy integral theorems](../../../LinearAlgebra/bilinear-and-quadratic-forms/clifford-algebras-and-spin-geometry/geometric-algebra-and-calculus/unification-of-green-stokes-divergence-and-cauchy-theorems.md) states a form of this identity, including piecewise $C^1$ boundaries, in the language of geometric calculus.

## Sources

- J. K. Hunter, *Notes on Partial Differential Equations*, University of California, Davis, revised 18 June 2014, [§1.12, Theorem 1.46, p. 17](https://www.math.ucdavis.edu/~hunter/pdes/pde_notes.pdf#page=23), stated for a field in $C^1(\overline{\Omega})$, that is, a continuous field whose partial derivatives of order at most one are uniformly continuous in $\Omega$ (§1.2, p. 2), which includes the restriction to $\Omega$ of a field that is continuously differentiable on an open set containing $\overline{\Omega}$, with an outline of its proof: the case of fields supported in a half-space, invariance under a $C^1$ change of coordinates, and a partition of unity. The $C^1$ boundary is defined in §1.10, Definition 1.35, p. 13, by local $C^1$ diffeomorphisms that flatten the boundary; the outward unit normal and the surface measure $\sqrt{\det(D\Psi^{\mathsf T} D\Psi)}\, dy$ in a local parametrization $\Psi$ of the boundary are given in §1.10.2, p. 15; and §1.10.3, p. 16, represents a $C^1$ boundary locally as a graph by the implicit function theorem.
- L. Simon, *Introduction to Geometric Measure Theory*, lecture notes, version © 2017, 2018, PDF dated 7 March 2018, [Chapter 2, §3, Example 3.5(2), pp. 60–61](https://math.stanford.edu/~lms/ntu-gmt-text.pdf), through the linked page, for the identification of the surface measure with normalized two-dimensional Hausdorff measure.
