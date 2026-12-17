# Group velocity of capillary–gravity waves on deep water

On deep water a packet of long gravity waves travels at half the speed of its crests, and a packet of short capillary waves at one and a half times that speed. For capillary–gravity waves the ratio of group velocity to phase speed has these two limits and equals $1$ at the wavelength $2\pi l_c$ of minimum phase speed.

Let $\rho > 0$, $g > 0$ and $\gamma > 0$, and let $l_c = \sqrt{\gamma/(\rho g)}$ be the [capillary length](capillary-length.md). For $k > 0$ let

$$\omega(k) = \sqrt{gk + \frac{\gamma k^3}{\rho}}$$

be the positive frequency of capillary–gravity waves of wavenumber $k$ on deep water (item 2 of the [dispersion relation of capillary–gravity waves](dispersion-relation-of-capillary-gravity-waves.md)), $c(k) = \omega(k)/k$ their phase speed and $v_g(k) = \omega'(k)$ their [group velocity](../../waves-and-acoustics/superposition-beats-and-group-velocity/group-velocity-of-a-wave-packet.md). Then:

1. For every $k > 0$,

    $$\frac{v_g(k)}{c(k)} = \frac{1 + 3l_c^2k^2}{2\big(1 + l_c^2k^2\big)} .$$

2. $v_g(k) > c(k)$ if $k > 1/l_c$, $v_g(k) = c(k)$ if $k = 1/l_c$, and $v_g(k) < c(k)$ if $k < 1/l_c$: the group velocity exceeds the phase speed exactly for the waves shorter than $2\pi l_c$.
3. $v_g(k)/c(k) \to 1/2$ as $k \to 0$ and $v_g(k)/c(k) \to 3/2$ as $k \to \infty$.
4. $v_g$ attains its smallest value on $(0, \infty)$ at exactly one wavenumber,

    $$k_* = \frac{1}{l_c\sqrt{3 + 2\sqrt3}},$$

    whose wavelength $2\pi/k_*$ is $\sqrt{3 + 2\sqrt3}$ times $2\pi l_c$, and every larger value of $v_g$ is attained at exactly two wavenumbers.

## Depends on

- [Capillary length](capillary-length.md)
- [Dispersion relation of capillary–gravity waves](dispersion-relation-of-capillary-gravity-waves.md)
- [Group velocity of a narrow-band wave packet](../../waves-and-acoustics/superposition-beats-and-group-velocity/group-velocity-of-a-wave-packet.md)

## Proof depends on

None.

## Remarks

The source's claims beyond the statement above. The source computes the group velocity as $c - \lambda\,dc/d\lambda$ in terms of the wavelength $\lambda$, and obtains item 1 in the form $v_g = c\big(1 - \tfrac12(\lambda^2 - \lambda_m^2)/(\lambda^2 + \lambda_m^2)\big)$, where $\lambda_m$ is the wavelength of [minimum phase speed](minimum-phase-speed-of-capillary-gravity-waves.md); this form holds as well for the interface between a liquid and a lighter fluid above it, with $\lambda_m$ the corresponding wavelength (Lamb, Art. 267, Eq. (8), p. 460). For waves under surface tension alone on the interface of two deep fluids of densities $\rho$ and $\rho'$, the phase speed is $\sqrt{\gamma k/(\rho + \rho')}$ and the group velocity is exactly $3/2$ times it; the source checks that the mean rate at which pressure and surface tension do work across a plane at right angles to the direction of propagation, divided by the mean energy per unit area of the surface, also equals $3/2$ times the phase speed (Art. 266, Eqs. (15)–(21), pp. 457–458). The source reads the group velocity off the graph of phase speed against wavelength as the intercept of the tangent on the speed axis, and finds the minimum group velocity from the tangent at the inflexion of that graph (Art. 267, p. 460); a local disturbance of still water then produces two superposed wave systems, one for each wavelength with the group velocity $x/t$, and little disturbance where $x/t$ is below the minimum group velocity (Art. 269, p. 463). Tong derives the group velocity as the speed of a narrow wave packet, finds that it is half the phase speed for deep-water gravity waves, and states that for capillary waves on deep water it is $3/2$ times the phase speed, so that their wave packets outrun the individual crests (Tong, Section 4.1.2, Eqs. (4.14)–(4.15), pp. 118–119, and Section 4.1.3, p. 123).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition (Cambridge University Press, 1932), read in the first American edition (Dover Publications, New York, 1945), Chapter IX, Art. 266, "Capillary waves. Group-velocity", Eqs. (15)–(21), pp. 457–458, Art. 267, Eq. (8) and the paragraphs around it, p. 460, and Art. 269, p. 463; [public-domain scan (Internet Archive)](https://archive.org/details/hydrodynamics00lamb).
- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 4.1.2, on group velocity and dispersion, Eqs. (4.14)–(4.15), pp. 118–119, and Section 4.1.3, "Surface Tension", p. 123; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
