# Weak and strong attached oblique shocks below the maximum deflection

For a fixed supersonic upstream flow, each positive deflection below the maximum is obtained at exactly two wave angles of an oblique shock, a weak one and a strong one. The maximum deflection is obtained at exactly one wave angle, and a larger deflection at none.

**Theorem.** Let $\gamma > 1$ and $R > 0$, and fix a uniform upstream flow of a calorically perfect gas with density $\rho_1 > 0$, temperature $T_1 > 0$, pressure $p_1 = \rho_1 R T_1$ and speed $V_1$, whose Mach number $M_1 = V_1/\sqrt{\gamma R T_1}$, formed with the [speed of sound in an ideal gas](../../waves-and-acoustics/sound-in-gases/speed-of-sound-in-an-ideal-gas.md) (whose $R/M$ is the specific gas constant $R$ used here), exceeds one. Put $\mu = \arcsin(1/M_1)$. Let $D : [\mu, \pi/2] \to [0, \pi/2)$ be the deflection angle as a function of the wave angle, $\beta^* \in (\mu, \pi/2)$ the wave angle at which it is largest, and $\theta_{\max}(M_1) = D(\beta^*)$ the maximum deflection, as in [Wave angle of maximum deflection of an oblique shock](wave-angle-of-maximum-deflection.md). Then $D$ is strictly increasing on $[\mu, \beta^*]$ and strictly decreasing on $[\beta^*, \pi/2]$. Consequently, for a deflection angle $\theta$:

1. if $0 < \theta < \theta_{\max}(M_1)$, exactly two wave angles $\beta \in (\mu, \pi/2]$ satisfy $D(\beta) = \theta$: the weak one, with $\mu < \beta < \beta^*$, and the strong one, with $\beta^* < \beta < \pi/2$;
2. if $\theta = \theta_{\max}(M_1)$, exactly one does, $\beta = \beta^*$;
3. if $\theta > \theta_{\max}(M_1)$, none does.

Each of these wave angles exceeds $\mu$. So, by [Deflection angle of an oblique shock](oblique-shock-deflection-angle.md), across each prescribed stationary straight line at that wave angle, with its normal and tangent chosen as there, the fixed upstream flow admits exactly one downstream state that satisfies the [oblique-shock jump conditions](oblique-shock-jump-conditions.md) and differs from it. By [Sign of the entropy change across an oblique jump discontinuity](entropy-change-across-an-oblique-shock.md) the entropy rises across that state, so it is a shock, and its deflection is $D(\beta)$.

## Remarks

The source's claims beyond the statement above. NACA Report 1135 reads off its shock polar that a wedge at a given upstream Mach number admits both shocks. It adds that only the weaker of the two, the one with the smaller wave angle, is thought to be seen attached to a single convex body (p. 624). For a wedge steeper than the maximum deflection, the Oxford notes report that experiments show a shock standing upstream of the body (Section 5.5, p. 90, Figure 5.13).

## Depends on

- [Wave angle of maximum deflection of an oblique shock](wave-angle-of-maximum-deflection.md)
- [Oblique-shock jump conditions](oblique-shock-jump-conditions.md)
- [Speed of sound in an ideal gas](../../waves-and-acoustics/sound-in-gases/speed-of-sound-in-an-ideal-gas.md)
- [Deflection angle of an oblique shock](oblique-shock-deflection-angle.md)
- [Sign of the entropy change across an oblique jump discontinuity](entropy-change-across-an-oblique-shock.md)

## Proof depends on

- [Wave angle of maximum deflection of an oblique shock](wave-angle-of-maximum-deflection.md)
- [Deflection angle of an oblique shock](oblique-shock-deflection-angle.md)
- [Sign of the entropy change across an oblique jump discontinuity](entropy-change-across-an-oblique-shock.md)

## Sources

- University of Oxford, Mathematical Institute, *B5.4 Waves and Compressible Flow*, lecture notes, Hilary Term 2026 (PDF dated 24 September 2025), [course file](https://courses.maths.ox.ac.uk/pluginfile.php/117965/mod_resource/content/5/wcf.pdf). On p. 90 the notes state that, for every $\gamma$ and every upstream Mach number above one, the right-hand side of the deflection formula (5.85), as a function of $\tan\beta$, first increases, up to a positive maximum, and then decreases, tending to zero. They conclude that no attached shock of the form of Figure 5.11 exists for a wedge angle above that maximum. Figure 5.12 on p. 89 plots the curve, and p. 88 sets up the problem for a fixed upstream velocity, pressure and density.
- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059), which writes $\theta$ for the wave angle and $\delta$ for the deflection. Used: on p. 624, the wave angle of maximum deflection (168) and the two shocks that the shock polar gives for one wedge angle and upstream Mach number, the weaker having the smaller wave angle; and Chart 2 on p. 654, which plots the weak and strong wave angles against the deflection for $\gamma = 7/5$.
- J. D. Anderson, *Fundamentals of Aerodynamics*, 3rd edition, McGraw-Hill, 2001, for the oblique-shock relations (not read; unverified).
