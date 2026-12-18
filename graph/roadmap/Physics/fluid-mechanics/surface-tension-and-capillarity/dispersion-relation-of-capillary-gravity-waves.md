# Dispersion relation of capillary–gravity waves

Small waves on the free surface of a liquid are restored both by gravity and by surface tension. In the linearised theory a sinusoidal wave of wavenumber $k$ on a layer of depth $H$ exists exactly when its frequency satisfies $\omega^2 = (gk + \gamma k^3/\rho)\tanh(kH)$, and a standing wave of wavenumber $k$ on deep water exactly when its frequency satisfies $\sigma^2 = gk + \gamma k^3/\rho$.

Let $\rho > 0$, $g > 0$ and $\gamma > 0$, and let $l_c = \sqrt{\gamma/(\rho g)}$ be the [capillary length](capillary-length.md). An inviscid incompressible liquid of density $\rho$ is at rest under gravity $-g e_z$, with its free surface at $z = 0$, a constant pressure above it and surface tension $\gamma$ on it. Two-dimensional irrotational disturbances independent of $y$ have a velocity $u = \nabla\phi$ given by a velocity potential $\phi(x, z, t)$, and displace the surface to $z = \eta(x, t)$. Fix a wavenumber $k > 0$.

1. **Layer of depth $H > 0$.** The liquid fills $-H < z < 0$ above a rigid flat bottom, and the linearised problem is

    $$\frac{\partial^2\phi}{\partial x^2} + \frac{\partial^2\phi}{\partial z^2} = 0 \ (-H < z < 0), \qquad \frac{\partial\phi}{\partial z} = 0 \ (z = -H), \qquad \frac{\partial\phi}{\partial z} = \frac{\partial\eta}{\partial t} \ (z = 0),$$

    $$\frac{\partial\phi}{\partial t} + g\eta - \frac{\gamma}{\rho}\frac{\partial^2\eta}{\partial x^2} = f(t) \quad (z = 0), \text{ for some function } f \text{ of } t \text{ alone}.$$

    Let $\omega \in \mathbb C$ and $E = e^{i(kx - \omega t)}$. This problem has a solution $\eta = \eta_0E$, $\phi = \phi_0(z)E$ with $\eta_0 \in \mathbb C \setminus \{0\}$ and $\phi_0 \in C^2([-H, 0])$ complex-valued if and only if

    $$\omega^2 = \Big(gk + \frac{\gamma k^3}{\rho}\Big)\tanh(kH) = gk\big(1 + l_c^2k^2\big)\tanh(kH) .$$

    Every such solution has $f = 0$ and

    $$\phi_0(z) = -\frac{i\omega\eta_0}{k}\,\frac{\cosh\big(k(z + H)\big)}{\sinh(kH)} .$$

2. **Deep water.** The liquid fills $z < 0$, and the problem is that of item 1 with the bottom condition replaced by $\partial\phi/\partial x \to 0$ and $\partial\phi/\partial z \to 0$ as $z \to -\infty$. Let $\sigma > 0$, $\varepsilon \in \mathbb R$ and $a \in \mathbb R \setminus \{0\}$. The problem has a standing-wave solution

    $$\eta = a\cos(kx)\sin(\sigma t + \varepsilon), \qquad \phi = C e^{kz}\cos(kx)\cos(\sigma t + \varepsilon)$$

    for some real constant $C$ if and only if

    $$\sigma^2 = gk + \frac{\gamma k^3}{\rho} = gk\big(1 + l_c^2k^2\big) .$$

## Depends on

- [Capillary length](capillary-length.md)

## Proof depends on

- [Variation of constants on a compact interval](../../../Analysis/ordinary-differential-equations/variation-of-constants-on-a-compact-interval.md)

## Remarks

The source's claims beyond the statement above. The kinematic condition linearises the requirement that the liquid does not cross its moving surface, and the last condition linearises the time-dependent Bernoulli equation evaluated on the surface, with the surface pressure given by the small-slope pressure jump recorded in the Remarks of the [Young–Laplace pressure jump](young-laplace-pressure-jump-across-a-curved-interface.md) (Tong, Sections 4.1.1–4.1.3, Eqs. (4.3)–(4.9) and (4.20)–(4.21), pp. 112–122). Lamb observes that this linearised pressure condition follows from the general curvature law, the [Young–Laplace pressure jump](young-laplace-pressure-jump-across-a-curved-interface.md) (Lamb, Art. 266, p. 457). Surface tension changes nothing in the analysis of gravity waves except that $g$ becomes $g + \gamma k^2/\rho$ (Tong, Eq. (4.22), p. 122), so for $\gamma = 0$ the relation of item 1 is that of [surface gravity waves](../../../EarthScience/geophysical-fluid-dynamics/dispersion-of-surface-gravity-waves/dispersion-from-surface-conditions.md). The physical velocity field is the gradient of the real part of the potential in item 1 (Section 4.1.2, p. 119). For $\omega > 0$ the phase speed is $\omega/k = \sqrt{(g/k)(1 + l_c^2k^2)\tanh(kH)}$; for capillary waves on deep water, $l_ck \gg 1$ and $kH \gg 1$, it is close to $\sqrt{\gamma k/\rho}$, so that shorter waves are faster, unlike gravity waves (Eq. (4.24) and the lines after it, p. 123). Lamb derives the deep-water relation for standing waves on the interface between two fluids at rest, a liquid of density $\rho$ below another of density $\rho' < \rho$, with potentials that die out away from the interface (Lamb, Art. 266, Eqs. (1)–(3), pp. 456–457, and Art. 267, Eqs. (1)–(2), pp. 458–459); for $\rho' > 0$ this is the relation that the page [Kelvin–Helmholtz instability of a vortex sheet](../rotational-fluid-motion/kelvin-helmholtz-instability-of-a-vortex-sheet.md) states as item 1 with $U_1 = U_2 = 0$, and Lamb also obtains it as the case without currents of an interface between two streams moving parallel to it (Art. 268, Eqs. (1)–(3), p. 462). Setting $\rho' = 0$, he gets the relation of item 2 (Art. 269, Eqs. (3)–(4), p. 463). He writes the velocity as $-\nabla\phi$, and he forms progressive waves of speed $\sigma/k$ by superposing two standing waves (Art. 266, Eq. (14), p. 457, and Art. 267, Eq. (3), p. 459). Neglecting gravity, Lamb tabulates for a water surface, with a surface tension of 74 dynes per centimetre, wavelengths of 0.5, 0.1 and 0.05 cm with wave speeds of about 30, 68 and 96 cm/s and frequencies of about 61, 680 and 1930 per second (Art. 266, p. 458).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 4.1.1, "Free Boundary Conditions", Eqs. (4.2)–(4.4), pp. 112–113, Section 4.1.2, "The Equations for Surface Waves", Eqs. (4.5)–(4.11), the dispersion relation and the velocity field, pp. 113–119, and Section 4.1.3, "Surface Tension", Eqs. (4.20)–(4.24), pp. 121–123; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
- H. Lamb, *Hydrodynamics*, 6th edition (Cambridge University Press, 1932), read in the first American edition (Dover Publications, New York, 1945), Chapter IX, Art. 266, Eqs. (1)–(6), (14) and the table, pp. 456–458, Art. 267, Eqs. (1)–(3), pp. 458–459, Art. 268, Eqs. (1)–(3), p. 462, and Art. 269, Eqs. (3)–(4), p. 463; [public-domain scan (Internet Archive)](https://archive.org/details/hydrodynamics00lamb).
