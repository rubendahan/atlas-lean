# Kolmogorov's four-fifths law

In statistically steady homogeneous isotropic turbulence whose forcing is uniform across the separations considered, the longitudinal third-order structure function is exactly $-\frac45\epsilon r$ plus a viscous correction, where $\epsilon$ is the rate at which the force does work per unit mass.

Let $\rho, \nu, J, u, P, f$ satisfy the hypotheses of the [von Kármán–Howarth equation](von-karman-howarth-equation.md), with kinetic energy per unit mass $E(t)$, longitudinal second- and third-order structure functions $S_{LL}(r; t)$ and $S_{LLL}(r; t)$, force–velocity correlation $\epsilon_{ij}(\mathbf r; t)$ and $\epsilon_{LL}(\mathbf r; t) = \hat r_i\hat r_j\,\epsilon_{ij}(\mathbf r; t)$, and let

$$\epsilon(t) = \tfrac12\,\epsilon_{ii}(0; t) = \frac1\rho\,\big\langle f(\mathbf x, t)\cdot u(\mathbf x, t)\big\rangle$$

be the mean rate of work done by the force per unit mass. Fix $t \in J$ and $\ell > 0$, and suppose that:

1. (statistical steadiness) $\frac{dE}{dt}(t) = 0$ and $\frac{\partial S_{LL}}{\partial t}(r; t) = 0$ for $0 < r \le \ell$;
2. (energy injected at larger scales) $\epsilon_{LL}(\mathbf r; t) = \frac23\,\epsilon(t)$ for $0 < |\mathbf r| \le \ell$;
3. $\frac{\partial S_{LL}}{\partial r}(\cdot\,; t)$ and $S_{LLL}(\cdot\,; t)$ are bounded on $(0, \ell]$.

Then for every $0 < r \le \ell$,

$$S_{LLL}(r; t) = -\frac45\,\epsilon(t)\,r + 6\nu\,\frac{\partial S_{LL}}{\partial r}(r; t).$$

## Depends on

- [Von Kármán–Howarth equation](von-karman-howarth-equation.md)

## Proof depends on

- [Integral of a derivative on an ordered interval](../../../Analysis/real-functions/integration/integral-of-a-derivative-on-an-ordered-interval.md)

## Remarks

The source's claims beyond the statement above. The source states hypothesis 2 as an approximation: since energy enters at large scales, $\epsilon_{LL}(r)$ is close to its value $\frac23\epsilon$ at zero separation, up to corrections that it drops, and it sets the constants of integration to zero because $S_{LL}$ and $S_{LLL}$ vanish at zero separation (Section 6.3.4, p. 240). It presents the law as essentially the only exact result about turbulence, and the first term as the precise form of the Kolmogorov–Obukhov law of the [Kolmogorov 1941 hypotheses](kolmogorov-1941-hypotheses-on-the-inertial-range.md), which therefore holds for the third-order function (p. 240). Estimating $S_{LL}$ by the guess $(\epsilon r)^{2/3}$, it finds the viscous term smaller than the first by a factor $(l_0/r)^{4/3}$, with $l_0 \sim (\nu^3/\epsilon)^{1/4}$ the Kolmogorov scale, so that $S_{LLL}(r) \approx -\frac45\epsilon r$ in the inertial range; it warns that a third moment linear in $r$ does not imply that the $p$-th moment scales as $r^{p/3}$ (p. 241).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 6.3.1, the work done per unit mass (6.27) and $\epsilon_{LL}(0) = \frac23\epsilon$ (6.28), pp. 235–236; Section 6.3.4, "Kolmogorov's 4/5", the stationary von Kármán–Howarth equation, the large-scale injection assumption, the integration and the four-fifths law (6.39), p. 240, and the size of the viscous term, p. 241; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
