# The Stokeslet: Stokes flow due to a point force

A force concentrated at one point of a viscous fluid that fills space drives an explicit Stokes flow, the Stokeslet: it solves the force-free Stokes equations away from the point, the iterated integral of item 2, taken in spherical coordinates about the point, equals minus the force, its velocity falls off like the inverse distance from the point and its pressure is $F\cdot x/(4\pi|x|^3)$.

Let $\mu > 0$ and $F \in \mathbb R^3$. For $x \in \mathbb R^3 \setminus \{0\}$ write $r = |x|$ and put

$$u(x) = \frac{1}{8\pi\mu}\left(\frac{F}{r} + \frac{(F\cdot x)\,x}{r^3}\right), \qquad p(x) = \frac{F\cdot x}{4\pi r^3},$$

that is, $u_i = G_{ij}F_j$, summing over $j$, with the Stokeslet tensor $G_{ij}(x) = \dfrac{1}{8\pi\mu}\left(\dfrac{\delta_{ij}}{r} + \dfrac{x_ix_j}{r^3}\right)$, where $\delta_{ij}$ is $1$ if $i = j$ and $0$ otherwise. Then:

1. $u$ and $p$ are smooth on $\mathbb R^3\setminus\{0\}$ and solve the Stokes equations $\mu\,\Delta u = \nabla p$, $\nabla\cdot u = 0$ there.
2. For every $R > 0$, write $X(\varphi, \theta) = R(\sin\varphi\cos\theta, \sin\varphi\sin\theta, \cos\varphi)$ for the point of the sphere $|x| = R$ with polar angle $\varphi$ and azimuth $\theta$, and $n = X/R$ for the outward unit normal there. Then, summing over $i$,

    $$\int_0^{2\pi}\!\!\int_0^{\pi}\Big(\mu\,\frac{\partial u_k}{\partial x_i} - p\,\delta_{ik}\Big)\big(X(\varphi, \theta)\big)\,n_i(\varphi, \theta)\,R^2\sin\varphi\,d\varphi\,d\theta = -F_k \qquad (k = 1, 2, 3),$$

    the inner and outer integrals being integrals of continuous functions over intervals for Lebesgue measure.

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Divergence of a vector field](../../../Probability/stochastic-calculus/fokker-planck-equation/divergence.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)
- [Partial derivative along a coordinate axis](../../../Analysis/real-functions/multivariable-calculus/partial-derivatives-and-symmetry-of-mixed-partia/partial-deriv.md): the derivatives in item 2.
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md): smoothness on $\mathbb R^3\setminus\{0\}$ in item 1.
- [Complex sine](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-sine.md): the sines in item 2, at real arguments.
- [Complex cosine](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-cosine.md): the cosines in item 2, at real arguments.
- [Lebesgue measure on the real line](../../../MeasureTheory/lebesgue-measure/lebesgue-measure-on-euclidean-spaces/lebesgue-measure-on-the-real-line/lebesgue-measure.md)
- [Bochner integral](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/lebesgue-integral/integral.md): the integrals over intervals in item 2.

## Proof depends on

- [Product rule for partial derivatives](../../../Probability/stochastic-calculus/fokker-planck-equation/pderiv-mul.md): item 1, differentiating $u$ and $p$.
- [The function 1/|x| is harmonic on ℝ³ away from the origin](../../../Analysis/potential-theory/fundamental-solutions-of-the-laplacian/laplacian-inv-norm-eq-zero.md): item 1, the Laplacian of the term $F/r$.
- [Chain rule for Jacobian matrices](../../../Analysis/real-functions/multivariable-calculus/jacobian-matrix/jacobian-matrix-comp.md): item 1, derivatives of functions of $r$.
- [Fréchet derivative of the norm at a nonzero point](../../../Analysis/hilbert-spaces/derivatives-of-the-norm/has-fderiv-at-norm.md): the derivative $h \mapsto x\cdot h/|x|$ of $r = |x|$ away from $0$, in items 1 and 2.
- [The complex exponential is holomorphic and equal to its own derivative](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-exponential-derivative.md): item 2, derivatives of sines and cosines.
- [Addition law for the complex exponential](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/addition-law-for-the-complex-exponential.md): item 2, products of sines and cosines.
- [Integral of a derivative on an ordered interval](../../../Analysis/real-functions/integration/integral-of-a-derivative-on-an-ordered-interval.md): item 2, the one-variable integrals in $\varphi$ and $\theta$.
- [Smoothness of fixed-interval integrals](../../../MeasureTheory/integration/differentiation-under-the-integral-sign/smoothness-of-fixed-interval-integrals.md): at order zero, the inner integral of item 2 is continuous in $\theta$, so the outer integrand is continuous.

## Remarks

The source's claims beyond the statement above. Tong calls $G$ the Stokeslet and the pair $(u, p)$ the Green's function of the Stokes equations, the solution of $\mu\nabla^2u - \nabla P = -a\,\delta^3(x)$ with $\nabla\cdot u = 0$ for a constant vector $a$, his Eqs. (3.23)–(3.24); he verifies the equation away from the origin and fixes the strength of the point source by the flux through a sphere centred at the origin, which he evaluates using rotational symmetry and a trace rather than coordinates (Section 3.4.1, pp. 78–80). With $F = a$, the iterated integral of item 2 is that flux written in spherical coordinates ([Unsigned area on one patch and across charts](../../../Geometry/differential-geometry/curves-and-surfaces/surfaces-and-hypersurfaces/smooth-embedded-surface-patches/unsigned-area.md), [Product integral as an iterated integral](../../../MeasureTheory/integration/iterated-integrals/product-integral-as-an-iterated-integral.md)); the closed half great circle the chart omits has zero area, its preimage in a second chart being a rectangle with one side a single point ([Outer measure of a Cartesian rectangle](../../../MeasureTheory/integration/iterated-integrals/rectangle-product-measure.md), [Lebesgue measure of a closed interval](../../../MeasureTheory/lebesgue-measure/lebesgue-measure-on-euclidean-spaces/lebesgue-measure-on-the-real-line/closed-interval.md)). Differentiating the Stokeslet gives more singular solutions that decay faster; in particular the dipole velocity $(\Delta G)a$, with zero pressure, solves the Stokes equations outside $0$, and the flow of [Stokes flow past a sphere](../stokes-settling-velocity/stokes-flow-past-a-sphere.md) is a uniform stream plus a Stokeslet and a dipole placed at the centre (pp. 80–81). Lamb finds the pressure of a slow motion under a force density from a Poisson equation whose source is the divergence of the force, lets the force shrink to a single point, and solves the same problem inside a fixed sphere $r = b$, the formulas above being the limit $b \to \infty$ (Art. 340, Eqs. (3)–(15), pp. 605–606); taking the force to be $-6\pi\mu Ua$ along the stream, he finds that this point-force velocity, which tends to zero at infinity, agrees for large $r/a$ with the disturbance in his solution for a stream of speed $U$ past a fixed sphere of radius $a$, that is, with that solution's velocity minus the uniform stream (Art. 340, p. 606, and Art. 337, p. 597).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 340, the equations of slow motion under a force (1)–(2), the concentrated force (7) and the point-force solution (8) and (15), pp. 605–606; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.1, "Flow Around a Sphere", the Green's function (3.23)–(3.24) and its proof, with (3.25) and the flux integral over a sphere, pp. 78–80; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
