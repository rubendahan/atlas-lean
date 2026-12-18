# Group velocity of capillary–gravity waves on deep water

On deep water the ratio of the group velocity of capillary–gravity waves to their phase speed tends to $1/2$ as the wavelength grows and to $3/2$ as it shrinks, and it equals $1$ at the wavelength $2\pi l_c$. For a [narrow-band packet](../../waves-and-acoustics/superposition-beats-and-group-velocity/group-velocity-of-a-wave-packet.md), the group velocity is, to first order, the speed of its envelope.

Let $\rho > 0$, $g > 0$ and $\gamma > 0$, and let $l_c = \sqrt{\gamma/(\rho g)}$ be the [capillary length](capillary-length.md). For $k > 0$ let

$$\omega(k) = \sqrt{gk + \frac{\gamma k^3}{\rho}}$$

be the positive frequency of capillary–gravity waves of wavenumber $k$ on deep water (the relation of item 2 of the [dispersion relation of capillary–gravity waves](dispersion-relation-of-capillary-gravity-waves.md)), $c(k) = \omega(k)/k$ their phase speed and $v_g(k) = \omega'(k)$ their [group velocity](../../waves-and-acoustics/superposition-beats-and-group-velocity/group-velocity-of-a-wave-packet.md). Then:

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

- [Mean value theorem for real functions](../../../Analysis/real-functions/differential-calculus/mean-value-theorem.md)
- [Intermediate value theorem](../../../Analysis/real-functions/continuity-and-functional-equations/intermediate-value-theorem.md)

## Remarks

The source's claims beyond the statement above. The source computes the group velocity as $c - \lambda\,dc/d\lambda$ in terms of the wavelength $\lambda$, and obtains item 1 in the form $v_g = c\big(1 - \tfrac12(\lambda^2 - \lambda_m^2)/(\lambda^2 + \lambda_m^2)\big)$, where $\lambda_m$ is the wavelength of [minimum phase speed](minimum-phase-speed-of-capillary-gravity-waves.md); this form holds as well for the interface between a liquid and a lighter fluid above it, with $\lambda_m$ the corresponding wavelength (Lamb, Art. 267, Eq. (8), p. 460). For waves driven by surface tension alone on the plane interface of two deep fluids at rest, of densities $\rho$ and $\rho'$, the phase speed in the frame of the fluids is $\sqrt{\gamma k/(\rho + \rho')}$ and the group velocity is exactly $3/2$ times it; the source confirms this by dividing the average power, per unit length of crest, that pressure and surface tension transmit through a fixed vertical plane facing the direction of travel by the average energy per unit area of the interface, which again gives $3/2$ times the phase speed (Art. 266, Eqs. (15)–(21), pp. 457–458). On the graph of phase speed against wavelength the source reads off the group velocity as the intercept of the tangent on the speed axis, and locates the least group velocity with the tangent at the inflexion of that graph (Art. 267, p. 460). For the two-dimensional linear problem of the waves that an impulse, concentrated at $x = 0$ and uniform along the crests, makes on still water, it uses Kelvin's stationary-phase approximation. As the source states its conditions, the phase must run through many periods over the range of integration while the Fourier amplitude varies slowly, changing relatively little while the phase advances by $2\pi$, and at each wavenumber $k$ with group velocity $x/t$ the ratio of $d^3\omega/dk^3$ to $\sqrt{t\,|d^2\omega/dk^2|^3}$ must be small (Art. 241, Eqs. (1)–(10), pp. 395–396). Within that regime, at a distance $x > 0$ from the impulse and a time $t > 0$ with $x/t$ above the least group velocity, the leading approximation is the sum of two wave systems, one for each of the two wavenumbers whose group velocity is $x/t$, provided the test ratio is small at both of them. The two wavenumbers coincide at the least group velocity (Art. 267, p. 460), where $d^2\omega/dk^2 = 0$; read with Eq. (10), whose ratio carries the factor $t^{-1/2}$, the test therefore fails at a fixed time as $x/t$ approaches the least group velocity, while for a fixed $x/t$ above it the test holds once $t$ is large enough. Where $x/t$ is below the least group velocity, the source reads Kelvin's method as suggesting only a weak disturbance (Art. 269, p. 463). When $x/t$ is large compared with the least group velocity the two wavenumbers are close to those of gravity waves and of capillary waves alone, and the conditions then ask that both $gt^2/x$ and $\rho x^3/(\gamma t^2)$ be large, which the source notes can be arranged when $x$ and $t$ are both large enough (Art. 269, p. 463). Tong derives the group velocity as the speed of a narrow wave packet, finds for deep-water gravity waves the relation given as an example on the page [group velocity of a narrow-band wave packet](../../waves-and-acoustics/superposition-beats-and-group-velocity/group-velocity-of-a-wave-packet.md), and states that for capillary waves on deep water, in the limit $l_ck \gg 1$ and $kH \gg 1$ where surface tension dominates, it is $3/2$ times the phase speed, so that their packets move ahead of the individual crests (Tong, Section 4.1.2, Eqs. (4.14)–(4.15), pp. 118–119, and Section 4.1.3, p. 123).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition (Cambridge University Press, 1932), read in the first American edition (Dover Publications, New York, 1945), Chapter IX, Art. 266, "Capillary waves. Group-velocity", Eqs. (15)–(21), pp. 457–458, Art. 267, Eq. (8) and the paragraphs around it, p. 460, Art. 241, Eqs. (1)–(10), pp. 395–396, and Art. 269, p. 463; [public-domain scan (Internet Archive)](https://archive.org/details/hydrodynamics00lamb).
- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 4.1.2, "Group Velocity and Dispersion", Eqs. (4.14)–(4.15), pp. 118–119, and Section 4.1.3, "Surface Tension", p. 123; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
