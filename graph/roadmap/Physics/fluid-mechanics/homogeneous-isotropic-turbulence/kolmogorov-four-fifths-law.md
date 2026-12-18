# Kolmogorov's four-fifths law

If, in statistically steady homogeneous isotropic turbulence, the longitudinal forcing term of the von Kármán–Howarth equation is a constant $\frac23\epsilon$ at all separations $0 < r \le \ell$, and the longitudinal second- and third-order structure functions tend to $0$ as $r \to 0$, then the longitudinal third-order structure function equals $-\frac45\epsilon r$ plus a viscous correction for $0 < r \le \ell$; in the source's formal white-noise calculation of the forcing, which does not resolve the pressure at the time of forcing, $\epsilon$ is read as the power injected per unit mass.

Let $J$, $u$, $\nu$ and $\epsilon_{ij}$ satisfy the hypotheses of the [von Kármán–Howarth equation](von-karman-howarth-equation.md), with kinetic energy per unit mass $E(t)$, longitudinal second- and third-order structure functions $S_{LL}(r; t)$ and $S_{LLL}(r; t)$, and $\epsilon_{LL}(\mathbf r) = \hat r_i\hat r_j\,\epsilon_{ij}(\mathbf r)$. Fix $t \in J$, $\ell > 0$ and $\epsilon \in \mathbb R$, and suppose that:

1. (statistical steadiness) $\frac{dE}{dt}(t) = 0$ and $\frac{\partial S_{LL}}{\partial t}(r; t) = 0$ for $0 < r \le \ell$;
2. (energy injected at larger scales) $\epsilon_{LL}(\mathbf r) = \frac23\,\epsilon$ for $0 < |\mathbf r| \le \ell$;
3. (values at zero separation) $S_{LL}(r; t) \to 0$ and $S_{LLL}(r; t) \to 0$ as $r \to 0$.

Then for every $0 < r \le \ell$,

$$S_{LLL}(r; t) = -\frac45\,\epsilon\,r + 6\nu\,\frac{\partial S_{LL}}{\partial r}(r; t).$$

## Depends on

- [Von Kármán–Howarth equation](von-karman-howarth-equation.md)

## Proof depends on

- [Integral of a derivative on an ordered interval](../../../Analysis/real-functions/integration/integral-of-a-derivative-on-an-ordered-interval.md)
- [Derivatives and integrals of power laws](../../../Analysis/real-functions/integration/elementary-derivatives-and-integrals/has-deriv-at-and-integral-power-law.md)
- [Monotonicity of the integral of integrable functions](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/lebesgue-integral/integral-mono.md)

## Remarks

The source's claims beyond the statement above. In the source's white-noise calculation of the forcing, half the trace $\frac12\epsilon_{ii}(0)$ of the forcing correlation at zero separation is identified with the work done by the force per unit mass and time, which the source calls $\epsilon$, and isotropy gives $\epsilon_{LL}(0) = \frac23\epsilon$ ((6.26)–(6.28), pp. 234–236); that calculation is formal and does not resolve the pressure at the time of forcing, so this source does not settle the identification (see the Remarks of the [von Kármán–Howarth equation](von-karman-howarth-equation.md)). The source does not claim hypothesis 2 exactly: it says that when energy is injected at large scales, $\epsilon_{LL}(r)$ is approximately its value $\frac23\epsilon$ at zero separation, drops the corrections, and integrates; it fixes the constant of integration by the values $S_{LL}(0) = S_{LLL}(0) = 0$ at zero separation (Section 6.3.4, p. 240). It presents the law as essentially the only exact result about turbulence, and the first term as the precise form of the Kolmogorov–Obukhov law of the [Kolmogorov 1941 hypotheses](kolmogorov-1941-hypotheses-on-the-inertial-range.md), which therefore holds for the third-order function (p. 240). As a heuristic, taking $S_{LL} \sim (\epsilon r)^{2/3}$ as a rough guess and assuming that its derivative scales accordingly, $S_{LL}' \sim \epsilon^{2/3}r^{-1/3}$, the source finds the viscous term smaller than the first by a factor $(l_0/r)^{4/3}$, with $l_0 \sim (\nu^3/\epsilon)^{1/4}$ the Kolmogorov scale, so that $S_{LLL}(r) \approx -\frac45\epsilon r$ in the inertial range $r \gg l_0$; it warns that a third moment linear in $r$ does not imply that the $p$-th moment scales as $r^{p/3}$ (p. 241).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 6.3.1, the force–velocity correlation (6.26), the energy injection rate (6.27) and $\epsilon_{LL}(0) = \frac23\epsilon$ (6.28), pp. 234–236; Section 6.3.4, "Kolmogorov's 4/5", the stationary von Kármán–Howarth equation, the large-scale injection assumption, the integration with the values at zero separation, and the four-fifths law (6.39), p. 240, and the size of the viscous term, p. 241; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
