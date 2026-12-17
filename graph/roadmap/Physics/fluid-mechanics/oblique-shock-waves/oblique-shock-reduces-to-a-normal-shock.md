# Normal velocity components across an oblique jump satisfy the normal-shock conditions

When mass crosses a stationary line across which two states satisfy the oblique-shock jump conditions, the tangential velocity component is the same on both sides, and the states formed with the normal velocity component satisfy the normal-shock jump conditions. This holds for every oblique jump, and so for every oblique shock.

**Theorem.** Let $\gamma > 1$ and $R > 0$, and let an upstream state $(\rho_1, u_1, v_1, p_1, T_1)$ and a downstream state $(\rho_2, u_2, v_2, p_2, T_2)$, with positive densities and pressures, satisfy the [oblique-shock jump conditions](oblique-shock-jump-conditions.md) for $\gamma$ and $R$, where $u_j$ is the normal and $v_j$ the tangential velocity component relative to the line. If the mass flux $\rho_1 u_1$ is nonzero (whether or not the two states differ), then

1. the tangential velocity is continuous: $v_1 = v_2$;
2. the states $(\rho_1, u_1, p_1, T_1)$ and $(\rho_2, u_2, p_2, T_2)$ satisfy the [normal-shock jump conditions](../perfect-gas-ports/is-normal-shock-jump.md) for $\gamma$ and $R$: the perfect-gas law on both sides, and equal values of $\rho u$, of $p + \rho u^2$ and of $\tfrac{\gamma R}{\gamma - 1} T + \tfrac12 u^2$ on the two sides.

## Remarks

The source's claims beyond the statement above. NACA Report 1135 explains the reduction physically: moving the frame of reference with a constant velocity parallel to the shock removes the tangential motion and leaves a normal shock, a Galilean change of frame that the report calls the sweepback principle (p. 621, section "Connection with normal shock"). It then transfers its normal-shock formulas to oblique shocks by replacing each Mach number with its component normal to the shock, except the formulas that compare a static pressure with a total pressure (p. 621, section "Useful relations").

## Depends on

- [Oblique-shock jump conditions](oblique-shock-jump-conditions.md)
- [Normal-shock jump conditions](../perfect-gas-ports/is-normal-shock-jump.md)

## Proof depends on

None.

## Sources

- Ames Research Staff, *Equations, tables, and charts for compressible flow*, NACA Report 1135, 1953, [NASA Technical Reports Server](https://ntrs.nasa.gov/citations/19930091059): the oblique-shock jump conditions (115)–(118b), p. 620; on p. 621, section "Connection with normal shock", the continuity of the tangential velocity (122), obtained by comparing the mass equation (115) with the tangential-momentum equation (117), the reduced energy equation (123), and the identification of (115), (116) and (123) with the normal-shock conditions (84)–(86) of pp. 618–619, whose energy equation divides the energy flux by the mass flux (footnote on p. 618).
- University of Oxford, Mathematical Institute, *B5.4 Waves and Compressible Flow*, lecture notes, Hilary Term 2026 (PDF dated 24 September 2025), [course file](https://courses.maths.ox.ac.uk/pluginfile.php/117965/mod_resource/content/5/wcf.pdf): Section 5.5, pp. 86–87, where the second component of (5.70) and a nonzero mass flux give (5.72), the energy condition (5.74) reduces to (5.75), and the conditions for the normal velocity are identified with those of a stationary one-dimensional shock.
