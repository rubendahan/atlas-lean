# Reynolds transport theorem in boundary-flux form

For a region carried by a flow, the rate of change of the integral of a quantity equals the integral of its local rate of change over the region plus the flux of the quantity through the moving boundary, carried by the normal component of the velocity there.

Let $U \subseteq \mathbb R^3$ be open, $I \subseteq \mathbb R$ an open interval, $t_0 \in I$, and $v : U \times I \to \mathbb R^3$ a continuously differentiable velocity field. Let $U_0 \subseteq U$ be open, and suppose that for every $a \in U_0$ the particle path through $a$, the solution $t \mapsto X(t, a)$ of $\partial_t X(t, a) = v\big(X(t, a), t\big)$ with $X(t_0, a) = a$, is defined for every $t \in I$ and takes its values in $U$. Let $\Omega_0$ be a bounded open set whose closure lies in $U_0$, and let $\Omega(t) = \{X(t, a) : a \in \Omega_0\}$ for $t \in I$. Suppose that for every $t \in I$ the open set $\Omega(t)$ has $C^1$ boundary with outward unit normal field $n_t$: every point $x$ of its boundary $\partial \Omega(t)$ has an open neighbourhood $W$ and a continuously differentiable function $\rho : W \to \mathbb R$ with $\rho(x) = 0$, $\nabla \rho(x) \neq 0$ and $\Omega(t) \cap W = \{y \in W : \rho(y) < 0\}$, and $n_t(x) = \nabla \rho(x) / |\nabla \rho(x)|$. Let $f : U \times I \to \mathbb R$ be continuously differentiable. Then $t \mapsto \int_{\Omega(t)} f(x, t)\, dx$, an integral with respect to Lebesgue measure on $\mathbb R^3$, is differentiable on $I$, and for every $t \in I$

$$\frac{d}{dt} \int_{\Omega(t)} f(x, t)\, dx = \int_{\Omega(t)} \frac{\partial f}{\partial t}(x, t)\, dx + \int_{\partial \Omega(t)} f(x, t)\, \big(v(x, t) \cdot n_t(x)\big)\, dA(x),$$

where $dA$ is the surface measure of $\partial \Omega(t)$: two-dimensional Hausdorff measure, normalized to agree with area, restricted to $\partial \Omega(t)$.

## Depends on

- [Reynolds transport theorem for a region carried by a flow](reynolds-transport-theorem-volume-form.md): the same particle paths and regions $\Omega(t)$; the proof starts from its formula.
- [Fréchet derivative at a point](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/derivative-at-a-point.md)
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md)
- [Bochner integral](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/lebesgue-integral/integral.md)
- [Has C1 Boundary With Normal](../../fields-electromagnetism/electrostatics/has-c1-boundary-with-normal.md): the $C^1$ boundary and its outward unit normal.
- [Surface measure of $\partial \Omega$](../../../Biology/cancer-genomics/branching-and-phenotype-structured-tumour-models/phenotype-structured-models-of-tumour-evolution/part-02/surface-measure.md)

## Proof depends on

- [Unification of Green's, Stokes', divergence, and Cauchy integral theorems](../../../LinearAlgebra/bilinear-and-quadratic-forms/clifford-algebras-and-spin-geometry/geometric-algebra-and-calculus/unification-of-green-stokes-divergence-and-cauchy-theorems.md): the Gauss divergence theorem in item 1, applied to $x \mapsto f(x, t)\, v(x, t)$ on $M = \overline{\Omega(t)}$, turns $\int_{\Omega(t)} \nabla \cdot (f v)\, dx$ in the volume form into the boundary integral, once its measures are identified as in the next three items.
- [Implicit function theorem](../../../Analysis/real-functions/multivariable-calculus/implicit-function-theorem.md): near each boundary point the set $\{\rho = 0\}$ is the graph of a $C^1$ function over the plane orthogonal to $\nabla \rho(x)$, with $\Omega(t)$ on the side $\rho < 0$. So $M$ is a compact $3$-dimensional $C^1$ submanifold of $\mathbb R^3$ with boundary $\partial \Omega(t)$, a $C^1$ surface, and the outward normal of item 1 is $n_t$.
- [Riemannian volume of an inner product space](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/riemannian-volume/riemannian-volume-inner-product-space.md) and [images in higher dimension](../../../MeasureTheory/geometric-measure-theory/null-images-of-differentiable-maps/add-haar-image-eq-zero-of-finrank-lt-fin.md): the volume element of item 1 on $M$ is Lebesgue measure, and $\partial \Omega(t)$, covered by finitely many images of $C^1$ maps from open subsets of $\mathbb R^2$, has Lebesgue measure zero, so the integral over $M$ is the Lebesgue integral over $\Omega(t)$.
- The boundary element of item 1 is the area measure of the $C^1$ surface $\partial \Omega(t)$, which equals normalized two-dimensional Hausdorff measure restricted to $\partial \Omega(t)$ by the area formula (L. Simon, *Introduction to Geometric Measure Theory*, Chapter 2, Theorem 3.3, p. 57, and Example 3.5(2), pp. 60–61).

## Sources

- Mathematical Institute, University of Oxford, *B5.4 Waves and Compressible Flow*, lecture notes, Hilary Term 2026, [§1.2, equations (1.1) and (1.6), pp. 1–2](https://courses.maths.ox.ac.uk/pluginfile.php/117965/mod_resource/content/5/wcf.pdf): for a volume moving with the fluid, the notes give the boundary-flux formula (1.6) and identify its boundary term, through the divergence theorem, with the term $\int \nabla \cdot (f u)\, dV$ of the volume form (1.1), which they prove in §1.3, pp. 3–4. This page rests on that identification and on the proof of (1.1), not on the informal derivation (1.2)–(1.5) of (1.6).
- Mathematical Institute, University of Oxford, *Part A Fluid Dynamics & Waves*, lecture notes, Chapter 1, "Equations of motion", draft date 29 January 2024, [§1.6.4, equation (1.82), p. 1–20](https://courses.maths.ox.ac.uk/pluginfile.php/117218/mod_resource/content/1/fluids1.pdf), for the divergence theorem in the form used.
- L. Simon, *Introduction to Geometric Measure Theory*, lecture notes, version © 2017, 2018, [Chapter 2, §3, Theorem 3.3 (area formula), p. 57, and Example 3.5(2), pp. 60–61](https://math.stanford.edu/~lms/ntu-gmt-text.pdf), used in the proof: on an embedded $C^1$ submanifold of $\mathbb R^{n + k}$, $n$-dimensional Hausdorff measure, normalized as in Chapter 1, §2, equations (2.1)–(2.2), p. 11, agrees with the Riemannian volume measure.
