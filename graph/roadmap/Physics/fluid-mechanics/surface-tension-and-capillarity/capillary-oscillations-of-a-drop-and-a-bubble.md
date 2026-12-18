# Capillary oscillations of a drop and a bubble

A drop of liquid, or a bubble, held spherical by surface tension oscillates about that shape when disturbed. In the linearised theory each deformation by a spherical harmonic of degree $n \ge 2$ is a normal mode of oscillation, with a frequency fixed by the surface tension, the radius and the inertia of the fluids inside and outside.

Let $a > 0$, $\gamma > 0$ and $\rho, \rho' \ge 0$ with $\rho + \rho' > 0$. In the base state, an inviscid incompressible fluid of density $\rho$ fills the ball $|x| < a$ in $\mathbb R^3$ and another of density $\rho'$ fills $|x| > a$, both at rest and without gravity; the sphere $|x| = a$ carries surface tension $\gamma$, and the uniform pressures $p_0$ inside and $p_0'$ outside satisfy $p_0 - p_0' = 2\gamma/a$. Write $x = r\theta$ with $r = |x|$ and $\theta$ in the unit sphere $S^2$. Let $n \ge 2$ be an integer and $Y$ a real [spherical harmonic](../../../Analysis/harmonic-analysis/spherical-harmonics/README.md) of degree $n$, the restriction to $S^2$ of a real harmonic homogeneous polynomial of degree $n$ in three variables, with $Y \not\equiv 0$. Let $\sigma \ge 0$ and $\varepsilon \in \mathbb R$ be such that $\zeta = Y(\theta)\sin(\sigma t + \varepsilon)$ is not identically zero. In a small irrotational oscillation of amplitude $\delta$, to first order in $\delta$, the interface is $r = a + \delta\zeta(\theta, t)$, the velocity is $\delta\nabla\phi$ inside and $\delta\nabla\phi'$ outside, and the pressures are $p_0 - \delta\rho\,\partial\phi/\partial t$ inside and $p_0' - \delta\rho'\,\partial\phi'/\partial t$ outside, with the velocity potentials

$$\phi = A\,P(x)\cos(\sigma t + \varepsilon) \ (r < a), \qquad \phi' = A'\,r^{-n-1}Y(\theta)\cos(\sigma t + \varepsilon) \ (r > a)$$

for real constants $A$, $A'$, where $P$ is the harmonic homogeneous polynomial of degree $n$ whose restriction to $S^2$ is $Y$, so that $P(x) = r^nY(\theta)$ for $x \neq 0$. The first-order coefficients $\zeta$, $\phi$, $\phi'$ solve the linearised problem when

$$\Delta\phi = 0 \ (r < a), \qquad \Delta\phi' = 0 \ (r > a), \qquad \phi' \to 0 \ (r \to \infty),$$

$$\frac{\partial\zeta}{\partial t} = \frac{\partial\phi}{\partial r} = \frac{\partial\phi'}{\partial r} \quad (r = a), \qquad -\rho\frac{\partial\phi}{\partial t} + \rho'\frac{\partial\phi'}{\partial t} = \frac{(n-1)(n+2)\gamma}{a^2}\,\zeta \quad (r = a).$$

Then such constants $A$, $A'$ exist if and only if

$$\sigma^2 = \frac{(n-1)\,n\,(n+1)\,(n+2)\,\gamma}{\big((n+1)\rho + n\rho'\big)a^3} .$$

In particular, $\sigma^2 = (n-1)n(n+2)\gamma/(\rho a^3)$ for a drop surrounded by a medium of negligible density ($\rho' = 0$), and $\sigma^2 = (n-1)(n+1)(n+2)\gamma/(\rho' a^3)$ for a bubble of negligible density in a liquid ($\rho = 0$).

## Depends on

- [Spherical harmonics on the round sphere](../../../Analysis/harmonic-analysis/spherical-harmonics/README.md)

## Proof depends on

- [Spherical harmonics on the round sphere](../../../Analysis/harmonic-analysis/spherical-harmonics/README.md)

## Remarks

The source's claims beyond the statement above. The source obtains the pressure condition from the [Young–Laplace pressure jump](young-laplace-pressure-jump-across-a-curved-interface.md), computing the sum of the principal curvatures of the disturbed surface to first order in the displacement as the divergence of its unit normal, which gives $2/a$ plus $(n-1)(n+2)/a^2$ times the displacement for a mode of degree $n$ (Art. 275, Eqs. (5)–(9), pp. 474–475). It singles out the mode $n = 2$ of a drop, for which $\sigma^2 = 8\gamma/(\rho a^3)$; for water, with a surface tension of 74 dynes per centimetre, its frequency $\sigma/2\pi$ is about $3.87\,a^{-3/2}$ per second for a radius $a$ in centimetres, and a drop of radius about 2.47 cm therefore vibrates once per second (p. 475). Comparing a bubble whose interior density is neglected ($\rho = 0$) in a liquid of density $\rho'$ with a drop of that liquid surrounded by a medium whose density is neglected, at the same radius and surface tension, each mode with $n \ge 2$ of the bubble has the higher frequency, because the inertia of the motion is smaller (Art. 275, Eqs. (11)–(12), p. 475). The source credits the analysis to Rayleigh (loc. cit.) and to Webb, *Mess. of Math.* 9 (1880), 177 (footnote on p. 473). For two-dimensional oscillations of a long circular column of liquid of radius $a$, the motion being the same in every cross-section and the inertia of the surrounding fluid neglected, a deformation of the section by $\cos s\theta$ with $s$ a positive integer has $\sigma^2 = s(s^2 - 1)\gamma/(\rho a^3)$; for $s = 1$ the section is only displaced and the equilibrium is neutral, and for $s \ge 2$ the column is stable to such deformations, which the source connects with the circle having, among sections of a given area, the least perimeter and so the least surface energy per unit length (Art. 273, Eqs. (1)–(8), pp. 471–472); the minimal perimeter is the [isoperimetric inequality for Jordan curves](../../../Geometry/differential-geometry/curves-and-surfaces/plane-and-space-curves/isoperimetric-inequality/isoperimetric-inequality-for-jordan-curves.md).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition (Cambridge University Press, 1932), read in the first American edition (Dover Publications, New York, 1945), Chapter IX, Art. 275, "Oscillations of a liquid globe, and of a bubble", Eqs. (1)–(12), pp. 473–475, and Art. 273, Eqs. (1)–(8), pp. 471–472; [public-domain scan (Internet Archive)](https://archive.org/details/hydrodynamics00lamb).
