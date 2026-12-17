# Deflection angle of an oblique shock (θ–β–M relation)

A uniform supersonic stream of Mach number $M_1$ that meets a straight shock at a wave angle $\beta$ steeper than the Mach angle has exactly one shocked downstream state. That state turns the stream through a deflection angle $\theta$ given explicitly by $\beta$, $M_1$ and the ratio of specific heats $\gamma$.

**Theorem.** Let $\gamma > 1$ and $R > 0$. Let a uniform upstream flow of a calorically perfect gas have density $\rho_1 > 0$, temperature $T_1 > 0$, pressure $p_1 = \rho_1 R T_1$, speed $V_1 > 0$, sound speed $a_1 = \sqrt{\gamma R T_1}$ and Mach number $M_1 = V_1/a_1 > 1$, and let it meet a stationary straight shock whose line makes the wave angle $\beta$ with the upstream velocity, where

$$
\arcsin(1/M_1) < \beta \le \pi/2 .
$$

Resolve each velocity into its component normal to the shock (positive in the direction of the flow) and its component along the shock (positive in the direction of the upstream tangential motion): upstream these are $u_1 = V_1\sin\beta > 0$ and $v_1 = V_1\cos\beta \ge 0$. Put $m = M_1^2\sin^2\beta$, so that $m > 1$, and

$$
r = \frac{(\gamma + 1)m}{(\gamma - 1)m + 2}, \qquad P = \frac{2\gamma m - (\gamma - 1)}{\gamma + 1} .
$$

1. Among the downstream states $(\rho_2, u_2, v_2, p_2, T_2)$ with $\rho_2 > 0$ and $T_2 > 0$ that satisfy the [oblique-shock jump conditions](oblique-shock-jump-conditions.md) with $(\rho_1, u_1, v_1, p_1, T_1)$, exactly one differs from $(\rho_1, u_1, v_1, p_1, T_1)$. It is

    $$
    \rho_2 = r\rho_1, \qquad u_2 = u_1/r, \qquad v_2 = v_1, \qquad p_2 = P p_1, \qquad T_2 = (P/r)\,T_1 .
    $$

2. For this state, let $\alpha \in (0, \pi/2]$ be the angle between the downstream velocity and the shock line: $\tan\alpha = u_2/v_2$ when $\beta < \pi/2$, and $\alpha = \pi/2$ when $\beta = \pi/2$. The flow is turned through the deflection angle $\theta = \beta - \alpha$, which satisfies $0 \le \theta < \beta$ and

    $$
    \tan\theta = 2\cot\beta\,\frac{M_1^2\sin^2\beta - 1}{M_1^2(\gamma + \cos 2\beta) + 2},
    $$

    whose denominator is positive. In particular $\theta = 0$ only for the normal shock, $\beta = \pi/2$.

## Depends on

- [Oblique-shock jump conditions](oblique-shock-jump-conditions.md)

## Proof depends on

- [Normal velocity components across an oblique shock satisfy the normal-shock conditions](oblique-shock-reduces-to-a-normal-shock.md)
- [Classification of normal-shock branches](../perfect-gas-ports/normal-shock-classification.md)
- [Distinct branch of the normal-shock jump conditions](../perfect-gas-ports/is-normal-shock-jump-distinct.md)
- [The distinct branch is physical only above the pressure-positivity threshold](../perfect-gas-ports/is-normal-shock-jump-distinct-pos-iff.md)

## Sources

- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059). The report writes $\theta$ for the wave angle, $\delta$ for the deflection, and $\tilde u$, $\tilde v$ for the normal and tangential velocity components. Used: Figure 2 on p. 620, where the downstream velocity makes the angle $\theta - \delta$ with the shock; and, on p. 621, section "Useful relations", the rule that the normal-shock relations hold with $M_1$ replaced by $M_1\sin\theta$, the ratios (128)–(130) of pressure, density and temperature, the velocity components (133) and (134), and the deflection relations (138), (139a) and (139b).
- University of Oxford, Mathematical Institute, *B5.4 Waves and Compressible Flow*, lecture notes, Hilary Term 2026 (PDF dated 24 September 2025), [course file](https://courses.maths.ox.ac.uk/pluginfile.php/117965/mod_resource/content/5/wcf.pdf): flow past a wedge, Figure 5.11 and the conditions (5.80)–(5.81) on p. 88, and the density ratio (5.83)–(5.84) and the deflection formula (5.85), written with $\tan\beta$, on p. 89.
