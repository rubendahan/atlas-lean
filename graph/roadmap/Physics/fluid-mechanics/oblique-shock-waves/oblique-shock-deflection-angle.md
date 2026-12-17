# Deflection angle of an oblique shock (θ–β–M relation)

An oblique shock that meets a uniform supersonic stream of Mach number $M_1$ at wave angle $\beta$ turns it through a deflection angle $\theta$ given explicitly in terms of $\beta$, $M_1$ and the ratio of specific heats $\gamma$.

**Theorem.** Let $\gamma > 1$ and $R > 0$. Let a uniform upstream flow of a calorically perfect gas have density $\rho_1 > 0$, temperature $T_1 > 0$, pressure $p_1 = \rho_1 R T_1$, speed $V_1 > 0$, sound speed $a_1 = \sqrt{\gamma R T_1}$ and Mach number $M_1 = V_1/a_1 > 1$, and let it meet a stationary straight shock whose line makes the wave angle $\beta$ with the upstream velocity, where

$$
\arcsin(1/M_1) < \beta \le \pi/2 .
$$

Resolve each velocity into its component normal to the shock (positive in the direction of the flow) and its component along the shock (positive in the direction of the upstream tangential motion): upstream these are $u_1 = V_1\sin\beta > 0$ and $v_1 = V_1\cos\beta \ge 0$. Let a downstream state $(\rho_2, u_2, v_2, p_2, T_2)$ with $\rho_2 > 0$ and $T_2 > 0$ satisfy the [oblique-shock jump conditions](oblique-shock-jump-conditions.md) with $(\rho_1, u_1, v_1, p_1, T_1)$ and differ from it. Then, with $m = M_1^2\sin^2\beta$,

$$
v_2 = v_1, \qquad u_2 = \frac{(\gamma - 1)m + 2}{(\gamma + 1)m}\,u_1 > 0 .
$$

Let $\alpha \in (0, \pi/2]$ be the angle between the downstream velocity and the shock line: $\tan\alpha = u_2/v_2$ when $\beta < \pi/2$, and $\alpha = \pi/2$ when $\beta = \pi/2$. The flow is turned through the deflection angle $\theta = \beta - \alpha$, which satisfies $0 \le \theta < \beta$ and

$$
\tan\theta = 2\cot\beta\,\frac{M_1^2\sin^2\beta - 1}{M_1^2(\gamma + \cos 2\beta) + 2},
$$

whose denominator is positive. In particular $\theta = 0$ only for the normal shock, $\beta = \pi/2$.

## Depends on

- [Oblique-shock jump conditions](oblique-shock-jump-conditions.md)

## Proof depends on

- [An oblique shock acts as a normal shock on the normal velocity component](oblique-shock-acts-as-a-normal-shock.md)
- [Classification of normal-shock branches](../perfect-gas-ports/normal-shock-classification.md)

## Sources

- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059), which writes $\theta$ for the wave angle, $\delta$ for the deflection, and $\tilde u$, $\tilde v$ for the normal and tangential velocity components: Figure 2 on p. 620, in which the downstream velocity makes the angle $\theta - \delta$ with the shock; on p. 621, section "Useful relations", the rule that the normal-shock relations hold with $M_1$ replaced by $M_1\sin\theta$, the density ratio (129), the velocity components (133) and (134), and the deflection relations (138), (139a) and (139b).
