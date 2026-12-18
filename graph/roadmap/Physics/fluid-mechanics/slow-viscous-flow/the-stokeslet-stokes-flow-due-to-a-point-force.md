# The Stokeslet: Stokes flow due to a point force

A force concentrated at one point of a viscous fluid that fills space drives an explicit Stokes flow, the Stokeslet, whose velocity falls off like the inverse distance from the point and whose pressure is a dipole.

Let $\mu > 0$ and $F \in \mathbb R^3$. For $x \in \mathbb R^3 \setminus \{0\}$ write $r = |x|$ and put

$$u(x) = \frac{1}{8\pi\mu}\left(\frac{F}{r} + \frac{(F\cdot x)\,x}{r^3}\right), \qquad p(x) = \frac{F\cdot x}{4\pi r^3},$$

that is, $u_i = G_{ij}F_j$, summing over $j$, with the Stokeslet tensor $G_{ij}(x) = \dfrac{1}{8\pi\mu}\left(\dfrac{\delta_{ij}}{r} + \dfrac{x_ix_j}{r^3}\right)$. Then:

1. $u$ and $p$ are smooth on $\mathbb R^3\setminus\{0\}$ and solve the Stokes equations $\mu\,\Delta u = \nabla p$, $\nabla\cdot u = 0$ there.
2. For every $R > 0$, with $n = x/R$ the outward unit normal and $dA$ the area measure on the sphere $|x| = R$, and summing over $i$,

    $$\int_{|x| = R}\left(\mu\,\frac{\partial u_k}{\partial x_i} - p\,\delta_{ik}\right)n_i\,dA = -F_k \qquad (k = 1, 2, 3).$$

3. In the sense of distributions on $\mathbb R^3$,

    $$\mu\,\Delta u - \nabla p = -F\,\delta_0, \qquad \nabla\cdot u = 0,$$

    where $u$ and $p$ stand for the functionals $\varphi \mapsto \int u\,\varphi\,dx$ and $\varphi \mapsto \int p\,\varphi\,dx$ on test functions $\varphi \in C_c^\infty(\mathbb R^3)$, so that their values at the origin are immaterial, and $\delta_0$ is the Dirac mass at the origin, $\delta_0(\varphi) = \varphi(0)$, restricted to compactly supported test functions: $(u, p)$ is the Stokes flow driven by a point force $F$ acting on the fluid at $0$.

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Divergence of a vector field](../../../Probability/stochastic-calculus/fokker-planck-equation/divergence.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)
- [Surface measure on the boundary](../../../Biology/biophysics/weak-cahn-hilliard-darcy-tumour-models/surface-measure.md): here on the sphere $|x| = R$, where it is the area measure $dA$ of item 2.
- [Action of a differential operator on distributions](../../../Analysis/distributions/distributional-derivatives/action-of-a-differential-operator-on-distributions.md)
- [Delta distribution](../../../Analysis/distributions/tempered-distributions/definitions-and-examples/delta-distribution.md): restricted to compactly supported test functions.

## Proof depends on

- [Regular tempered distributions of polynomially weighted integrable functions](../../../Analysis/distributions/tempered-distributions/definitions-and-examples/regular-tempered-distribution.md): applied to each component $f$ of $u$ and of $p$ with $d = 4$ and $g = |f|\,(1 + |x|^2)^{-2}$, which is integrable because $|u| \le C/r$ and $|p| \le C/r^2$; restricted to compactly supported test functions, these are the distributions of item 3.
- [Change of variables to spherical coordinates](../../../Analysis/real-functions/multivariable-calculus/integral-comp-spherical-symm.md): with the volume factor $r^2$, the bounds above make $g$ integrable, the radial integrands being $O(r)$ and $O(1)$ near $0$ and $O(r^{-3})$ and $O(r^{-4})$ at infinity for $u$ and $p$.
- [Stokes' theorem for a smooth manifold with boundary](../../../Geometry/differential-geometry/differentiable-manifolds/differential-forms-and-integration/stokes-theorem-on-manifolds-with-boundary/stokes-for-a-smooth-manifold-with-boundary.md)

## Remarks

The source's claims beyond the statement above. Tong calls $G$ the Stokeslet and the pair $(u, p)$ the Green's function of the Stokes equations (Section 3.4.1, pp. 78–79). Differentiating it gives more singular solutions that decay faster; in particular the dipole velocity $(\Delta G)a$, with zero pressure, solves the Stokes equations outside $0$, and the flow of [Stokes flow past a sphere](../stokes-settling-velocity/stokes-flow-past-a-sphere.md) is a uniform stream plus a Stokeslet and a dipole placed at the centre (pp. 80–81). Lamb finds the pressure of a slow motion under a force density from a Poisson equation whose source is the divergence of the force, lets the force shrink to a single point, and solves the same problem inside a fixed sphere $r = b$, the formulas above being the limit $b \to \infty$ (Art. 340, Eqs. (3)–(15), pp. 605–606); taking the force to be $-6\pi\mu Ua$ along the stream, he finds that this point-force velocity, which tends to zero at infinity, agrees for large $r/a$ with the disturbance in his solution for a stream of speed $U$ past a fixed sphere of radius $a$, that is, with that solution's velocity minus the uniform stream (Art. 340, p. 606, and Art. 337, p. 597).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 340, the equations of slow motion under a force (1)–(2), the concentrated force (7) and the point-force solution (8) and (15), pp. 605–606; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.1, "Flow Around a Sphere", the Green's function (3.23)–(3.24) and its proof, with (3.25) and the flux integral over a sphere, pp. 78–80; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
