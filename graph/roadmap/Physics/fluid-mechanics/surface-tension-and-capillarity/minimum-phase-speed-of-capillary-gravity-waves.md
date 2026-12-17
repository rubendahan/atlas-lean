# Minimum phase speed of capillary–gravity waves on deep water

On deep water, gravity waves travel faster the longer they are and capillary waves faster the shorter they are. Capillary–gravity waves therefore have a smallest phase speed, reached at the wavelength $2\pi l_c$, and every larger speed belongs to exactly two wavelengths.

Let $\rho > 0$, $g > 0$ and $\gamma > 0$, and let $l_c = \sqrt{\gamma/(\rho g)}$ be the [capillary length](capillary-length.md). For $k > 0$ let

$$c(k) = \sqrt{\frac{g}{k} + \frac{\gamma k}{\rho}}$$

be the phase speed $\omega/k$, with $\omega > 0$, of capillary–gravity waves of wavenumber $k$ on deep water, whose frequencies satisfy $\omega^2 = gk + \gamma k^3/\rho$ (item 2 of the [dispersion relation of capillary–gravity waves](dispersion-relation-of-capillary-gravity-waves.md)). Let

$$k_m = \frac{1}{l_c}, \qquad c_m = \Big(\frac{4g\gamma}{\rho}\Big)^{1/4} .$$

Then:

1. $c(k) \ge c_m$ for every $k > 0$, with equality only at $k = k_m$, that is, at the wavelength $2\pi/k_m = 2\pi l_c$; $c$ is strictly decreasing on $(0, k_m]$ and strictly increasing on $[k_m, \infty)$.
2. For every $k > 0$,

    $$\frac{c(k)^2}{c_m^2} = \frac12\Big(\frac{k_m}{k} + \frac{k}{k_m}\Big) .$$

3. For every $c > c_m$ there are exactly two wavenumbers $k > 0$ with $c(k) = c$, and their product is $k_m^2$.

## Depends on

- [Capillary length](capillary-length.md)
- [Dispersion relation of capillary–gravity waves](dispersion-relation-of-capillary-gravity-waves.md)

## Proof depends on

None.

## Remarks

The source's claims beyond the statement above. The source treats the interface between a liquid of density $\rho$ and a lighter fluid of density $\rho' < \rho$ above it: with $s = \rho'/\rho$ and $T' = \gamma/(\rho - \rho')$ the phase speed satisfies $c^2 = \frac{1-s}{1+s}\big(g/k + T'k\big)$, its minimum is $c_m^2 = \frac{1-s}{1+s}\,2\sqrt{gT'}$, reached at the wavelength $2\pi\sqrt{T'/g}$, and item 2 holds in the same form (Art. 267, Eqs. (3)–(7), p. 459). For water, with a surface tension of 74 dynes per centimetre and $g = 981$ cm/s², it computes the wavelength of minimum speed as 1.73 cm and the minimum speed as 23.2 cm/s, and tabulates the two wavelengths that belong to several larger speeds (pp. 459–460). Gravity governs the waves much longer than this wavelength and surface tension the much shorter ones: for wavelengths more than three times it, surface tension changes the speed by only about 5 per cent, and for wavelengths less than a third of it gravity is ineffective to a similar degree (pp. 459–460). Following Kelvin, the source calls the waves shorter than the wavelength of minimum speed ripples, and it credits the theory of the minimum speed to W. Thomson (Lord Kelvin), *Phil. Mag.* (4) 42 (1871), 374 (p. 460, and footnote on p. 459). When the two fluids are separated by a uniform current difference, the minimum speed bounds the velocity difference below which the plane interface is stable to disturbances of every wavelength (Art. 268, Eq. (4), p. 462); see the [Kelvin–Helmholtz instability of a vortex sheet](../rotational-fluid-motion/kelvin-helmholtz-instability-of-a-vortex-sheet.md).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition (Cambridge University Press, 1932), read in the first American edition (Dover Publications, New York, 1945), Chapter IX, Art. 267, on waves under gravity and capillarity and the minimum wave-velocity, Eqs. (2)–(7), the table and the numerical values for water, pp. 459–460, and Art. 268, Eq. (4), p. 462; [public-domain scan (Internet Archive)](https://archive.org/details/hydrodynamics00lamb).
