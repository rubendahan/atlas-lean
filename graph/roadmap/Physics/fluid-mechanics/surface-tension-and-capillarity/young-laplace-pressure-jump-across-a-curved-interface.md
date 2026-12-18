# Young–Laplace pressure jump across a curved interface

In the model this topic assumes, the interface between two immiscible fluids acts as a membrane under a tension that is uniform along it. If each small piece of it with sides along lines of curvature is held in balance, along the normal, by the tension along its edge and the pressures on its two faces, then the pressure jumps across the interface by the surface tension times the sum of its principal curvatures; inside a spherical drop or bubble the pressure is higher.

Let $\gamma > 0$. Let $S \subset \mathbb R^3$ be a smooth oriented surface separating two fluids, with unit normal field $n$ pointing from fluid 1 into fluid 2, and let $p_1, p_2 : S \to \mathbb R$ be continuous, the pressures that fluid 1 and fluid 2 exert on $S$. Let $H : S \to \mathbb R$ be the mean curvature of $S$ with respect to $n$, the sum (not the average) of the two principal curvatures: near each point, $H$ is the mean curvature of the level set of a local defining function $\rho$ of $S$ with $\nabla\rho/|\nabla\rho| = n$ on $S$, as on [the mean curvature of a level set](../../../Geometry/differential-geometry/curves-and-surfaces/surfaces-and-hypersurfaces/curvature-of-hypersurfaces/curvature-of-regular-level-sets/level-set-mean-curvature.md). With this sign, a principal curvature is positive when its centre of curvature lies on the side of fluid 1, and a sphere of radius $a$ with fluid 1 inside has $H = 2/a$.

The interface carries the uniform tension $\gamma$: across an element $ds$ of a curve drawn on $S$, the part of $S$ on one side of the curve pulls the part on the other side with the force $\gamma\nu\,ds$, where $\nu$ is the unit vector tangent to $S$, normal to the curve and pointing toward the pulling side. Let $x_0 \in S$, and let $X : (-\delta, \delta)^2 \to S$, with $\delta > 0$, be a smooth parametrisation of a neighbourhood of $x_0$ in $S$ with $X(0, 0) = x_0$ whose coordinate curves are [lines of curvature](../../../Geometry/differential-geometry/curves-and-surfaces/surfaces-and-hypersurfaces/curvature-of-hypersurfaces/principal-curves.md): at every point, $\partial X/\partial u$ and $\partial X/\partial v$ point in principal directions. Such a chart exists near every point where the two principal curvatures differ; at a point with no such chart, the statement below says nothing. For $0 < h < \delta$ let $R_h = X([0, h]^2)$, a small curvilinear rectangle whose four edges $E_1, \dots, E_4$, the images of the four sides of the square, are arcs of lines of curvature, and let

$$F(h) = \gamma\sum_{j=1}^{4}\int_{E_j}\nu\,ds + \int_{R_h}(p_1 - p_2)\,n\,dA$$

be the force on $R_h$ from the tension along its edges and the pressures on its faces, where at each point of an edge $E_j$ other than its two end points, $\nu$ is the unit vector that is tangent to $S$, normal to $E_j$ and points out of $R_h$, $ds$ is arc length and $dA$ is area on $S$. Suppose that the normal component of this force vanishes to the order of the area of the element:

$$\lim_{h \to 0}\frac{n(x_0)\cdot F(h)}{\operatorname{area}(R_h)} = 0 .$$

Then

$$p_1(x_0) - p_2(x_0) = \gamma H(x_0) .$$

## Depends on

- [Following the two principal directions](../../../Geometry/differential-geometry/curves-and-surfaces/surfaces-and-hypersurfaces/curvature-of-hypersurfaces/principal-curves.md)
- [Mean curvature of a level set](../../../Geometry/differential-geometry/curves-and-surfaces/surfaces-and-hypersurfaces/curvature-of-hypersurfaces/curvature-of-regular-level-sets/level-set-mean-curvature.md)

## Proof depends on

- [Green's theorem](../../../Analysis/real-functions/multivariable-calculus/greens-theorem.md)
- [Surface divergence](../../../Biology/pattern-formation/turing-patterns-and-diffusion-driven-instability/surface-divergence.md)

## Remarks

The source's claims beyond the statement above. Lamb takes the tension per unit length of a line drawn on the interface to be fixed by the pair of fluids in contact and by their temperature: about 74 dynes per centimetre for water against air at 20 °C, a little less at higher temperatures, and about 540 for mercury against air (Lamb, Art. 265, p. 455). Equivalently, the free energy of the system includes the surface tension times the area of the interface; the source takes stable equilibrium to mean that the free energy is a minimum, that is, no larger than at the nearby configurations the problem admits, for changes at constant temperature with heat free to pass in or out; the surface term then makes the interface tend to contract, as far as the rest of the problem permits (Art. 265, pp. 455–456, and the footnote on p. 456). Lamb obtains the jump from the normal components of the forces on a small rectangular piece of the film whose sides follow the principal directions, and refers to texts on hydrostatics for the details (Art. 265, p. 456). For a nearly flat interface $y = \eta(x, t)$, with pressure $p$ on the side $y < 0$ and $p'$ on the other, he writes the condition to first order as $p - p' + \gamma\,\partial^2\eta/\partial x^2 = 0$ at $y = 0$, and observes that it follows from the general jump formula (Art. 266, Eq. (5), p. 457); Tong uses the corresponding small-slope form $P - P_0 = -\gamma\nabla^2\eta$ for a surface $z = \eta(x, y, t)$ above a liquid (Tong, Section 4.1.3, Eq. (4.20), p. 122). For a closed plane curve $r = a + \zeta(\theta)$ close to a circle centred at the origin, the curvature is $1/a - (\zeta + \partial^2\zeta/\partial\theta^2)/a^2$ to first order (Lamb, Art. 273, Eq. (6), p. 471), and a circular liquid column of radius $R_0$ at rest, with gravity neglected and zero pressure outside, has the uniform pressure $\gamma/R_0$ inside (Tong, Section 5.2, Eq. (5.12), p. 192). In Maxwell's historical account, Young made surface tension the basis of his account of capillarity in 1804, in an essay printed in 1805, and gave reasons why a particle at a curved surface is drawn toward the concave side, with a strength proportional to the total of the curvatures of two perpendicular normal sections; Laplace, in 1806, found by adding up molecular attractions a pressure inside the liquid equal to a constant plus a multiple of that total (Maxwell, pp. 545–546).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition (Cambridge University Press, 1932), read in the first American edition (Dover Publications, New York, 1945), Chapter IX, Art. 265, "Capillarity. Surface-condition", pp. 455–456, Art. 266, Eq. (5), p. 457, and Art. 273, Eqs. (6)–(7), p. 471; [public-domain scan (Internet Archive)](https://archive.org/details/hydrodynamics00lamb).
- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 4.1.3, "Surface Tension", Eq. (4.20), p. 122, and Section 5.2, Eq. (5.12), p. 192; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
- J. C. Maxwell, "Capillary Action", *Encyclopaedia Britannica*, 9th edition, reprinted in *The Scientific Papers of James Clerk Maxwell*, Vol. II (Cambridge University Press, 1890), pp. 541–591, historical introduction, pp. 545–546; [public-domain scan (Internet Archive)](https://archive.org/details/scientificpapers02maxwuoft).
