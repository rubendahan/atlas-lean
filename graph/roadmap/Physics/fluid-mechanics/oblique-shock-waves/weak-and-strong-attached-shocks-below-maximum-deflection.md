# Weak and strong attached oblique shocks below the maximum deflection

For a given supersonic upstream Mach number, every deflection below the maximum is produced by exactly two attached oblique shocks, a weak one and a strong one; the maximum deflection by exactly one; and a larger deflection by none.

**Theorem.** Let $\gamma > 1$ and $M_1 > 1$, and put $\mu = \arcsin(1/M_1)$. Let $D : [\mu, \pi/2] \to [0, \pi/2)$ be the deflection angle as a function of the wave angle, $\beta^* \in (\mu, \pi/2)$ the wave angle at which it is largest and $\theta_{\max}(M_1) = D(\beta^*)$ the maximum deflection, as in [Wave angle of maximum deflection of an oblique shock](wave-angle-of-maximum-deflection.md). Then $D$ is strictly increasing on $[\mu, \beta^*]$ and strictly decreasing on $[\beta^*, \pi/2]$. Consequently, for a deflection angle $\theta$:

1. if $0 < \theta < \theta_{\max}(M_1)$, exactly two wave angles $\beta \in (\mu, \pi/2]$ satisfy $D(\beta) = \theta$: the weak shock, with $\mu < \beta < \beta^*$, and the strong shock, with $\beta^* < \beta < \pi/2$;
2. if $\theta = \theta_{\max}(M_1)$, exactly one does, $\beta = \beta^*$;
3. if $\theta > \theta_{\max}(M_1)$, none does.

The deflection $\theta = 0$ is produced in $(\mu, \pi/2]$ only by the normal shock, $\beta = \pi/2$. Both shocks of item 1 have wave angles above $\mu$, so both increase the entropy, by [Sign of the entropy change across an oblique shock](entropy-change-across-an-oblique-shock.md).

## Remarks

The source's claims beyond the statement above. NACA Report 1135, p. 624, says that two shock waves and flow patterns are theoretically possible for a given wedge and Mach number, as the shock polar shows, but that only the weaker one, with the smaller wave angle, is believed to occur attached to an isolated convex body. On p. 622 it notes that, for given $M_1$ and deflection, $\sin^2\beta$ solves a cubic equation, eqs. (150a) and (150b), whose smallest root corresponds to a decrease in entropy and is discarded. Its Chart 2, p. 654, plots the weak and the strong branch for $\gamma = 7/5$.

## Depends on

- [Wave angle of maximum deflection of an oblique shock](wave-angle-of-maximum-deflection.md)

## Proof depends on

- [Wave angle of maximum deflection of an oblique shock](wave-angle-of-maximum-deflection.md)
- [Sign of the entropy change across an oblique shock](entropy-change-across-an-oblique-shock.md)

## Sources

- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059), which writes $\theta$ for the wave angle and $\delta$ for the deflection: the deflection relations (139a) and (139b) on p. 621; the cubic (150a)–(150b) for $\sin^2\theta$ given $M_1$ and $\delta$, with its entropy-decreasing root, on p. 622; on p. 624, the wave angle for maximum stream deflection, eq. (168), and the two shock waves possible for a given wedge and Mach number, the weaker one having the smaller wave angle; and Chart 2 on p. 654, the weak and strong branches of the wave angle as functions of the deflection.
- J. D. Anderson, *Fundamentals of Aerodynamics*, 3rd edition, McGraw-Hill, 2001, for the oblique-shock relations (not read; unverified).
