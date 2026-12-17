# Sign of the entropy change across an oblique jump discontinuity

Across a steady oblique jump the specific entropy rises exactly when the component of the upstream Mach number normal to the line exceeds one. So, when the upstream Mach number exceeds one, the oblique jumps that raise the entropy, and are therefore shocks, are those steeper than the Mach angle.

**Theorem.** Let $\gamma > 1$ and $R > 0$, and let an upstream state $(\rho_1, u_1, v_1, p_1, T_1)$ and a downstream state $(\rho_2, u_2, v_2, p_2, T_2)$ satisfy the [oblique-shock jump conditions](oblique-shock-jump-conditions.md) for $\gamma$ and $R$, so with positive densities, pressures and temperatures. Suppose that the mass flux $\rho_1 u_1$ is nonzero and that the two states differ, so that the line carries an oblique jump in the sense of that page; $u_j$ is the normal and $v_j$ the tangential velocity component relative to the line. Let $a_1 = \sqrt{\gamma R T_1}$ be the upstream sound speed (the [speed of sound in an ideal gas](../../waves-and-acoustics/sound-in-gases/speed-of-sound-in-an-ideal-gas.md), whose $R/M$ is the specific gas constant $R$ used here), and call $|u_1|/a_1$ the upstream normal Mach number. Let $\Delta s$ be the [specific entropy change](../perfect-gas-ports/specific-entropy-change.md) from $(T_1, 1/\rho_1)$ to $(T_2, 1/\rho_2)$ with $c_v = R/(\gamma - 1)$, that is

$$
\Delta s = c_v \ln\frac{T_2}{T_1} + R\ln\frac{\rho_1}{\rho_2} .
$$

Then $|u_1|/a_1 \ne 1$, and $\Delta s \ne 0$. Moreover $\Delta s > 0$ if and only if $|u_1|/a_1 > 1$, and $\Delta s < 0$ if and only if $|u_1|/a_1 < 1$. So the jump raises the entropy, and is a shock, exactly when its upstream normal Mach number exceeds one. It lowers the entropy, and the entropy condition rejects it, exactly when that number is below one.

Write $V_1 = \sqrt{u_1^2 + v_1^2}$ for the upstream speed, $M_1 = V_1/a_1$ for the upstream Mach number, and $\beta \in (0, \pi/2]$ for the wave angle between the line and the upstream velocity, so that $\sin\beta = |u_1|/V_1$. Then the normal Mach number is $M_1\sin\beta$. Hence, when $M_1 > 1$, the jump increases the entropy if $\arcsin(1/M_1) < \beta \le \pi/2$, and decreases it if $\beta < \arcsin(1/M_1)$.

## Depends on

- [Oblique-shock jump conditions](oblique-shock-jump-conditions.md)
- [Specific entropy change of a calorically perfect gas](../perfect-gas-ports/specific-entropy-change.md)
- [Speed of sound in an ideal gas](../../waves-and-acoustics/sound-in-gases/speed-of-sound-in-an-ideal-gas.md)

## Proof depends on

- [Normal velocity components across an oblique jump satisfy the normal-shock conditions](oblique-shock-reduces-to-a-normal-shock.md)
- [Entropy selects the compression branch](../perfect-gas-ports/normal-shock-entropy-pos-iff.md)
- [Entropy change across the nontrivial branch](../perfect-gas-ports/normal-shock-entropy-change.md)

## Sources

- University of Oxford, Mathematical Institute, *B5.4 Waves and Compressible Flow*, lecture notes, Hilary Term 2026 (PDF dated 24 September 2025), [course file](https://courses.maths.ox.ac.uk/pluginfile.php/117965/mod_resource/content/5/wcf.pdf). For a normal shock, p. 76 writes the exponential of the entropy jump over $c_v$ as a function $E$ of the squared upstream Mach number, eq. (5.24). By (5.25), $E$ is increasing with $E(1) = 1$, so the entropy rises when the upstream Mach number exceeds one and falls when it is below one. The same page notes that a shock, whose two Mach numbers differ, cannot have a sonic upstream Mach number, so its entropy jump is never zero. Section 5.5, pp. 86–87, applies this condition to the normal velocity component of a two-dimensional steady shock.
- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059), which writes $\theta$ for the wave angle. Used: on p. 613, the Mach angle $\mu = \sin^{-1}(1/M)$ in the list of symbols; on p. 615, $c_v = R/(\gamma - 1)$ (17) and the entropy of a perfect gas (23a); on p. 619, the remark after Prandtl's relation (89) that a normal shock turns supersonic flow into subsonic flow, the opposite case being ruled out because entropy may not decrease; on p. 620, the entropy condition (119) for oblique shocks; and, on pp. 621–622, the rule that the normal-shock relations hold with $M_1$ replaced by $M_1\sin\theta$, and the resulting entropy change (144).
