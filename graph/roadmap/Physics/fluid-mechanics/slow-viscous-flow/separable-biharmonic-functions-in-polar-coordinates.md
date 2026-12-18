# Separable biharmonic functions in polar coordinates

A function of the form $r^\lambda f(\theta)$ in plane polar coordinates is biharmonic exactly when $f$ solves a fourth-order linear equation with constant coefficients, whose solutions are combinations of $\cos$ and $\sin$ of $\lambda\theta$ and of $(\lambda - 2)\theta$ when $\lambda \notin \{0, 1, 2\}$.

Let $\lambda \in \mathbb C$, let $I \subseteq \mathbb R$ be an open interval of length at most $2\pi$, and write $S_I = \{(r\cos\theta, r\sin\theta) : r > 0,\ \theta \in I\}$, on which $(r, \theta) \in (0, \infty) \times I$ are coordinates. For $f \in C^4(I;\mathbb C)$ let $\Psi$ be the function on $S_I$ with

$$\Psi(r\cos\theta, r\sin\theta) = r^\lambda f(\theta), \qquad r^\lambda = e^{\lambda\ln r} .$$

Then $\Psi \in C^4(S_I;\mathbb C)$ and, with the Laplacian $\Delta = \partial^2/\partial x^2 + \partial^2/\partial y^2$ applied to real and imaginary parts,

$$\Delta^2\Psi(r\cos\theta, r\sin\theta) = r^{\lambda - 4}\left(\frac{d^2}{d\theta^2} + \lambda^2\right)\left(\frac{d^2}{d\theta^2} + (\lambda - 2)^2\right)f(\theta) \qquad (r > 0,\ \theta \in I).$$

Hence $\Delta^2\Psi = 0$ on $S_I$ if and only if $f$ solves $\left(\frac{d^2}{d\theta^2} + \lambda^2\right)\left(\frac{d^2}{d\theta^2} + (\lambda - 2)^2\right)f = 0$ on $I$. If $\lambda \notin \{0, 1, 2\}$, the solutions $f \in C^4(I;\mathbb C)$ of this equation are exactly the functions

$$f(\theta) = A\sin\lambda\theta + B\cos\lambda\theta + C\sin(\lambda - 2)\theta + D\cos(\lambda - 2)\theta \qquad (A, B, C, D \in \mathbb C).$$

Products of a function of $x$ and a function of $y$ are treated in [All real separated products solving the planar biharmonic equation](../../../Analysis/partial-differential-equations/elliptic-rigidity-extrema-and-inverse-problems/separated-products-for-the-planar-biharmonic-equation.md).

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Complex sine](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-sine.md)
- [Complex cosine](../../../Analysis/special-functions/elementary-transcendental-functions/real-and-complex-exponential-functions/complex-cosine.md)

## Proof depends on

- [The planar Laplacian in polar coordinates](../../../Analysis/potential-theory/poisson-integral-formula-on-a-disc/fourier-separation/planar-laplacian-in-polar-coordinates.md)
- [Global existence and uniqueness for homogeneous linear ODEs](../../../Analysis/ordinary-differential-equations/linear-systems-and-fundamental-matrices/exists-unique-has-deriv-at-eq-continuous.md)

## Remarks

The source's claims beyond the statement above. Tong looks for solutions of this form because the biharmonic operator in polar coordinates suggests scale-invariant separable solutions, and uses them as stream functions of Stokes flows in a corner (Section 3.4.3, p. 85), as in [Eigenvalue equation for Stokes flow in a corner](eigenvalue-equation-for-stokes-flow-in-a-corner.md).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.3, "Eddies in the Corner", the biharmonic operator in polar coordinates, the ansatz $\Psi = r^\lambda f(\theta)$, the resulting equation for $f$ and its solution, p. 85; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
