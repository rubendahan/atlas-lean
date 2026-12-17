# Wave angle of maximum deflection of an oblique shock

For a given supersonic upstream Mach number, the deflection of an attached oblique shock vanishes at the Mach angle and at the normal shock, and reaches its maximum at exactly one wave angle, given in closed form.

**Theorem.** Let $\gamma > 1$ and $M_1 > 1$, and put $\mu = \arcsin(1/M_1)$. Let $D : [\mu, \pi/2] \to [0, \pi/2)$ be the deflection angle as a function of the wave angle $\beta$, as in [Deflection angle of an oblique shock](oblique-shock-deflection-angle.md) for $\beta > \mu$ and extended to $\beta = \mu$ by the same formula: $D(\pi/2) = 0$ and, for $\mu \le \beta < \pi/2$,

$$
D(\beta) = \arctan\left(2\cot\beta\,\frac{M_1^2\sin^2\beta - 1}{M_1^2(\gamma + \cos 2\beta) + 2}\right).
$$

Then $D(\mu) = D(\pi/2) = 0$, $D(\beta) > 0$ for $\mu < \beta < \pi/2$, and $D$ attains its maximum over $[\mu, \pi/2]$ at exactly one wave angle $\beta^* \in (\mu, \pi/2)$, given by

$$
\sin^2\beta^* = \frac{(\gamma + 1)M_1^2 - 4 + \sqrt{(\gamma + 1)\left((\gamma + 1)M_1^4 + 8(\gamma - 1)M_1^2 + 16\right)}}{4\gamma M_1^2} .
$$

The maximum deflection is $\theta_{\max}(M_1) = D(\beta^*)$, and $0 < \theta_{\max}(M_1) < \pi/2$.

## Remarks

The source's claims beyond the statement above. NACA Report 1135, p. 624, gives the approximation $\theta_{\max} \approx \frac{4}{3\sqrt3\,(\gamma + 1)}\,\frac{(M_1^2 - 1)^{3/2}}{M_1^2}$ (in radians) for Mach numbers close to one, eq. (170), and states that at sufficiently high Mach numbers the shock is attached to a wedge whose semivertex angle is below $\sin^{-1}(1/\gamma)$, which is $45.6^\circ$ for $\gamma = 7/5$.

## Depends on

- [Deflection angle of an oblique shock](oblique-shock-deflection-angle.md)

## Proof depends on

None.

## Sources

- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059), which writes $\theta$ for the wave angle and $\delta$ for the deflection: the Mach angle $\mu = \sin^{-1}(1/M)$ in the list of symbols on p. 613; the deflection relations (139a) and (139b) on p. 621; and, on p. 624, the wave angle for maximum stream deflection, eq. (168).
