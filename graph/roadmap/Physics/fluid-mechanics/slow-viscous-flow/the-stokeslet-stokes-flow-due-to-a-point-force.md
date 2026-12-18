# The Stokeslet: Stokes flow due to a point force

A force concentrated at one point of a viscous fluid that fills space drives an explicit Stokes flow, the Stokeslet: it solves the Stokes equations away from the point, the flux computed in item 2 through every sphere around the point is minus the force, its velocity falls off like the inverse distance from the point and its pressure is a dipole.

Let $\mu > 0$ and $F \in \mathbb R^3$. For $x \in \mathbb R^3 \setminus \{0\}$ write $r = |x|$ and put

$$u(x) = \frac{1}{8\pi\mu}\left(\frac{F}{r} + \frac{(F\cdot x)\,x}{r^3}\right), \qquad p(x) = \frac{F\cdot x}{4\pi r^3},$$

that is, $u_i = G_{ij}F_j$, summing over $j$, with the Stokeslet tensor $G_{ij}(x) = \dfrac{1}{8\pi\mu}\left(\dfrac{\delta_{ij}}{r} + \dfrac{x_ix_j}{r^3}\right)$. Then:

1. $u$ and $p$ are smooth on $\mathbb R^3\setminus\{0\}$ and solve the Stokes equations $\mu\,\Delta u = \nabla p$, $\nabla\cdot u = 0$ there.
2. For every $R > 0$, with $n = x/R$ the outward unit normal and $dA$ the area measure on the sphere $|x| = R$, and summing over $i$,

    $$\int_{|x| = R}\left(\mu\,\frac{\partial u_k}{\partial x_i} - p\,\delta_{ik}\right)n_i\,dA = -F_k \qquad (k = 1, 2, 3).$$

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Divergence of a vector field](../../../Probability/stochastic-calculus/fokker-planck-equation/divergence.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)
- [Surface measure on the boundary](../../../Biology/biophysics/weak-cahn-hilliard-darcy-tumour-models/surface-measure.md): here on the sphere $|x| = R$, where it is the area measure $dA$ of item 2.

## Proof depends on

- [Fourier integral of area measure on a two-sphere](../../../Analysis/harmonic-analysis/oscillatory-integrals-and-restriction/fourier-transform-of-area-measure-on-a-two-sphere.md): on $|x| = R$ the integrand of item 2 equals $-\big(F_k + 3n_k(F\cdot n)\big)/(8\pi R^2)$, so item 2 needs the area $\int dA = 4\pi R^2$ and the second moments $\int n_jn_k\,dA = \tfrac{4\pi R^2}{3}\delta_{jk}$, which give $-(4\pi R^2F_k + 4\pi R^2F_k)/(8\pi R^2) = -F_k$. Both follow from this page, which states the identity $\int e^{ix\cdot\xi}\,dA = 4\pi R\sin(R|\xi|)/|\xi|$ for $\xi \neq 0$. The right side extends to an even smooth function of $\xi$ equal to $4\pi R^2 - \tfrac{2\pi R^4}{3}|\xi|^2 + O(|\xi|^4)$ near $0$; by the next entry the left side is twice differentiable in $\xi$, hence continuous, so the identity holds at $\xi = 0$ too, and comparing the values and the second derivatives at $\xi = 0$ gives $\int dA = 4\pi R^2$ and $\int x_jx_k\,dA = \tfrac{4\pi R^4}{3}\delta_{jk}$.
- [Parameter derivative of an integral under a dominated derivative](../../../MeasureTheory/integration/differentiation-under-the-integral-sign/parameter-derivative-of-an-integral-under-a-dominated-derivative.md): applied twice to $\xi \mapsto \int e^{ix\cdot\xi}\,dA$ on the sphere $|x| = R$, a measure space of finite total measure, where the first and second $\xi$-derivatives $ix_je^{ix\cdot\xi}$ and $-x_jx_ke^{ix\cdot\xi}$ of the integrand are bounded by the constants $R$ and $R^2$, which are integrable.

## Remarks

The source's claims beyond the statement above. Tong calls $G$ the Stokeslet and the pair $(u, p)$ the Green's function of the Stokes equations, the solution of $\mu\nabla^2u - \nabla P = -a\,\delta^3(x)$ with $\nabla\cdot u = 0$ for a constant vector $a$, his Eqs. (3.23)–(3.24); he verifies the equation away from the origin and fixes the strength of the point source from the flux through a sphere, which is item 2 with $F = a$ (Section 3.4.1, pp. 78–80). Differentiating it gives more singular solutions that decay faster; in particular the dipole velocity $(\Delta G)a$, with zero pressure, solves the Stokes equations outside $0$, and the flow of [Stokes flow past a sphere](../stokes-settling-velocity/stokes-flow-past-a-sphere.md) is a uniform stream plus a Stokeslet and a dipole placed at the centre (pp. 80–81). Lamb finds the pressure of a slow motion under a force density from a Poisson equation whose source is the divergence of the force, lets the force shrink to a single point, and solves the same problem inside a fixed sphere $r = b$, the formulas above being the limit $b \to \infty$ (Art. 340, Eqs. (3)–(15), pp. 605–606); taking the force to be $-6\pi\mu Ua$ along the stream, he finds that this point-force velocity, which tends to zero at infinity, agrees for large $r/a$ with the disturbance in his solution for a stream of speed $U$ past a fixed sphere of radius $a$, that is, with that solution's velocity minus the uniform stream (Art. 340, p. 606, and Art. 337, p. 597).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 340, the equations of slow motion under a force (1)–(2), the concentrated force (7) and the point-force solution (8) and (15), pp. 605–606; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.1, "Flow Around a Sphere", the Green's function (3.23)–(3.24) and its proof, with (3.25) and the flux integral over a sphere, pp. 78–80; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
