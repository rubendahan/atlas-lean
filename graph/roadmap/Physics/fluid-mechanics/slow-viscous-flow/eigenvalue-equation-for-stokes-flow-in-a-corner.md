# Eigenvalue equation for Stokes flow in a corner

The stream function of a planar Stokes flow with no body force is biharmonic ([The pressure and vorticity of a Stokes flow are harmonic](pressure-and-vorticity-of-a-stokes-flow-are-harmonic.md)). In a corner between two rigid walls, for an exponent $\lambda$ other than $0$ and $1$, there are coefficients $B$ and $D$, not both zero, for which the stream function $r^\lambda(B\cos(\lambda\theta) + D\cos((\lambda - 2)\theta))$, even about the bisector, satisfies no-slip on both walls exactly when $\lambda$ solves a transcendental equation. For a right angle the source uses a complex root of it to describe eddies near the vertex.

Let $0 < \alpha < \pi$, write $S_\alpha = \{(r\cos\theta, r\sin\theta) : r > 0,\ -\alpha < \theta < \alpha\}$ for the corner of opening angle $2\alpha$ with walls $\theta = \pm\alpha$, and let $\lambda \in \mathbb C$ with $\lambda \neq 0$ and $\lambda \neq 1$. For $B, D \in \mathbb C$ let $\Psi_{B,D}$ be the function on $\overline{S_\alpha}\setminus\{0\}$ given in the polar coordinates $r > 0$, $-\alpha \le \theta \le \alpha$ by

$$\Psi_{B,D}(r, \theta) = r^\lambda\big(B\cos(\lambda\theta) + D\cos((\lambda - 2)\theta)\big), \qquad r^\lambda = e^{\lambda\ln r},$$

and give a stream function $\Psi$ the velocity field $u = \nabla\times(\Psi e_z)$, where $e_z$ is the unit vector normal to the plane and $\Psi$ is extended to the points $(x, y, z)$ of $\mathbb R^3$ with $(x, y)$ in its domain independently of $z$, the curl being taken of the real and imaginary parts; its polar components are

$$u_r = \frac{1}{r}\frac{\partial\Psi}{\partial\theta}, \qquad u_\theta = -\frac{\partial\Psi}{\partial r} .$$

The same formula defines $\Psi_{B,D}$ on the wider open sector $|\theta| < \pi$, which contains $\overline{S_\alpha}\setminus\{0\}$, and the velocity on the walls is the velocity of that function there. Each $\Psi_{B,D}$ is even in $\theta$ and biharmonic on $S_\alpha$. The following are equivalent:

1. there are $B, D \in \mathbb C$, not both zero, such that the velocity field of $\Psi_{B,D}$ vanishes on both walls $\theta = \pm\alpha$, for every $r > 0$;
2. $\lambda$ satisfies

    $$\sin\big(2(\lambda - 1)\alpha\big) + (\lambda - 1)\sin 2\alpha = 0 .$$

For $B, D$ as in item 1, the real part $\operatorname{Re}\Psi_{B,D}$ is a real-valued biharmonic function on $S_\alpha$ whose velocity field vanishes on both walls.

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Euclidean curl](../rotational-fluid-motion/euclidean-curl.md)
- [Partial derivative along a coordinate axis](../../../Analysis/real-functions/multivariable-calculus/partial-derivatives-and-symmetry-of-mixed-partia/partial-deriv.md): the derivatives of the stream function in $r$ and $\theta$.
- [Complex sine](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-sine.md)
- [Complex cosine](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-cosine.md)
- [Complex exponential in real coordinates](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-exponential-in-real-coordinates.md)
- [Real logarithm](../../../Analysis/special-functions/elementary-transcendental-functions/real-logarithm/log.md)

## Proof depends on

- [Separable biharmonic functions in polar coordinates](separable-biharmonic-functions-in-polar-coordinates.md): each $\Psi_{B,D}$ is biharmonic.
- [Inverse function theorem](../../../Analysis/calculus-in-normed-spaces/inverse-function-theorem.md): the polar coordinates are smooth on the wider sector $|\theta| < \pi$, where the wall velocity is taken.
- [The complex exponential is holomorphic and equal to its own derivative](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-exponential-derivative.md): the derivatives of $\Psi_{B,D}$ in $r$ and $\theta$.
- [Chain rule for Jacobian matrices](../../../Analysis/real-functions/multivariable-calculus/jacobian-matrix/jacobian-matrix-comp.md): the derivatives of $\Psi_{B,D}$, composed of exponentials, the logarithm and cosines.
- [The principal logarithm is holomorphic on the slit plane with derivative 1/z](../../../Analysis/special-functions/elementary-transcendental-functions/principal-logarithm-holomorphic.md): on the positive real axis the principal logarithm is the real logarithm, with derivative $1/r$, for the radial derivative of $r^\lambda = e^{\lambda\ln r}$.
- [Addition law for the complex exponential](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/addition-law-for-the-complex-exponential.md): the product-to-sum formulas for the determinant of the wall conditions.
- [A unit determinant tests whether a family is a basis](../../../LinearAlgebra/eigenvalues-and-canonical-forms/smith-normal-form/basis-test-by-a-unit-determinant.md): the two wall conditions, a homogeneous linear system in $(B, D)$ over $\mathbb C$, have a solution other than $(0, 0)$ exactly when its determinant vanishes.

## Remarks

The source's claims beyond the statement above. Tong takes the stream function even because the fluid comes in along one wall and goes out along the other, which makes the radial velocity an odd function of $\theta$. He puts the equation in the form $\sin x/x = -\sin 2\alpha/(2\alpha)$ with $x = 2(\lambda - 1)\alpha$, his Eq. (3.30) (Section 3.4.3, pp. 85–86). Reading the graph of $\sin x/x$, whose lowest value he gives as roughly $-0.217$, near $x \approx 1.43\pi$, he finds real roots when the opening angle $2\alpha$ exceeds a critical value of roughly $146^\circ$ (about $0.813\pi$), and none when it is smaller. His plot for an angle of $160^\circ$ shows streamlines going round the corner with no eddy (pp. 86–87). Below the critical angle the roots are complex, and for a right angle he gives $\lambda \approx 3.74 + 1.12i$ as the first of an infinite sequence of them (p. 87). Writing this root as $\lambda_1 + i\lambda_2$ with $\lambda_2 > 0$, he keeps the real part of $r^\lambda f(\theta)$, which is $r^{\lambda_1}$ times a combination of $\cos(\lambda_2\ln r)$ and $\sin(\lambda_2\ln r)$, and reads the resulting changes of sign of the angular velocity near the vertex as an endless sequence of ever smaller eddies, the Moffatt eddies (pp. 87–88). For this flow he gives, from each eddy to the next one inwards, the size ratio $e^{-\pi/\lambda_2}$, the ratio of stream-function magnitudes $e^{-\lambda_1\pi/\lambda_2}$ and the speed ratio $e^{-(\lambda_1 - 1)\pi/\lambda_2}$; for the right angle, he says, speeds thus decrease from one eddy to the next one inwards by a factor of around $2000$. He adds that this rapid decay makes it hard to observe more than the first few eddies in experiments (pp. 88–89).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.3, "Eddies in the Corner", the stream function (3.29), the separable solutions, the no-slip conditions on the walls, Eq. (3.30) and the discussion of real and complex roots, pp. 85–89; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
- H. K. Moffatt, "Viscous and resistive eddies near a sharp corner", *Journal of Fluid Mechanics* 18 (1964), 1–18 (not read; unverified).
