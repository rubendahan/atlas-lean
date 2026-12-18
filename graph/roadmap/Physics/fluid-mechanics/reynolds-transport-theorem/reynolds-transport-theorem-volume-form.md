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
- [Partial derivative on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/pderiv.md)
- [Gradient of a function on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/grad.md)

## Proof depends on

- [Euler's identity for the Jacobian of a flow](euler-s-identity-for-the-flow-jacobian.md): the time derivative of the Jacobian $J(t, a)$ of the same particle paths, used in the last step below.
- [The differential of a nonlinear ODE with respect to its initial data](../../../Analysis/ordinary-differential-equations/dependence-on-initial-data/first-variation-of-a-nonautonomous-banach-ode.md): $X$ is continuously differentiable on $I \times U_0$, and $D_a X(\cdot, a)$ solves the variational equation along the path through $a$.
- [Picard–Lindelöf theorem with an explicit existence interval](../../../Analysis/ordinary-differential-equations/picard-iteration/picard-lindelof-theorem.md): uniqueness of solutions. If $X(t, a) = X(t, b)$, the two particle paths solve the same equation with the same value at time $t$, so they agree on all of $I$ (the set of times where they agree is closed, and open by local uniqueness), and $a = X(t_0, a) = X(t_0, b) = b$. Hence $a \mapsto X(t, a)$ is injective.
- [Liouville's formula for the principal matrix solution](../../../Analysis/ordinary-differential-equations/linear-systems-and-fundamental-matrices/fundamental-matrix-liouville-det.md), with [global existence and uniqueness for homogeneous linear ODEs](../../../Analysis/ordinary-differential-equations/linear-systems-and-fundamental-matrices/exists-unique-has-deriv-at-eq-continuous.md): fix $a$ and $t$, let $K$ be the closed interval between $t_0$ and $t$, and extend $A(s) = D_x v\big(X(s, a), s\big)$ from $K$ to a continuous function on $\mathbb R$, constant on each side of $K$. The principal matrix solution of $Y' = A Y$, $Y(t_0) = I$, exists on $\mathbb R$ and agrees with $D_a X(\cdot, a)$ on $K$ by uniqueness, so Liouville's formula gives $\det D_a X(t, a) = \exp\big(\int_{t_0}^{t} \operatorname{tr} A(s)\, ds\big) > 0$.
- [Change of variables on an injective differentiable image](../../../Analysis/real-functions/multivariable-calculus/change-of-variables-on-an-injective-differentiable-image.md), to write $F(t) = \int_{\Omega_0} f\big(X(t, a), t\big)\, J(t, a)\, da$ with $J(t, a) = \det D_a X(t, a) > 0$.
- [Parameter derivative of an integral under a dominated derivative](../../../MeasureTheory/integration/differentiation-under-the-integral-sign/parameter-derivative-of-an-integral-under-a-dominated-derivative.md), to differentiate that integral in $t$: if $\Omega_0$ is empty both sides vanish; otherwise, by Euler's identity, the time derivative of the integrand is $\big(\partial_t f + v \cdot \nabla f + f\, \nabla \cdot v\big)\big(X(t, a), t\big)\, J(t, a)$, which is continuous on $I \times U_0$, so for $\varepsilon > 0$ small the supremum of its absolute value over $[t - \varepsilon, t + \varepsilon] \times \overline{\Omega_0}$, a compact subset of $I \times U_0$, is a finite constant that dominates it and is integrable on the bounded set $\Omega_0$.
- [Product rule for partial derivatives](../../../Probability/stochastic-calculus/fokker-planck-equation/pderiv-mul.md): $\nabla \cdot (f v) = v \cdot \nabla f + f\, \nabla \cdot v$, which turns the integrand $Df/Dt + f\, \nabla \cdot v$ obtained above into $\partial f / \partial t + \nabla \cdot (f v)$; with [divergence is the trace of the Jacobian](../../../ComputerScience/machine-learning/diffusion-and-flow-generative-models/divergence-eq-trace-jacobian.md), since the linked definition of divergence is the trace of the derivative and the product rule applies to the sum of partial derivatives $\sum_i \partial_i (f v_i)$.

## Sources

- Mathematical Institute, University of Oxford, *Part A Fluid Dynamics & Waves*, lecture notes, Chapter 1, "Equations of motion", draft date 29 January 2024, [§1.2.7, "Reynolds' transport theorem", equations (1.22)–(1.25), p. 1–8](https://courses.maths.ox.ac.uk/pluginfile.php/117218/mod_resource/content/1/fluids1.pdf), for a volume convected by the fluid and $f$ continuously differentiable in all its arguments, with the material derivative (1.8) of §1.2.4, p. 1–3. The notes assume that every dependent variable is continuously differentiable (§1.2.1, p. 1–1) and cite the condition (1.1), $0 < J < \infty$, on the Jacobian of the map from initial to current positions (§1.2.2, p. 1–2); here the injectivity of that map comes instead from the uniqueness of particle paths.
- Mathematical Institute, University of Oxford, *B5.4 Waves and Compressible Flow*, lecture notes, Hilary Term 2026, [§1.2, equation (1.1), p. 1, and its proof in §1.3, equations (1.11)–(1.20), pp. 3–4](https://courses.maths.ox.ac.uk/pluginfile.php/117965/mod_resource/content/5/wcf.pdf).
- F. Paulin, *Topologie, analyse et calcul différentiel*, lecture notes, École normale supérieure, preliminary version, 2008–2009, [§7.5, pp. 256–257, Théorème 7.21 (1) and (3)](https://www.imo.universite-paris-saclay.fr/~frederic.paulin/notescours/cours_analyseI.pdf#page=256), with the remark on p. 256 that a field with a continuous derivative in the state variable is semi-Lipschitz, for the uniqueness of solutions and the continuous differentiability, in the initial point, of the map taking positions at time $t_0$ to positions at time $t$ (a $C^1$ diffeomorphism onto its image, whose inverse is the map back from time $t$ to time $t_0$).
