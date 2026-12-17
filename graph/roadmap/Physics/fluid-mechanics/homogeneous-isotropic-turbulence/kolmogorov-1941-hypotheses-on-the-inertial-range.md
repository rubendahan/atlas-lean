# Kolmogorov's 1941 hypotheses on the inertial range

This page records a physical hypothesis, as the source presents it, together with the scaling laws the source derives from it by dimensional analysis; it is not a theorem.

**Setting.** A turbulent flow of an incompressible fluid with kinematic viscosity $\nu$ is kept statistically steady by a force that injects energy on a large length scale $L$, the outer scale, across which the velocity varies by $\Delta U$, with Reynolds number $\mathrm{Re} = \Delta U\,L/\nu \gg 1$ (see [the Reynolds number of the Navier–Stokes equations](../laminar-boundary-layers/navier-stokes-nondimensionalization-and-reynolds-number.md)). Let $\epsilon$ be the mean power of the force per unit mass: the work it does per unit time, averaged over time and over the volume $V$ of the flow. Assume that the boundary of the flow contributes nothing net to the kinetic energy balance (3.8), that is, no net flux of kinetic energy and no net work of the surface stresses through it, as in the source's use of (3.8) in Section 6.2, which keeps only volume terms. Then in the statistically steady state $\epsilon$ equals the mean rate of viscous dissipation per unit mass, which by (3.9) is the average of $2\nu E_{ij}E_{ij}$ over time and over $V$, where $E_{ij} = \frac12(\partial u_i/\partial x_j + \partial u_j/\partial x_i)$ is the rate of strain. Here $a \sim b$ means that $a$ equals $b$ times a dimensionless factor of order one that does not depend on the scale considered. Since the energy enters at the outer scale, the source expresses $\epsilon$ through $\Delta U$ and $L$, and dimensional analysis leaves one possibility, $\epsilon \sim (\Delta U)^3/L$.

**Hypothesis (the energy cascade).** The flow contains eddies of all sizes $l$ between $L$ and a much smaller scale $l_0$. In the *inertial range* $l_0 \ll l \ll L$:

1. no energy is dissipated: energy passes from larger to smaller eddies at the same rate $\epsilon$ per unit mass across every scale $l$. With $\Delta u_l$ the velocity variation across an eddy of size $l$, the kinetic energy per unit mass held by all eddies of size $l$ and smaller is $\sim (\Delta u_l)^2$ (the source's convention: the energy of every eddy up to size $l$, not of a band of sizes), and these eddies hold it for a cascade time $\tau_l$, so the flux across scale $l$ is $(\Delta u_l)^2/\tau_l \sim \epsilon$;
2. viscosity plays no part in the cascade, so $\nu$ does not enter the cascade time, which is built from $l$ and $\Delta u_l$ alone; and the cascade is blind to the outer scale $L$, so that neither $\nu$ nor $L$ enters the quantities of the inertial range, which are built from $\epsilon$ and the scale alone (the length $l$, or the wavenumber $k \sim 1/l$).

**Consequences derived in the source.**

- The cascade time is $\tau_l \sim l/\Delta u_l$, so $(\Delta u_l)^3/l \sim \epsilon$ takes the same form at every scale of the inertial range (the cascade is scale invariant), and the velocity of eddies of size $l$ obeys the Kolmogorov–Obukhov law $\Delta u_l \sim (\epsilon l)^{1/3}$.
- The cascade stops at the scale $l_0$ at which viscous dissipation carries the whole flux, $\nu(\Delta u_{l_0})^2/l_0^2 \sim \epsilon$: this is the Kolmogorov (inner) scale $l_0 \sim (\nu^3/\epsilon)^{1/4} \sim L\,\mathrm{Re}^{-3/4}$, the only length built from $\nu$ and $\epsilon$.
- If $E(k)\,dk$ is the kinetic energy per unit mass carried by wavenumbers in $[k, k + dk]$, then $E(k) \sim \epsilon^{2/3}k^{-5/3}$ for $1/L \ll k \ll 1/l_0$.
- When the Kolmogorov–Obukhov law is applied to it directly, the second-order structure function of a homogeneous isotropic flow ([definition](velocity-correlation-and-structure-functions.md)) is expected to grow with the separation as the power $r^{2/3}$ for $l_0 \ll r \ll L$, on the scale $(\epsilon r)^{2/3}$.

## Depends on

- [Nondimensionalization of the incompressible Navier–Stokes equations and Reynolds-number scaling](../laminar-boundary-layers/navier-stokes-nondimensionalization-and-reynolds-number.md)
- [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md)

## Proof depends on

None.

## Remarks

The source's claims beyond the statement above. Richardson, Taylor and Kolmogorov developed these ideas, and the source ranks the argument, known as K41 after Kolmogorov's papers of 1941, among the finest uses of dimensional analysis in physics (Section 6.2, p. 225). If the dissipation came only from velocity gradients of size $\Delta U/L$, it would fall short of $\epsilon$ by a factor of order $\mathrm{Re}$, which forces structure on smaller scales ((6.11)–(6.12), p. 226). The argument uses the Navier–Stokes equation nowhere, only the hypothesis of a cascade without dissipation in the inertial range (Section 6.2.1, p. 229). The $k^{-5/3}$ spectrum agrees with experiment, first with measurements from a ship in a tidal channel off Vancouver Island that the source attributes to Grant, Stewart and Moilliet (Figure 35, p. 229), and integrating it over wavenumbers above $k \sim 1/l$ gives back $(\Delta u_l)^2 \sim (\epsilon l)^{2/3}$ (p. 230). The source says that the dimensional analysis is not exactly right: if the outer scale could enter the cascade, the spectrum could acquire a correction of the form $(kL)^\zeta$, with an intermittency exponent $\zeta$ that often seems small and that no one knows how to compute, much as anomalous exponents correct mean-field theory at critical points (p. 230). [Kolmogorov's four-fifths law](kolmogorov-four-fifths-law.md) is the precise form of the Kolmogorov–Obukhov law, for the third-order structure function, $(\Delta u)^3 \sim \epsilon l$, with the factor $-\frac45$ (pp. 228 and 240), and the source warns that the $r^{2/3}$ behaviour of $S_{ij}$ is not exact (p. 233).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.1.2, "Momentum and Energy Conservation Revisited", the energy balance (3.8) and the dissipation (3.9), p. 63; Section 6.2, "Some Dimensional Analysis", the energy balance (6.8), the work done per unit mass (6.9) and its estimate (6.10), and the dissipation estimates (6.11)–(6.12), pp. 225–226; Section 6.2.1, "Scale Invariance", the energy of the eddies of size $l$ and below, the energy cascade (6.13)–(6.14), the Kolmogorov–Obukhov law (6.15) and the Kolmogorov scale, pp. 227–228, the energy spectrum (6.16) and Figure 35, p. 229, and intermittency, p. 230; Section 6.3, "Velocity Correlations", the expected scaling (6.22) of the structure function, p. 233, and the scale $(\epsilon r)^{2/3}$ of $S_{LL}$, p. 241; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
