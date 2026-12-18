# Uniqueness of Stokes flow with prescribed boundary velocity

In a bounded region, two Stokes flows with no body force that have the same velocity on the boundary have the same velocity everywhere.

Let $V \subset \mathbb R^3$ be a bounded open set with smooth boundary, so that $\overline V$ is a compact smooth manifold with boundary, and let $\mu > 0$. Here $C^k(\overline V)$ means restrictions to $\overline V$ of $C^k$ functions on a neighbourhood of $\overline V$. For $j = 1, 2$ let $u_j \in C^2(\overline V;\mathbb R^3)$ and $p_j \in C^1(\overline V)$ solve the Stokes equations

$$\mu\,\Delta u_j = \nabla p_j, \qquad \nabla\cdot u_j = 0 \qquad \text{in } V,$$

where the Laplacian $\Delta$ acts on each component. If $u_1 = u_2$ on $\partial V$, then $u_1 = u_2$ on $\overline V$.

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Divergence of a vector field](../../../Probability/stochastic-calculus/fokker-planck-equation/divergence.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)
- [Has Smooth Boundary](../../../Geometry/differential-geometry/differentiable-manifolds/differential-topology/sets-with-smooth-boundary-in-boundaryless-manifo/has-smooth-boundary.md): the hypothesis that $V$ has smooth boundary, which makes $\overline V$ a compact manifold with boundary.
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md): the classes $C^k(\overline V)$, of functions $C^k$ on a neighbourhood of $\overline V$.

## Proof depends on

- [Product rule for partial derivatives](../../../Probability/stochastic-calculus/fokker-planck-equation/pderiv-mul.md): the energy identity for the difference of the two flows.
- [Stokes' theorem for a smooth manifold with boundary](../../../Geometry/differential-geometry/differentiable-manifolds/differential-forms-and-integration/stokes-theorem-on-manifolds-with-boundary/stokes-for-a-smooth-manifold-with-boundary.md): the divergence term of that identity, whose boundary integral vanishes.
- [Integral of a nonnegative integrable function](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/lebesgue-integral/of-real-integral-eq-lintegral-of-real.md): the real integral of $|\nabla(u_1 - u_2)|^2$ in the energy identity equals its integral as a function with values in $[0, \infty]$.
- [A nonnegative function with integral zero vanishes almost everywhere](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/lebesgue-integral/lintegral-eq-zero-iff.md): the gradient of the difference vanishes almost everywhere, hence everywhere by continuity.
- [The unit ball has positive volume](../../../Biology/cancer-genomics/driver-mutations-in-a-two-type-branching-process/unit-ball-volume-pos.md): after translation and scaling, every ball of positive radius has positive volume, for the passage from almost everywhere to everywhere.
- [Change of variables on an injective differentiable image](../../../Analysis/real-functions/multivariable-calculus/change-of-variables-on-an-injective-differentiable-image.md): for the map $y \mapsto x + \rho y$, with determinant $\rho^3$, the ball of radius $\rho$ about $x$ has $\rho^3$ times the volume of the unit ball.
- [Is const of mfderiv eq zero](../../../Geometry/differential-geometry/differentiable-manifolds/derivatives/derivatives-and-tangent-maps-on-manifolds/derivative-of-a-map-between-manifolds/is-const-of-mfderiv-eq-zero-2.md): the difference is constant on each connected component of $V$.

## Remarks

The source's claims beyond the statement above. Tong proves the uniqueness in the way one proves it for the Laplace equation: he integrates the difference of the two velocities against the difference of the two momentum equations (Section 3.4.2, p. 83). He also asserts that the flow of [Stokes flow past a sphere](../stokes-settling-velocity/stokes-flow-past-a-sphere.md) is the only flow with its boundary conditions (p. 83); the statement above covers bounded regions only. Lamb derives the uniqueness from the minimum-dissipation property of [Helmholtz's minimum-dissipation theorem](../stokes-settling-velocity/helmholtz-minimum-dissipation-theorem.md), attributes it to Helmholtz, and admits extraneous forces derived from a single-valued potential (Art. 344, p. 618). Following Korteweg, he adds a statement about unsteady slow motion, in which the terms quadratic in the velocity are neglected but its rate of change is kept: if the boundary velocities are held fixed and every extraneous force is the gradient of a single-valued function, the dissipation decreases as long as the velocity still changes in time, and Lamb concludes that the motion tends to the steady one, which is therefore both unique and stable (Eqs. (10)–(12), pp. 618–619).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.2, "Uniqueness and the Minimum Dissipation Theorem", the uniqueness proof, p. 83; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 344, theorems of Helmholtz and Korteweg, pp. 617–619; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
