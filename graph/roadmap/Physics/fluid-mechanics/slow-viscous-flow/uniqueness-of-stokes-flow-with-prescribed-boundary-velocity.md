# Uniqueness of Stokes flow with prescribed boundary velocity

In a bounded region, two Stokes flows that have the same velocity on the boundary have the same velocity everywhere.

Let $V \subset \mathbb R^3$ be a bounded open set with smooth boundary, so that $\overline V$ is a compact smooth manifold with boundary, and let $\mu > 0$. Here $C^k(\overline V)$ means restrictions to $\overline V$ of $C^k$ functions on a neighbourhood of $\overline V$. For $j = 1, 2$ let $u_j \in C^2(\overline V;\mathbb R^3)$ and $p_j \in C^1(\overline V)$ solve the Stokes equations

$$\mu\,\Delta u_j = \nabla p_j, \qquad \nabla\cdot u_j = 0 \qquad \text{in } V,$$

where the Laplacian $\Delta$ acts on each component. If $u_1 = u_2$ on $\partial V$, then $u_1 = u_2$ on $\overline V$.

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)

## Proof depends on

- [Stokes' theorem for a smooth manifold with boundary](../../../Geometry/differential-geometry/differentiable-manifolds/differential-forms-and-integration/stokes-theorem-on-manifolds-with-boundary/stokes-for-a-smooth-manifold-with-boundary.md)

## Remarks

The source's claims beyond the statement above. Tong proves the uniqueness in the way one proves it for the Laplace equation: he integrates the difference of the two velocities against the difference of the two momentum equations (Section 3.4.2, p. 83). He also asserts that the flow of [Stokes flow past a sphere](../stokes-settling-velocity/stokes-flow-past-a-sphere.md) is the only flow with its boundary conditions (p. 83); the statement above covers bounded regions only. Lamb derives the uniqueness from the minimum-dissipation property of [Helmholtz's minimum-dissipation theorem](../stokes-settling-velocity/helmholtz-minimum-dissipation-theorem.md), attributes it to Helmholtz, and admits extraneous forces derived from a single-valued potential (Art. 344, p. 618). Following Korteweg, he adds that, when inertia is neglected and every extraneous force is the gradient of a single-valued function, if the boundary velocities are kept fixed, every slow motion in the region approaches this steady motion, which is thus stable (Eq. (12), pp. 618–619).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.2, "Uniqueness and the Minimum Dissipation Theorem", the uniqueness proof, p. 83; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 344, theorems of Helmholtz and Korteweg, pp. 617–619; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
