# Reynolds transport theorem for a region carried by a flow

The rate of change of the integral of a quantity over a region that moves with a flow equals the integral, over the current region, of the local rate of change of the quantity plus the divergence of its flux.

Let $U \subseteq \mathbb R^3$ be open, $I \subseteq \mathbb R$ an open interval, $t_0 \in I$, and $v : U \times I \to \mathbb R^3$ a continuously differentiable velocity field. Let $U_0 \subseteq U$ be open, and suppose that for every $a \in U_0$ the particle path through $a$, the solution $t \mapsto X(t, a)$ of $\partial_t X(t, a) = v\big(X(t, a), t\big)$ with $X(t_0, a) = a$, is defined for every $t \in I$ and takes its values in $U$. Let $\Omega_0$ be a bounded open set whose closure lies in $U_0$, and for $t \in I$ let

$$\Omega(t) = \{X(t, a) : a \in \Omega_0\}$$

be the region occupied at time $t$ by the particles that occupy $\Omega_0$ at time $t_0$; when $v$ is the velocity of a fluid, $\Omega(t)$ is a material volume. Let $f : U \times I \to \mathbb R$ be continuously differentiable. Then the function

$$F(t) = \int_{\Omega(t)} f(x, t)\, dx,$$

an integral with respect to Lebesgue measure on $\mathbb R^3$, is differentiable on $I$, and for every $t \in I$

$$F'(t) = \int_{\Omega(t)} \Big(\frac{\partial f}{\partial t} + \nabla \cdot (f v)\Big)(x, t)\, dx = \int_{\Omega(t)} \Big(\frac{Df}{Dt} + f\, \nabla \cdot v\Big)(x, t)\, dx.$$

Here $\nabla \cdot (f v)$ and $\nabla \cdot v$ are divergences in the space variables at fixed time, and $Df/Dt = \partial f / \partial t + v \cdot \nabla f$ is the material derivative, where $\nabla f$ is the gradient of $f$ in the space variables.

## Depends on

- [Fréchet derivative at a point](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/derivative-at-a-point.md)
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md)
- [Bochner integral](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/lebesgue-integral/integral.md)
- [Divergence](../../../Analysis/partial-differential-equations/singularity-formation-for-the-euler-equations/div.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)

## Proof depends on

- [Euler's identity for the Jacobian of a flow](euler-s-identity-for-the-flow-jacobian.md)
- [The differential of a nonlinear ODE with respect to its initial data](../../../Analysis/ordinary-differential-equations/dependence-on-initial-data/first-variation-of-a-nonautonomous-banach-ode.md): the particle paths are unique, so $a \mapsto X(t, a)$ is injective, and $X$ is continuously differentiable.
- [Liouville's formula for the principal matrix solution](../../../Analysis/ordinary-differential-equations/linear-systems-and-fundamental-matrices/fundamental-matrix-liouville-det.md), applied to the variational equation along each particle path: the Jacobian determinant of $a \mapsto X(t, a)$ is positive.
- [Change of variables on an injective differentiable image](../../../Analysis/real-functions/multivariable-calculus/change-of-variables-on-an-injective-differentiable-image.md), to write $F(t)$ as an integral over the fixed set $\Omega_0$.
- [Parameter derivative of an integral under a dominated derivative](../../../MeasureTheory/integration/differentiation-under-the-integral-sign/parameter-derivative-of-an-integral-under-a-dominated-derivative.md), to differentiate that integral in $t$.

## Sources

- Mathematical Institute, University of Oxford, *Part A Fluid Dynamics & Waves*, lecture notes, Chapter 1, "Equations of motion", draft date 29 January 2024, [§1.2.7, "Reynolds' transport theorem", equations (1.22)–(1.25), p. 1–8](https://courses.maths.ox.ac.uk/pluginfile.php/117218/mod_resource/content/1/fluids1.pdf), for a volume convected by the fluid and $f$ continuously differentiable in all its arguments, with the material derivative (1.8) of §1.2.4, p. 1–3.
- Mathematical Institute, University of Oxford, *B5.4 Waves and Compressible Flow*, lecture notes, Hilary Term 2026, [§1.2, equation (1.1), p. 1, and its proof in §1.3, equations (1.11)–(1.20), pp. 3–4](https://courses.maths.ox.ac.uk/pluginfile.php/117965/mod_resource/content/5/wcf.pdf).
