# Von Kármán–Howarth equation

In homogeneous isotropic turbulence of an incompressible fluid, the evolution equation of the two-point velocity correlation, contracted along the separation, becomes one equation that ties the time derivative of the longitudinal second-order structure function to the longitudinal third-order structure function, the longitudinal forcing correlation and viscous diffusion.

Let $\nu > 0$, let $\epsilon_{ij} : \mathbb R^3 \to \mathbb R$ ($i, j = 1, 2, 3$) be functions, let $J \subseteq \mathbb R$ be an open interval of times, and for each $t \in J$ let $u(\cdot, t)$ be a homogeneous and isotropic random velocity field in the sense of [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md), with two-point correlation $C_{ij}(\mathbf r; t)$, triple correlation $C_{ij,k}(\mathbf r; t)$, kinetic energy per unit mass $E(t)$, longitudinal structure function $S_{LL}(r; t)$ and longitudinal third-order structure function $S_{LLL}(r; t)$ (functions of $r = |\mathbf r|$ by [Isotropic form of the two-point velocity correlation](isotropic-form-of-the-two-point-velocity-correlation.md) and, under hypotheses 1 and 2, [Isotropic form of the triple velocity correlation](isotropic-form-of-the-triple-velocity-correlation.md)). Suppose that:

1. (regularity) $C_{ij}(\mathbf r; \cdot)$ is continuously differentiable on $J$ for every $\mathbf r \in \mathbb R^3$; for every $t \in J$, $C_{ij}(\cdot\,; t)$ is twice continuously differentiable on $\mathbb R^3 \setminus \{0\}$, and $C_{ij,k}(\cdot\,; t)$ is continuously differentiable on $\mathbb R^3 \setminus \{0\}$ and bounded on $\{\mathbf r : 0 < |\mathbf r| < \delta\}$ for some $\delta > 0$;
2. (incompressibility) for every $t \in J$ and all $i, j$, the vector fields $\mathbf r \mapsto (C_{1j}, C_{2j}, C_{3j})(\mathbf r; t)$ and $\mathbf r \mapsto (C_{ij,1}, C_{ij,2}, C_{ij,3})(\mathbf r; t)$ have zero [divergence](../../../Analysis/partial-differential-equations/singularity-formation-for-the-euler-equations/div.md) on $\mathbb R^3 \setminus \{0\}$, which is the form $\nabla\cdot u = 0$ takes for the correlations when the derivatives may be taken inside the average;
3. (the correlation equation) for every $t \in J$ and every $\mathbf r \neq 0$, with derivatives in $\mathbf r$, summation over $k$, and $\nabla^2 C_{ij} = \sum_k \partial^2 C_{ij}/\partial r_k^2$ the [Laplacian](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian.md) of each component $C_{ij}(\cdot\,; t)$ on $\mathbb R^3$,

    $$\frac{\partial C_{ij}}{\partial t}(\mathbf r; t) = -\frac{\partial C_{ik,j}}{\partial r_k}(\mathbf r; t) - \frac{\partial C_{jk,i}}{\partial r_k}(\mathbf r; t) + \epsilon_{ij}(\mathbf r) + 2\nu\,\nabla^2 C_{ij}(\mathbf r; t).$$

Then for every $t \in J$ and every $\mathbf r \neq 0$, with $r = |\mathbf r|$, $\hat{\mathbf r} = \mathbf r/r$ and $\epsilon_{LL}(\mathbf r) = \hat r_i\hat r_j\,\epsilon_{ij}(\mathbf r)$,

$$\frac{\partial S_{LL}}{\partial t} = \frac43\,\frac{dE}{dt} - 2\epsilon_{LL}(\mathbf r) + \frac{2\nu}{r^4}\frac{\partial}{\partial r}\Big(r^4\,\frac{\partial S_{LL}}{\partial r}\Big) - \frac{1}{3r^4}\frac{\partial}{\partial r}\big(r^4 S_{LLL}\big),$$

where $S_{LL}$, $S_{LLL}$ and their derivatives are evaluated at $(r; t)$ and $E$ at $t$.

## Depends on

- [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md)
- [Isotropic form of the two-point velocity correlation](isotropic-form-of-the-two-point-velocity-correlation.md)
- [Isotropic form of the triple velocity correlation](isotropic-form-of-the-triple-velocity-correlation.md)
- [Divergence](../../../Analysis/partial-differential-equations/singularity-formation-for-the-euler-equations/div.md)
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md)
- [Laplace–Beltrami operator](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/spectral-geometry/laplace-beltrami-operator/laplacian.md)

