# Stokes' paradox for a circular cylinder

A sphere in a uniform stream has a steady Stokes flow around it ([Stokes flow past a sphere](../stokes-settling-velocity/stokes-flow-past-a-sphere.md)), but a circular cylinder has none: the planar Stokes equations admit no solution that vanishes on the circle and tends to a nonzero uniform velocity at infinity.

Let $a > 0$, $\mu > 0$ and $U \in \mathbb R^2$ with $U \neq 0$, and write $\Omega = \{x \in \mathbb R^2 : |x| > a\}$ for the region outside the circle of radius $a$. There is no pair $(u, p)$ of a velocity field $u \in C^\infty(\Omega;\mathbb R^2)$ that extends continuously to $\overline\Omega$ and a pressure $p \in C^\infty(\Omega)$ such that

$$\mu\,\Delta u = \nabla p \quad\text{and}\quad \nabla\cdot u = 0 \quad \text{in } \Omega, \qquad u = 0 \quad \text{on } |x| = a, \qquad u(x) \to U \quad \text{as } |x| \to \infty,$$

where $\Delta = \partial^2/\partial x^2 + \partial^2/\partial y^2$ acts on each component of $u$, and $u(x) \to U$ means that for every $\varepsilon > 0$ there is $R > a$ with $|u(x) - U| < \varepsilon$ whenever $|x| > R$.

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Divergence of a vector field](../../../Probability/stochastic-calculus/fokker-planck-equation/divergence.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)

## Proof depends on

- [Stokes' theorem for a smooth manifold with boundary](../../../Geometry/differential-geometry/differentiable-manifolds/differential-forms-and-integration/stokes-theorem-on-manifolds-with-boundary/stokes-for-a-smooth-manifold-with-boundary.md): applied on annuli, it shows that the flux of $u$ through the circle $|x| = \rho$ does not depend on $\rho$; it tends to $0$ as $\rho \to a$, so it vanishes.
- [Parameter derivative of a fixed-interval integral](../../../MeasureTheory/integration/differentiation-under-the-integral-sign/parameter-derivative-of-a-fixed-interval-integral.md): in polar coordinates put $\psi(r, \theta) = -\int_{r_0}^r u_\theta(s, 0)\,ds + \int_0^\theta r\,u_r(r, t)\,dt$ for a fixed $r_0 > a$. Then $\partial_\theta\psi = r\,u_r$, and differentiating under the integral sign and using the continuity equation $\partial_r(r u_r) + \partial_\theta u_\theta = 0$ gives $\partial_r\psi = -u_\theta$, so $\psi$ is a stream function of $u$; it is $2\pi$-periodic in $\theta$ because the flux vanishes. The same step differentiates the $\sin\theta$ coefficient of $\psi$ in $r$.
- [Derivative of an interval integral at the upper endpoint](../../../Analysis/real-functions/integration/derivative-of-an-interval-integral-at-the-upper-endpoint.md): differentiating the two integrals in the construction of $\psi$ with respect to their upper limits.
- [Integral of a derivative on an ordered interval](../../../Analysis/real-functions/integration/integral-of-a-derivative-on-an-ordered-interval.md): integrating $\partial_\theta u_\theta$ in $\theta$ in the computation of $\partial_r\psi$.
- [The pressure and vorticity of a Stokes flow are harmonic](pressure-and-vorticity-of-a-stokes-flow-are-harmonic.md): the stream function is biharmonic.
- [The planar Laplacian in polar coordinates](../../../Analysis/potential-theory/poisson-integral-formula-on-a-disc/fourier-separation/planar-laplacian-in-polar-coordinates.md)
- [Coefficient identity for a $C^1$ periodic function](../../../Analysis/harmonic-analysis/fourier-series/absolutely-convergent-fourier-series/fourier-coeff-on-eq-of-has-deriv-at.md): integrating by parts in $\theta$ isolates the $\sin\theta$ coefficient of the stream function and expresses the matching coefficients of the velocity through it.
- [Radial equation for a biharmonic angular mode](../../../Analysis/potential-theory/biharmonic-fourier-modes-in-a-disk/radial-equation-for-a-biharmonic-angular-mode.md): the $\sin\theta$ coefficient solves the radial equation of the mode $n = 1$.
- [Indicial powers for the biharmonic mode](../../../Analysis/potential-theory/biharmonic-fourier-modes-in-a-disk/indicial-powers-for-the-biharmonic-mode.md): for $n = 1$ the power solutions have the exponents $-1$, $1$, $1$ and $3$, that is $r^{-1}$, $r$ and $r^3$, the exponent $1$ being double.
- [Global existence and uniqueness for homogeneous linear ODEs](../../../Analysis/ordinary-differential-equations/linear-systems-and-fundamental-matrices/exists-unique-has-deriv-at-eq-continuous.md): the radial equation has a four-dimensional solution space; with the further solution $r\ln r$ that Stokes uses (Art. 45, Eq. (130)), the four independent solutions $r^{-1}$, $r$, $r\ln r$ and $r^3$ span it.

## Remarks

The source's claims beyond the statement above. Stokes turns the motion of a cylinder through fluid at rest into a steady problem by imposing on the whole system the opposite velocity. He tries a stream function proportional to $\sin\theta$, whose radial factor combines $r^{-1}$, $r$, $r\ln r$ and $r^3$, and finds that the conditions at infinity leave a single constant, which cannot meet both conditions on the cylinder. A general stream function, expanded in sines of multiples of $\theta$, gives the same conclusion, he argues, because its coefficients evolve independently (Arts. 45–46, pp. 62–64). Within this analysis, which neglects the terms quadratic in the velocity and treats the steady equations as provisional, he concludes that a cylinder set moving from rest never reaches a steady motion: its forward push keeps adding to the mass of fluid it drags along, faster than friction with the distant fluid takes it away, whereas for a sphere the two effects come into balance (Art. 47, pp. 64–65). Lamb observes that the flow due to a point force inside a fixed circle tends to no definite limit as the circle is made larger and larger (Art. 341, Eq. (14), p. 607). Keeping part of the inertia terms, after Oseen, he derives a finite drag on the cylinder, per unit of its length, valid when $|U|a/(2\nu)$ is small, $\nu$ being the kinematic viscosity (Art. 343, Eqs. (1)–(15), pp. 615–616).

## Sources

- G. G. Stokes, "On the effect of the internal friction of fluids on the motion of pendulums", *Transactions of the Cambridge Philosophical Society*, Vol. IX, p. [8] (read 9 December 1850), read in the reprint in G. G. Stokes, *Mathematical and Physical Papers*, Vol. III, Cambridge University Press, 1901, Section IV, Arts. 45–47, pp. 62–65; [scan of Vol. III at the Internet Archive](https://archive.org/details/MathematicalAndPhysicalPapersIii).
- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 343, p. 614, which states the impossibility and credits Stokes, and the remark after Art. 341, Eq. (14), p. 607; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
