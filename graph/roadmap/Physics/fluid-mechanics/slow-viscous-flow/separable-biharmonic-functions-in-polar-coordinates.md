# Separable biharmonic functions in polar coordinates

A function of the form $r^\lambda f(\theta)$ in plane polar coordinates is biharmonic exactly when $f$ solves a fourth-order linear equation with constant coefficients, whose solutions are combinations of $\cos$ and $\sin$ of $\lambda\theta$ and of $(\lambda - 2)\theta$ when $\lambda \notin \{0, 1, 2\}$.

Let $\lambda \in \mathbb C$, let $I = (\theta_1, \theta_2)$ be an open interval with $0 < \theta_2 - \theta_1 \le 2\pi$, and write $S_I = \{(r\cos\theta, r\sin\theta) : r > 0,\ \theta \in I\}$, on which $(r, \theta) \in (0, \infty) \times I$ are coordinates. For $f \in C^4(I;\mathbb C)$ let $\Psi$ be the function on $S_I$ with

$$\Psi(r\cos\theta, r\sin\theta) = r^\lambda f(\theta), \qquad r^\lambda = e^{\lambda\ln r} .$$

Then $\Psi \in C^4(S_I;\mathbb C)$ and, with the Laplacian $\Delta = \partial^2/\partial x^2 + \partial^2/\partial y^2$ applied to real and imaginary parts,

$$\Delta^2\Psi(r\cos\theta, r\sin\theta) = r^{\lambda - 4}\left(\frac{d^2}{d\theta^2} + \lambda^2\right)\left(\frac{d^2}{d\theta^2} + (\lambda - 2)^2\right)f(\theta) \qquad (r > 0,\ \theta \in I).$$

Hence $\Delta^2\Psi = 0$ on $S_I$ if and only if $f$ solves $\left(\frac{d^2}{d\theta^2} + \lambda^2\right)\left(\frac{d^2}{d\theta^2} + (\lambda - 2)^2\right)f = 0$ on $I$. If $\lambda \notin \{0, 1, 2\}$, the solutions $f \in C^4(I;\mathbb C)$ of this equation are exactly the functions

$$f(\theta) = A\sin(\lambda\theta) + B\cos(\lambda\theta) + C\sin((\lambda - 2)\theta) + D\cos((\lambda - 2)\theta) \qquad (A, B, C, D \in \mathbb C).$$

Products of a function of $x$ and a function of $y$ are treated in [All real separated products solving the planar biharmonic equation](../../../Analysis/partial-differential-equations/elliptic-rigidity-extrema-and-inverse-problems/separated-products-for-the-planar-biharmonic-equation.md).

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Complex sine](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-sine.md)
- [Complex cosine](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-cosine.md)
- [Complex exponential in real coordinates](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-exponential-in-real-coordinates.md)
- [Real logarithm](../../../Analysis/special-functions/elementary-transcendental-functions/real-logarithm/log.md)
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md): the classes $C^4(I)$ and $C^4(S_I)$.

## Proof depends on

- [The planar Laplacian in polar coordinates](../../../Analysis/potential-theory/poisson-integral-formula-on-a-disc/fourier-separation/planar-laplacian-in-polar-coordinates.md): the Laplacian of $r^\lambda f(\theta)$, applied twice, to real and imaginary parts.
- [Inverse function theorem](../../../Analysis/calculus-in-normed-spaces/inverse-function-theorem.md): the polar map $(r, \theta) \mapsto (r\cos\theta, r\sin\theta)$ is injective on $(0, \infty)\times I$ with Jacobian determinant $r > 0$, so its inverse is smooth and $\Psi$ is $C^4$ in Cartesian coordinates.
- [Composition of continuously differentiable maps on sets](../../../Analysis/calculus-in-normed-spaces/smooth-maps/composition-on-sets.md): $\Psi$, the composition of $r^\lambda f(\theta)$ with the smooth inverse of the polar map, is $C^4$ on $S_I$.
- [The complex exponential is holomorphic and equal to its own derivative](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-exponential-derivative.md): derivatives of $r^\lambda$ and of the sines and cosines.
- [Chain rule for Jacobian matrices](../../../Analysis/real-functions/multivariable-calculus/jacobian-matrix/jacobian-matrix-comp.md): the same derivatives.
- [The principal logarithm is holomorphic on the slit plane with derivative 1/z](../../../Analysis/special-functions/elementary-transcendental-functions/principal-logarithm-holomorphic.md): on the positive real axis the principal logarithm is the real logarithm, with derivative $1/r$, for the radial derivative of $r^\lambda = e^{\lambda\ln r}$.
- [Variation of constants on a compact interval](../../../Analysis/ordinary-differential-equations/variation-of-constants-on-a-compact-interval.md): the solutions of the equation for $f$ on $I$ form a four-dimensional space.
- [A unit determinant tests whether a family is a basis](../../../LinearAlgebra/eigenvalues-and-canonical-forms/smith-normal-form/basis-test-by-a-unit-determinant.md): a linear relation among the four listed functions on $I$, differentiated three times at a point of $I$, gives a relation among the columns of their matrix of values and first three derivatives there, whose determinant is nonzero when $\lambda \notin \{0, 1, 2\}$, so the functions are independent.
- [Fréchet derivative of a sum](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/fr-chet-differentiability/sum.md): the derivative of a linear combination is the linear combination of the derivatives.
- [Derivative of a product of functions with values in a normed algebra](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/derivative-of-a-product-in-a-normed-algebra.md): differentiating the constant multiples in the linear relation.
- [A polynomial over an integral domain has at most as many roots as its degree](../../../Algebra/zeros-of-polynomials/card-roots-le-degree.md): that determinant reduces to a Vandermonde determinant in the four distinct exponents $\pm i\lambda$, $\pm i(\lambda - 2)$, which is nonzero.
- [Modulus of the complex exponential](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/modulus-of-the-complex-exponential.md): the exponentials at the chosen point are nonzero, so the diagonal factor of that matrix is invertible.

## Remarks

The source's claims beyond the statement above. Tong looks for solutions of this form because the biharmonic operator in polar coordinates suggests scale-invariant separable solutions, and uses them as stream functions of Stokes flows in a corner (Section 3.4.3, p. 85), as in [Eigenvalue equation for Stokes flow in a corner](eigenvalue-equation-for-stokes-flow-in-a-corner.md).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.3, "Eddies in the Corner", the biharmonic operator in polar coordinates, the ansatz $\Psi = r^\lambda f(\theta)$, the resulting equation for $f$ and its solution, p. 85; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
