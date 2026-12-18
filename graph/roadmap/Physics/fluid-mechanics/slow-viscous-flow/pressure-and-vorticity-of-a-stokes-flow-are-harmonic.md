# The pressure and vorticity of a Stokes flow are harmonic

In a steady Stokes flow with no body force the pressure and every component of the vorticity are harmonic, and every velocity component is biharmonic; in a planar Stokes flow with no body force the stream function is biharmonic.

Let $V \subseteq \mathbb R^3$ be open and $\mu > 0$, and let $u \in C^4(V;\mathbb R^3)$ and $p \in C^3(V)$ solve the steady Stokes equations

$$\mu\,\Delta u = \nabla p, \qquad \nabla\cdot u = 0 \qquad \text{in } V,$$

where the Laplacian $\Delta$ acts on each component of $u$. Write $\omega = \nabla\times u$ for the vorticity. Then, at every point of $V$:

1. $\Delta p = 0$;
2. $\Delta\omega = 0$, that is, each component of $\omega$ is harmonic;
3. $\Delta^2 u = \Delta(\Delta u) = 0$, that is, each component of $u$ is biharmonic.

For planar flows the same holds for the stream function:

4. Let $\Omega \subseteq \mathbb R^2$ be open, let $\psi \in C^4(\Omega)$ and $q \in C^2(\Omega)$ be real-valued, and put $u = (\partial\psi/\partial y,\ -\partial\psi/\partial x)$, a divergence-free planar velocity field with scalar vorticity $\partial u_2/\partial x - \partial u_1/\partial y = -\Delta\psi$. If $\mu\,\Delta u = \nabla q$ in $\Omega$, where $\Delta = \partial^2/\partial x^2 + \partial^2/\partial y^2$, then $\Delta^2\psi = 0$ in $\Omega$.

## Depends on

- [Laplacian on a vector space as a sum of second directional derivatives](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian-vector-space.md)
- [Divergence of a vector field](../../../Probability/stochastic-calculus/fokker-planck-equation/divergence.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)
- [Partial derivative along a coordinate axis](../../../Analysis/real-functions/multivariable-calculus/partial-derivatives-and-symmetry-of-mixed-partia/partial-deriv.md): the derivatives in item 4.
- [Euclidean curl](../rotational-fluid-motion/euclidean-curl.md)
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md): the classes $C^k(V)$ and $C^k(\Omega)$.

## Proof depends on

- [Symmetry of mixed partial derivatives (Clairaut's theorem)](../../../Analysis/real-functions/multivariable-calculus/partial-derivatives-and-symmetry-of-mixed-partia/iterated-partial-deriv-commute.md): taking the divergence, the curl and the Laplacian of the momentum equation.

## Remarks

The source's claims beyond the statement above. Tong reaches the Stokes equations from the Navier–Stokes equations at low Reynolds number by dropping the inertial term $Du/Dt$. Because no time derivative is left, he notes, the fluid reacts at once to the forces applied to it, and reversing those forces undoes the motion (Section 3.4, p. 77). He offers the biharmonic equation for the velocity as one possible route to solutions (p. 78). Lamb expands the harmonic pressure in solid spherical harmonics and builds from it his general solution of the equations of slow motion in spherical harmonics (Arts. 335–336, pp. 594–596).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4, "Stokes Flow", the Stokes equations (3.20), p. 77, and Eqs. (3.21)–(3.22), with the biharmonic equation for the velocity, p. 78; Section 3.4.3, "Eddies in the Corner", the stream function (3.29) and its biharmonic equation, p. 85; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 336, Eqs. (1)–(3), p. 595; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
