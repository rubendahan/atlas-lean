# Stokes' paradox for a circular cylinder

A sphere in a uniform stream has a steady Stokes flow around it ([Stokes flow past a sphere](../stokes-settling-velocity/stokes-flow-past-a-sphere.md)), but a circular cylinder has none: the planar force-free Stokes equations admit no solution that vanishes on the circle and tends to a nonzero uniform velocity at infinity.

Let $a > 0$, $\mu > 0$ and $U \in \mathbb R^2$ with $U \neq 0$, and write $\Omega = \{x \in \mathbb R^2 : |x| > a\}$ for the region outside the circle of radius $a$. There is no pair $(u, p)$ of a velocity field $u \in C^\infty(\Omega;\mathbb R^2)$ that extends continuously to $\overline\Omega$ and a pressure $p \in C^\infty(\Omega)$ such that

$$\mu\,\Delta u = \nabla p \quad\text{and}\quad \nabla\cdot u = 0 \quad \text{in } \Omega, \qquad u = 0 \quad \text{on } |x| = a, \qquad u(x) \to U \quad \text{as } |x| \to \infty,$$

where $\Delta = \partial^2/\partial x^2 + \partial^2/\partial y^2$ acts on each component of $u$, and $u(x) \to U$ means that for every $\varepsilon > 0$ there is $R > a$ with $|u(x) - U| < \varepsilon$ whenever $|x| > R$.

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Divergence of a vector field](../../../Probability/stochastic-calculus/fokker-planck-equation/divergence.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md): the class $C^\infty(\Omega)$.

## Proof depends on

