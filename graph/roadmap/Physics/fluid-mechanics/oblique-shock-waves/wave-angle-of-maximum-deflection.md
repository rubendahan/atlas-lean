# Wave angle of maximum deflection of an oblique shock

For a given supersonic upstream Mach number, the deflection of an oblique shock is zero in the Mach-wave limit, where the wave angle equals the Mach angle, and zero for the normal shock. In between it is positive, and it is largest at exactly one wave angle, given in closed form.

**Theorem.** Let $\gamma > 1$ and $M_1 > 1$, and put $\mu = \arcsin(1/M_1)$. Let $D : [\mu, \pi/2] \to [0, \pi/2)$ be the deflection angle as a function of the wave angle $\beta$. It is the deflection of [Deflection angle of an oblique shock](oblique-shock-deflection-angle.md) for $\beta > \mu$, extended to $\beta = \mu$ by the same formula: $D(\pi/2) = 0$ and, for $\mu \le \beta < \pi/2$,

$$
D(\beta) = \arctan\left(2\cot\beta\,\frac{M_1^2\sin^2\beta - 1}{M_1^2(\gamma + \cos 2\beta) + 2}\right).
$$

Then $D(\mu) = D(\pi/2) = 0$, $D(\beta) > 0$ for $\mu < \beta < \pi/2$, and $D$ attains its maximum over $[\mu, \pi/2]$ at exactly one wave angle $\beta^* \in (\mu, \pi/2)$, given by

$$
\sin^2\beta^* = \frac{(\gamma + 1)M_1^2 - 4 + \sqrt{(\gamma + 1)\left((\gamma + 1)M_1^4 + 8(\gamma - 1)M_1^2 + 16\right)}}{4\gamma M_1^2} .
$$

The maximum deflection is $\theta_{\max}(M_1) = D(\beta^*)$, and $0 < \theta_{\max}(M_1) < \pi/2$.

## Remarks

The source's claims beyond the statement above. For upstream Mach numbers just above one, NACA Report 1135 approximates the maximum deflection, in radians, by $\frac{4}{3\sqrt3\,(\gamma + 1)}\,\frac{(M_1^2 - 1)^{3/2}}{M_1^2}$ (eq. (170), p. 624). It also notes that the shock on a wedge whose half-angle is below $\sin^{-1}(1/\gamma)$, about $45.6^\circ$ for $\gamma = 7/5$, becomes attached once the Mach number is large enough (p. 624). The Oxford notes say that, at a fixed wave angle $\beta$ with $0 < \beta < \pi/2$ and $M_1\sin\beta > 1$, the deflection grows with the upstream Mach number and tends, as $M_1 \to \infty$, to the hypersonic form $\tan\theta = 2\tan\beta/\big((\gamma - 1)\tan^2\beta + \gamma + 1\big)$ (eq. (5.87)). The hypersonic deflection is largest at $\tan^2\beta = (\gamma + 1)/(\gamma - 1)$ (eq. (5.88)), where $\tan^2\theta = 1/(\gamma^2 - 1)$ (eq. (5.89)). The notes present this critical angle as the largest wedge angle over all wave angles and Mach numbers, the value that the maximum deflection approaches as $M_1 \to \infty$ (Section 5.5, p. 90).

## Depends on

- [Deflection angle of an oblique shock](oblique-shock-deflection-angle.md)

## Proof depends on

None.

## Sources

- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059), which writes $\theta$ for the wave angle and $\delta$ for the deflection. Used: the Mach angle $\mu = \sin^{-1}(1/M)$ in the list of symbols, p. 613; the deflection relations (139a) and (139b), p. 621; and the wave angle of maximum deflection, eq. (168), p. 624.
- University of Oxford, Mathematical Institute, *B5.4 Waves and Compressible Flow*, lecture notes, Hilary Term 2026 (PDF dated 24 September 2025), [course file](https://courses.maths.ox.ac.uk/pluginfile.php/117965/mod_resource/content/5/wcf.pdf). Used: on p. 89, the deflection formula (5.85) in terms of $\tan\beta$ and its zero at $\sin\beta = 1/M_1$, eq. (5.86); and, on p. 90, the statement that for every $\gamma$ and every $M_1 > 1$ the right-hand side of (5.85), as a function of $\tan\beta$, first increases, up to a positive maximum, and then decreases, tending to zero (Figure 5.12 on p. 89).
