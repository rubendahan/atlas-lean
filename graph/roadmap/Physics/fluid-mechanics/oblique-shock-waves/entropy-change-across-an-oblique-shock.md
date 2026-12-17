# Sign of the entropy change across an oblique shock

Across a steady oblique shock the specific entropy rises exactly when the component of the upstream Mach number normal to the shock exceeds one, so every oblique shock steeper than the Mach angle increases the entropy.

**Theorem.** Let $\gamma > 1$ and $R > 0$, and let an upstream state $(\rho_1, u_1, v_1, p_1, T_1)$ and a downstream state $(\rho_2, u_2, v_2, p_2, T_2)$ with $\rho_1, T_1, \rho_2, T_2 > 0$ and $u_1 \ne 0$ satisfy the [oblique-shock jump conditions](oblique-shock-jump-conditions.md) for $\gamma$ and $R$ and differ from each other; $u_j$ is the velocity component normal to the shock and $v_j$ the component along it. Let $a_1 = \sqrt{\gamma R T_1}$, let $|u_1|/a_1$ be the upstream normal Mach number, let $c_v = R/(\gamma - 1)$, and let

$$
\Delta s = c_v \ln\frac{T_2}{T_1} + R\ln\frac{\rho_1}{\rho_2}
$$

be the change in specific entropy. Then $\Delta s > 0$ if and only if $|u_1|/a_1 > 1$, and $\Delta s < 0$ if and only if $|u_1|/a_1 < 1$.

In terms of the upstream speed $V_1 = \sqrt{u_1^2 + v_1^2}$, the upstream Mach number $M_1 = V_1/a_1$ and the wave angle $\beta \in (0, \pi/2]$ between the shock line and the upstream velocity, $\sin\beta = |u_1|/V_1$, the normal Mach number is $M_1\sin\beta$. Hence, when $M_1 > 1$, the shock increases the entropy if $\arcsin(1/M_1) < \beta \le \pi/2$, and decreases it if $\beta < \arcsin(1/M_1)$.

## Depends on

- [Oblique-shock jump conditions](oblique-shock-jump-conditions.md)

## Proof depends on

- [An oblique shock acts as a normal shock on the normal velocity component](oblique-shock-acts-as-a-normal-shock.md)
- [Entropy selects the compression branch](../perfect-gas-ports/normal-shock-entropy-pos-iff.md)

## Sources

- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059), which writes $\theta$ for the wave angle: the Mach angle $\mu = \sin^{-1}(1/M)$ in the list of symbols on p. 613; for normal shocks, the text after Prandtl's relation (89) on p. 619, by which the flow is supersonic ahead of the shock and the reverse is excluded by the requirement that the entropy not decrease; the entropy requirement (119) for oblique shocks on p. 620; and, on pp. 621–622, the rule that the normal-shock relations hold with $M_1$ replaced by $M_1\sin\theta$ and the resulting entropy change (144).
