# Oblique-shock jump conditions

Consider a stationary straight discontinuity in a steady two-dimensional flow of a calorically perfect gas, with ratio of specific heats $\gamma > 1$ and gas constant $R > 0$, and write $c_p = \gamma R/(\gamma - 1)$ for the specific heat at constant pressure. On each side $j = 1$ (upstream) and $j = 2$ (downstream) the flow is uniform, with density $\rho_j > 0$, pressure $p_j > 0$, temperature $T_j$, and real normal and tangential velocity components $u_j$ and $v_j$ relative to the line. The two states satisfy the steady oblique-shock jump conditions when the perfect-gas law $p_1 = \rho_1 R T_1$, $p_2 = \rho_2 R T_2$ holds (so that $T_1, T_2 > 0$) and the fluxes of mass, normal momentum, tangential momentum and energy through the line are equal on its two sides:

$$
\rho_1 u_1 = \rho_2 u_2, \qquad p_1 + \rho_1 u_1^2 = p_2 + \rho_2 u_2^2, \qquad \rho_1 u_1 v_1 = \rho_2 u_2 v_2,
$$

$$
\rho_1 u_1\left(c_p T_1 + \tfrac12\left(u_1^2 + v_1^2\right)\right) = \rho_2 u_2\left(c_p T_2 + \tfrac12\left(u_2^2 + v_2^2\right)\right).
$$

These are conservation laws only, and they also hold for equal states. When the mass flux $\rho_1 u_1$ is zero, no gas crosses the line; if the two states then differ, the line is a contact discontinuity. The line is a shock when the mass flux is nonzero and the two states differ. A shock is physically admissible only if, in addition, it does not lower the specific entropy. That entropy condition is a separate requirement, which these conditions do not impose.

## Depends on

None.

## Proof depends on

None.

## Sources

- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059): the gas law (26), the specific heat (16) and the enthalpy $c_p T + u_r$ of a perfect gas (20), p. 615, whose reference constant $u_r$ drops out of the energy balance because the mass fluxes on the two sides are equal; the energy flux across a shock in the footnote on p. 618; and, on p. 620, the notation of Figure 2 and the jump conditions (115)–(118b), whose energy equation is the flux balance above divided by the mass flux, as the footnote to (118a) says by referring to p. 618, and the entropy condition (119).
- University of Oxford, Mathematical Institute, *B5.4 Waves and Compressible Flow*, lecture notes, Hilary Term 2026 (PDF dated 24 September 2025), [course file](https://courses.maths.ox.ac.uk/pluginfile.php/117965/mod_resource/content/5/wcf.pdf): the energy balance (5.7) and the contact discontinuity of zero mass flux, p. 73; the continuous root of the one-dimensional conditions, which gives no jump, and the distinct root that a shock requires, (5.20)–(5.21), p. 75; the rejection of the root that decreases the entropy, p. 76; and Section 5.5, the conditions (5.69), (5.70) and (5.74) for a plane steady shock, with the mass flux nonzero for a shock rather than a contact discontinuity, pp. 86–87.