## Proof depends on

- [Von Kármán relation between the longitudinal and transverse correlations](von-karman-relation.md)
- [Derivative of a product of functions with values in a normed algebra](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/derivative-of-a-product-in-a-normed-algebra.md)
- [Fréchet derivative of a composition](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/fr-chet-differentiability/composition.md)
- [Composition of continuously differentiable maps on sets](../../../Analysis/calculus-in-normed-spaces/smooth-maps/composition-on-sets.md)
- [Fréchet derivative of the norm at a nonzero point](../../../Analysis/hilbert-spaces/derivatives-of-the-norm/has-fderiv-at-norm.md)
- [Derivatives and integrals of power laws](../../../Analysis/real-functions/integration/elementary-derivatives-and-integrals/has-deriv-at-and-integral-power-law.md)

## Remarks

The source's claims beyond the statement above. The source obtains the correlation equation of hypothesis 3 from the Navier–Stokes equation (6.23) with a driving force $f$, for a fluid of density $\rho$: averaging commutes with the time and space derivatives, which with $\nabla\cdot u = 0$ gives the evolution equation (6.24) of the correlation (Section 6.3.1, p. 233); the pressure terms drop out because [the pressure–velocity correlation vanishes](pressure-velocity-correlation-vanishes.md) (p. 234); and, for a force that is Gaussian white noise in time, $\langle f_i(\mathbf x_1, t_1)f_j(\mathbf x_2, t_2)\rangle = \delta(t_1 - t_2)\,\rho^2\epsilon_{ij}(\mathbf r)$ with $\epsilon_{ij}$ symmetric and even, the two force–velocity terms add up to $\epsilon_{ij}(\mathbf r)$ (Claim (6.26), pp. 234–235). In that calculation the source takes the velocity and pressure at earlier times to be uncorrelated with the force at a later time, which it attributes to the force being white noise (p. 235), and it counts the delta function at the endpoint of the time integral as one half. This gives (6.29), p. 236, which the odd parity (6.30) of the triple correlation puts in the form of hypothesis 3 (Section 6.3.3, p. 238). In that model the trace at zero separation is $\epsilon_{ii}(0) = 2\epsilon$, where $\epsilon = \langle f\cdot u\rangle/\rho$ is the work done by the force per unit mass and time (6.27); the source also gives $\epsilon_{ij}$ the rotationally isotropic form of (6.17) for $\mathbf r \neq 0$, $\epsilon_{ij}(\mathbf r) = \epsilon_{TT}(r)(\delta_{ij} - \hat r_i\hat r_j) + \epsilon_{LL}(r)\hat r_i\hat r_j$ (p. 235), and takes it to be isotropic at zero separation too, so that $\epsilon_{ij}(0) = \epsilon_{LL}(0)\,\delta_{ij}$ is a multiple of the identity and its trace gives $\epsilon_{LL}(0) = \frac23\epsilon$ ((6.28), p. 236). That the equation for the two-point function brings in the three-point function, and the equation for the three-point function the four-point function, is the closure problem met for the Reynolds stress (p. 234). In its setting of a forced Navier–Stokes flow, the source says that as $r \to 0$ the equation reduces to the balance of energy (Section 6.3.3, p. 240). With the time derivatives dropped, the longitudinal forcing term replaced by its value $\frac23\epsilon$ at zero separation, and the constant of integration fixed by the values of the structure functions at zero separation, the equation gives [Kolmogorov's four-fifths law](kolmogorov-four-fifths-law.md), whose page states these conditions (Section 6.3.4, p. 240).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 6.3, "Velocity Correlations", the incompressibility condition on the two-point correlation, p. 232; Section 6.3.1, "Navier-Stokes for Correlation Functions", the equation (6.23), the evolution of the correlation (6.24), the pressure claim, the white-noise force (6.25)–(6.28) and the equation (6.29), pp. 233–236; Section 6.3.2, the incompressibility condition on the triple correlation, p. 237; Section 6.3.3, "The von Kármán-Howarth Equation", the correlation equation in terms of $C_{ik,j}$ and $C_{jk,i}$, (6.36), (6.37) and the computation that follows, pp. 238–239, and the von Kármán–Howarth equation (6.38), p. 240; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
