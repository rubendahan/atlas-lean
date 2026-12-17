# Von Kármán–Howarth equation

In homogeneous isotropic turbulence of a forced incompressible Navier–Stokes fluid, the longitudinal second-order structure function evolves by an equation that involves the longitudinal third-order structure function, the energy injected by the force at each separation and viscous diffusion.

Let $\rho > 0$ and $\nu > 0$, and let $J \subseteq \mathbb R$ be an open interval of times. Let $u(\mathbf x, t)$, $P(\mathbf x, t)$ and $f(\mathbf x, t)$, for $(\mathbf x, t) \in \mathbb R^3 \times J$, be random fields on one probability space with average $\langle\cdot\rangle$: the velocity, the pressure and the force per unit volume acting on an incompressible fluid of density $\rho$ and kinematic viscosity $\nu$. Suppose that almost surely $u$ is twice continuously differentiable in $\mathbf x$ and continuously differentiable in $t$, $P$ is continuously differentiable in $\mathbf x$, and

$$\frac{\partial u}{\partial t} = -(u\cdot\nabla)u - \frac1\rho\big(\nabla P - f\big) + \nu\nabla^2u, \qquad \nabla\cdot u = 0 .$$

Suppose further that, for every $t \in J$, with $\mathbf r = \mathbf x_1 - \mathbf x_2$:

1. $u(\cdot, t)$ is a homogeneous and isotropic random velocity field in the sense of [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md), with two-point correlation $C_{ij}(\mathbf r; t)$, triple correlation $C_{ij,k}(\mathbf r; t)$, kinetic energy per unit mass $E(t)$, longitudinal structure function $S_{LL}(r; t)$ and longitudinal third-order structure function $S_{LLL}(r; t)$; $C_{ij}(\mathbf r; \cdot)$ is continuously differentiable on $J$ for every $\mathbf r \in \mathbb R^3$, $C_{ij}(\cdot\,; t)$ is twice continuously differentiable on $\mathbb R^3 \setminus \{0\}$, and $C_{ij,k}(\cdot\,; t)$ is continuously differentiable on $\mathbb R^3 \setminus \{0\}$ and bounded on $\{\mathbf r : 0 < |\mathbf r| < \delta\}$ for some $\delta > 0$;
2. the pressure–velocity correlation $\langle u_i(\mathbf x_1, t)\,P(\mathbf x_2, t)\rangle$ is finite, depends only on $\mathbf r$ (and $t$), say $B_i(\mathbf r; t)$, satisfies $B(R\mathbf r; t) = R\,B(\mathbf r; t)$ for every $R \in O(3)$, is continuously differentiable in $\mathbf r$ on $\mathbb R^3 \setminus \{0\}$, and is bounded on $\{\mathbf r : 0 < |\mathbf r| < \delta\}$ for some $\delta > 0$;
3. the force–velocity correlation

    $$\epsilon_{ij}(\mathbf r; t) = \frac1\rho\Big(\big\langle f_i(\mathbf x_1, t)\,u_j(\mathbf x_2, t)\big\rangle + \big\langle u_i(\mathbf x_1, t)\,f_j(\mathbf x_2, t)\big\rangle\Big)$$

    is defined, each of its two averages being finite, and depends only on $\mathbf r$ (and $t$);
4. differentiation commutes with averaging at all points $\mathbf x_1 \neq \mathbf x_2$: the averages $\langle u_i(\mathbf x_1, t)u_j(\mathbf x_2, t)\rangle$ (to first order in $t$ and second order in $\mathbf x_1$ and $\mathbf x_2$), $\langle u_i(\mathbf x_1, t)u_j(\mathbf x_1, t)u_k(\mathbf x_2, t)\rangle$, $\langle u_i(\mathbf x_1, t)P(\mathbf x_2, t)\rangle$ and $\langle P(\mathbf x_1, t)u_i(\mathbf x_2, t)\rangle$ (to first order in $\mathbf x_1$ and $\mathbf x_2$) are differentiable, each derivative being the finite average of the corresponding derivative of the product.

Then for every $t \in J$ and every $\mathbf r \neq 0$, with $r = |\mathbf r|$, $\hat{\mathbf r} = \mathbf r/r$ and $\epsilon_{LL}(\mathbf r; t) = \hat r_i\hat r_j\,\epsilon_{ij}(\mathbf r; t)$,

$$\frac{\partial S_{LL}}{\partial t} = \frac43\,\frac{dE}{dt} - 2\epsilon_{LL} + \frac{2\nu}{r^4}\frac{\partial}{\partial r}\Big(r^4\,\frac{\partial S_{LL}}{\partial r}\Big) - \frac{1}{3r^4}\frac{\partial}{\partial r}\big(r^4 S_{LLL}\big),$$

where $S_{LL}$ and $S_{LLL}$ and their derivatives are evaluated at $(r; t)$ and $\epsilon_{LL}$ at $(\mathbf r; t)$.

## Depends on

- [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md)

## Proof depends on

- [Isotropic form of the two-point velocity correlation](isotropic-form-of-the-two-point-velocity-correlation.md)
- [Von Kármán relation between the longitudinal and transverse correlations](von-karman-relation.md)
- [The pressure–velocity correlation of isotropic incompressible turbulence vanishes](pressure-velocity-correlation-vanishes.md)
- [Isotropic form of the triple velocity correlation](isotropic-form-of-the-triple-velocity-correlation.md)

## Remarks

The source's claims beyond the statement above. Before contracting with $\hat r_i\hat r_j$, the two-point correlation obeys $\partial_t C_{ij} = -\partial_k C_{ik,j} - \partial_k C_{jk,i} + \epsilon_{ij} + 2\nu\nabla^2 C_{ij}$, derivatives in $\mathbf r$ (Section 6.3.1, (6.29), p. 236, and Section 6.3.3, p. 238); that the equation for the two-point function brings in the three-point function, and the equation for the three-point function the four-point function, is the closure problem met for the Reynolds stress (p. 234). The source takes the force to be Gaussian white noise in time, $\langle f_i(\mathbf x_1, t_1)f_j(\mathbf x_2, t_2)\rangle = \delta(t_1 - t_2)\,\rho^2\epsilon_{ij}(\mathbf r)$ with $\epsilon_{ij}$ symmetric and even, and finds that the force–velocity correlation above is then exactly this $\epsilon_{ij}$, counting the delta function at the endpoint of a time integral as one half (Claim (6.26), pp. 234–235); the trace at zero separation is then $\epsilon_{ii}(0) = 2\epsilon$, where $\epsilon = \langle f\cdot u\rangle/\rho$ is the work done by the force per unit mass and time, and isotropy gives $\epsilon_{LL}(0) = \frac23\epsilon$ ((6.27)–(6.28), pp. 235–236). As $r \to 0$ the equation reduces to the balance of energy (Section 6.3.3, p. 240). The stationary form of the equation gives [Kolmogorov's four-fifths law](kolmogorov-four-fifths-law.md) (Section 6.3.4, p. 240).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 6.3.1, "Navier-Stokes for Correlation Functions", the equation (6.23), the evolution of the correlation (6.24), the pressure claim, the white-noise force (6.25)–(6.28) and the equation (6.29), pp. 233–236; Section 6.3.3, "The von Kármán-Howarth Equation", (6.36), (6.37) and the computation that follows, pp. 238–239, and the von Kármán–Howarth equation (6.38), p. 240; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
