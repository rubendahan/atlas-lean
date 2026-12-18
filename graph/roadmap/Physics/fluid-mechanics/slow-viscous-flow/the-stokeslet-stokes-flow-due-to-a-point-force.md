# The Stokeslet: Stokes flow due to a point force

A force concentrated at one point of a viscous fluid that fills space drives an explicit Stokes flow, the Stokeslet: it solves the Stokes equations away from the point, the flux computed in item 2 through every sphere around the point is minus the force, its velocity falls off like the inverse distance from the point and its pressure is a dipole.

Let $\mu > 0$ and $F \in \mathbb R^3$. For $x \in \mathbb R^3 \setminus \{0\}$ write $r = |x|$ and put

$$u(x) = \frac{1}{8\pi\mu}\left(\frac{F}{r} + \frac{(F\cdot x)\,x}{r^3}\right), \qquad p(x) = \frac{F\cdot x}{4\pi r^3},$$

that is, $u_i = G_{ij}F_j$, summing over $j$, with the Stokeslet tensor $G_{ij}(x) = \dfrac{1}{8\pi\mu}\left(\dfrac{\delta_{ij}}{r} + \dfrac{x_ix_j}{r^3}\right)$. Then:

1. $u$ and $p$ are smooth on $\mathbb R^3\setminus\{0\}$ and solve the Stokes equations $\mu\,\Delta u = \nabla p$, $\nabla\cdot u = 0$ there.
2. For every $R > 0$, write $X(\varphi, \theta) = R(\sin\varphi\cos\theta, \sin\varphi\sin\theta, \cos\varphi)$ for the point of the sphere $|x| = R$ with polar angle $\varphi$ and azimuth $\theta$, and $n = X/R$ for the outward unit normal there. Then, summing over $i$,

    $$\int_0^{2\pi}\!\!\int_0^{\pi}\Big(\mu\,\frac{\partial u_k}{\partial x_i} - p\,\delta_{ik}\Big)\big(X(\varphi, \theta)\big)\,n_i(\varphi, \theta)\,R^2\sin\varphi\,d\varphi\,d\theta = -F_k \qquad (k = 1, 2, 3),$$

    the inner and outer integrals being integrals of continuous functions over intervals for Lebesgue measure.

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Divergence of a vector field](../../../Probability/stochastic-calculus/fokker-planck-equation/divergence.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md): smoothness on the open set $\mathbb R^3\setminus\{0\}$ in item 1.
- [Lebesgue measure on the real line](../../../MeasureTheory/lebesgue-measure/lebesgue-measure-on-euclidean-spaces/lebesgue-measure-on-the-real-line/lebesgue-measure.md)
- [Bochner integral](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/lebesgue-integral/integral.md): the integrals over intervals in item 2.

## Proof depends on

- [Integral of a derivative on an ordered interval](../../../Analysis/real-functions/integration/integral-of-a-derivative-on-an-ordered-interval.md): at $X(\varphi, \theta)$ the integrand of item 2, before the factor $R^2\sin\varphi$, equals $-\big(F_k + 3n_k(F\cdot n)\big)/(8\pi R^2)$, so the left side is $-\frac{1}{8\pi}\big(F_kI + 3\sum_jF_jI_{jk}\big)$ with $I = \int_0^{2\pi}\!\int_0^\pi\sin\varphi\,d\varphi\,d\theta$ and $I_{jk} = \int_0^{2\pi}\!\int_0^\pi n_jn_k\sin\varphi\,d\varphi\,d\theta$. From the antiderivatives of $\sin\varphi$, $\cos^2\varphi\sin\varphi$, $\sin^3\varphi$, $\cos^2\theta$, $\sin^2\theta$, $\cos\theta$, $\sin\theta$ and $\cos\theta\sin\theta$: $I = 4\pi$, $I_{33} = 2\pi\cdot\tfrac23$, $I_{11} = I_{22} = \pi\cdot\tfrac43$, so each diagonal $I_{jj} = \tfrac{4\pi}{3}$, and $I_{jk} = 0$ for $j \neq k$ because $\int_0^{2\pi}\cos\theta\,d\theta$, $\int_0^{2\pi}\sin\theta\,d\theta$ and $\int_0^{2\pi}\cos\theta\sin\theta\,d\theta$ vanish. Hence the left side is $-\frac{1}{8\pi}(4\pi F_k + 4\pi F_k) = -F_k$.

## Remarks

The source's claims beyond the statement above. Tong calls $G$ the Stokeslet and the pair $(u, p)$ the Green's function of the Stokes equations, the solution of $\mu\nabla^2u - \nabla P = -a\,\delta^3(x)$ with $\nabla\cdot u = 0$ for a constant vector $a$, his Eqs. (3.23)–(3.24); he verifies the equation away from the origin and fixes the strength of the point source by the flux through a sphere centred at the origin, which he evaluates using rotational symmetry and a trace rather than coordinates (Section 3.4.1, pp. 78–80). With $F = a$, the iterated integral of item 2 is that flux written in spherical coordinates. Differentiating it gives more singular solutions that decay faster; in particular the dipole velocity $(\Delta G)a$, with zero pressure, solves the Stokes equations outside $0$, and the flow of [Stokes flow past a sphere](../stokes-settling-velocity/stokes-flow-past-a-sphere.md) is a uniform stream plus a Stokeslet and a dipole placed at the centre (pp. 80–81). Lamb finds the pressure of a slow motion under a force density from a Poisson equation whose source is the divergence of the force, lets the force shrink to a single point, and solves the same problem inside a fixed sphere $r = b$, the formulas above being the limit $b \to \infty$ (Art. 340, Eqs. (3)–(15), pp. 605–606); taking the force to be $-6\pi\mu Ua$ along the stream, he finds that this point-force velocity, which tends to zero at infinity, agrees for large $r/a$ with the disturbance in his solution for a stream of speed $U$ past a fixed sphere of radius $a$, that is, with that solution's velocity minus the uniform stream (Art. 340, p. 606, and Art. 337, p. 597).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 340, the equations of slow motion under a force (1)–(2), the concentrated force (7) and the point-force solution (8) and (15), pp. 605–606; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.1, "Flow Around a Sphere", the Green's function (3.23)–(3.24) and its proof, with (3.25) and the flux integral over a sphere, pp. 78–80; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
