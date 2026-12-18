# Minimum phase speed of capillary–gravity waves on deep water

On deep water, gravity waves travel faster the longer they are and capillary waves faster the shorter they are. Capillary–gravity waves therefore have a smallest phase speed, reached at the wavelength $2\pi l_c$, and every larger speed belongs to exactly two wavelengths.

Let $\rho > 0$, $g > 0$ and $\gamma > 0$, and let $l_c = \sqrt{\gamma/(\rho g)}$ be the [capillary length](capillary-length.md). For $k > 0$ let

$$c(k) = \sqrt{\frac{g}{k} + \frac{\gamma k}{\rho}}$$

be the phase speed $\sigma/k$ of capillary–gravity waves of wavenumber $k$ on deep water, whose frequency $\sigma > 0$ satisfies $\sigma^2 = gk + \gamma k^3/\rho$ (the relation of item 2 of the [dispersion relation of capillary–gravity waves](dispersion-relation-of-capillary-gravity-waves.md)). Let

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

- [Mean value theorem for real functions](../../../Analysis/real-functions/differential-calculus/mean-value-theorem.md)

## Remarks

The source's claims beyond the statement above. The source treats the interface between a liquid of density $\rho$ and a lighter fluid of density $\rho'$ above it, $0 < \rho' < \rho$, whose phase speed follows from item 1 of the page [Kelvin–Helmholtz instability of a vortex sheet](../rotational-fluid-motion/kelvin-helmholtz-instability-of-a-vortex-sheet.md) with $U_1 = U_2 = 0$ and $\omega = kc$ (Art. 267, Eq. (3), p. 459): with $s = \rho'/\rho$ and $T' = \gamma/(\rho - \rho')$, the least phase speed is given by $c_m^2 = \frac{1-s}{1+s}\,2\sqrt{gT'}$, reached at the wavelength $2\pi\sqrt{T'/g}$, and items 2 and 3 hold in the same form (Art. 267, Eqs. (5)–(7), p. 459). For water, with a surface tension of 74 dynes per centimetre and $g = 981$ cm/s², it computes the wavelength of least speed as 1.73 cm and the least speed as 23.2 cm/s, and lists the pairs of wavelengths that share several larger speeds (pp. 459–460). Gravity governs the waves much longer than this wavelength and surface tension the much shorter ones: for wavelengths more than three times it, surface tension alters the speed by only some 5 per cent, and for wavelengths below a third of it gravity is negligible to a similar degree (pp. 459–460). Waves shorter than the wavelength of least speed are called ripples, a name the source ascribes to Kelvin, and it attributes the minimum-speed result, with most of the content of Arts. 266–267, to W. Thomson (Lord Kelvin), *Phil. Mag.* (4) 42 (1871), 374 (p. 460, and footnote on p. 459). When the lighter fluid streams over the heavier one, the source expresses the velocity difference below which the flat interface is stable to disturbances of every wavelength through the two-fluid least speed above (Art. 268, Eq. (4), p. 462); that threshold is item 4 of the [Kelvin–Helmholtz instability of a vortex sheet](../rotational-fluid-motion/kelvin-helmholtz-instability-of-a-vortex-sheet.md).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition (Cambridge University Press, 1932), read in the first American edition (Dover Publications, New York, 1945), Chapter IX, Art. 267, "Waves under gravity and capillarity. Minimum wave-velocity", Eqs. (2)–(7), the table and the numerical values for water, pp. 459–460, and Art. 268, Eq. (4), p. 462; [public-domain scan (Internet Archive)](https://archive.org/details/hydrodynamics00lamb).