- [Real planar rotation matrices](../../../LinearAlgebra/special-matrices/rotation-matrices/real-planar-rotation-matrices.md): a rotation of the plane takes $U$ to $(|U|, 0)$.
- [Laplacian comp linear Isometry Equiv](../../../Analysis/potential-theory/fundamental-solutions-of-the-laplacian/laplacian-comp-linear-isometry-equiv.md): the rotated velocity and pressure still solve the Stokes equations.
- [Chain rule for Jacobian matrices](../../../Analysis/real-functions/multivariable-calculus/jacobian-matrix/jacobian-matrix-comp.md): the same change of coordinates, and the polar coordinates.
- [Inverse function theorem](../../../Analysis/calculus-in-normed-spaces/inverse-function-theorem.md): local polar charts are smooth, so the stream function built in polar coordinates is smooth in Cartesian coordinates.
- [Composition of continuously differentiable maps on sets](../../../Analysis/calculus-in-normed-spaces/smooth-maps/composition-on-sets.md): the stream function, smooth in polar coordinates, is smooth in Cartesian coordinates.
- [Stokes' theorem for a smooth manifold with boundary](../../../Geometry/differential-geometry/differentiable-manifolds/differential-forms-and-integration/stokes-theorem-on-manifolds-with-boundary/stokes-for-a-smooth-manifold-with-boundary.md): on annuli, the flux of $u$ through the circles $|x| = \rho$ does not depend on $\rho$.
- [Parameter derivative of a fixed-interval integral](../../../MeasureTheory/integration/differentiation-under-the-integral-sign/parameter-derivative-of-a-fixed-interval-integral.md): constructing a single-valued stream function in polar coordinates, and differentiating its $\sin\theta$ coefficient in $r$.
- [Derivative of an interval integral at the upper endpoint](../../../Analysis/real-functions/integration/derivative-of-an-interval-integral-at-the-upper-endpoint.md): the same construction.
- [Integral of a derivative on an ordered interval](../../../Analysis/real-functions/integration/integral-of-a-derivative-on-an-ordered-interval.md): the same construction.
- [The pressure and vorticity of a Stokes flow are harmonic](pressure-and-vorticity-of-a-stokes-flow-are-harmonic.md): the stream function is biharmonic.
- [The planar Laplacian in polar coordinates](../../../Analysis/potential-theory/poisson-integral-formula-on-a-disc/fourier-separation/planar-laplacian-in-polar-coordinates.md): the radial equation of the $\sin\theta$ coefficient on the exterior annuli.
- [Radial equation for a biharmonic angular mode](../../../Analysis/potential-theory/biharmonic-fourier-modes-in-a-disk/radial-equation-for-a-biharmonic-angular-mode.md): its operator identity, local in $r$, gives $L_1(L_1f) = 0$ on each exterior annulus.
- [Coefficient identity for a $C^1$ periodic function](../../../Analysis/harmonic-analysis/fourier-series/absolutely-convergent-fourier-series/fourier-coeff-on-eq-of-has-deriv-at.md): integrating by parts in $\theta$ for that coefficient and the matching coefficients of the velocity.
- [Norm of an integral](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/lebesgue-integral/norm-integral-le-integral-norm.md): on each circle, a velocity error at most $E$ gives errors at most $4E/\pi$ in the Fourier coefficients of the velocity, normalised by $1/\pi$, which passes the limits at the wall and at infinity to the coefficients.
- [Indicial powers for the biharmonic mode](../../../Analysis/potential-theory/biharmonic-fourier-modes-in-a-disk/indicial-powers-for-the-biharmonic-mode.md): the power solutions $r^{-1}$, $r$ and $r^3$ of the radial equation.
- [Variation of constants on a compact interval](../../../Analysis/ordinary-differential-equations/variation-of-constants-on-a-compact-interval.md): after $r = e^t$, the radial equation has a four-dimensional solution space, which $r\ln r$, the further solution in Stokes's Eq. (130), completes.
- [Product rule for partial derivatives](../../../Probability/stochastic-calculus/fokker-planck-equation/pderiv-mul.md): the second application of $L_1$ in the variable $t = \ln r$, which differentiates the factor $r^{-2}$.
- [Real logarithm](../../../Analysis/special-functions/elementary-transcendental-functions/real-logarithm/log.md): the substitution $r = e^t$ and the solution $r\ln r$.
- [The principal logarithm is holomorphic on the slit plane with derivative 1/z](../../../Analysis/special-functions/elementary-transcendental-functions/principal-logarithm-holomorphic.md): on the positive real axis the principal logarithm is the real logarithm, with derivative $1/r$, for the substitution $r = e^t$ and the solution $r\ln r$.

## Remarks

The source's claims beyond the statement above. Stokes turns the motion of a cylinder through fluid at rest into a steady problem by imposing on the whole system the opposite velocity. He tries a stream function proportional to $\sin\theta$, whose radial factor combines $r^{-1}$, $r$, $r\ln r$ and $r^3$, and finds that the conditions at infinity leave a single constant, which cannot meet both conditions on the cylinder. Taking the stream function to vanish on the positive and negative parts of the axis, he expands it on $0 \le \theta \le \pi$ in sines of multiples of $\theta$ and argues that this general form gives the same conclusion, because its coefficients evolve independently (Arts. 45–46, pp. 62–64). Within this analysis, which neglects the terms quadratic in the velocity and treats the steady equations as provisional, he concludes that a cylinder set moving from rest never reaches a steady motion: its forward push keeps adding to the mass of fluid it drags along, faster than friction with the distant fluid takes it away, whereas for a sphere the two effects come into balance (Art. 47, pp. 64–65). Lamb observes that the flow due to a point force inside a fixed circle tends to no definite limit as the circle is made larger and larger (Art. 341, Eq. (14), p. 607). Keeping part of the inertia terms, after Oseen, he derives a finite drag on the cylinder, per unit of its length, valid when $|U|a/(2\nu)$ is small, $\nu$ being the kinematic viscosity (Art. 343, Eqs. (1)–(15), pp. 615–616).

## Sources

- G. G. Stokes, "On the effect of the internal friction of fluids on the motion of pendulums", *Transactions of the Cambridge Philosophical Society*, Vol. IX, p. [8] (read 9 December 1850), read in the reprint in G. G. Stokes, *Mathematical and Physical Papers*, Vol. III, Cambridge University Press, 1901, Section IV, Arts. 45–47, pp. 62–65; [scan of Vol. III at the Internet Archive](https://archive.org/details/MathematicalAndPhysicalPapersIii).
- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 343, p. 614, which states the impossibility and credits Stokes, and the remark after Art. 341, Eq. (14), p. 607; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
