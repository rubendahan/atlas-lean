# Young–Laplace pressure jump across a curved interface

The interface between two immiscible fluids acts as a membrane under a uniform tension. If every piece of it is held in balance by the tension along its edge and the pressures on its two faces, the pressure jumps across it by the surface tension times the sum of its principal curvatures; inside a drop or a bubble the pressure is higher.

Let $\gamma > 0$. Let $S \subset \mathbb R^3$ be a smooth oriented surface separating two fluids, with unit normal field $n$ pointing from fluid 1 into fluid 2, and let $p_1, p_2 : S \to \mathbb R$ be continuous, the pressures that fluid 1 and fluid 2 exert on $S$. Let $H : S \to \mathbb R$ be the mean curvature of $S$ with respect to $n$, the sum (not the average) of the two principal curvatures: near each point, $H$ is the mean curvature of the level set of a local defining function $\rho$ of $S$ with $\nabla\rho/|\nabla\rho| = n$ on $S$, as on [the mean curvature of a level set](../../../Geometry/differential-geometry/curves-and-surfaces/surfaces-and-hypersurfaces/curvature-of-hypersurfaces/curvature-of-regular-level-sets/level-set-mean-curvature.md). With this sign, a principal curvature is positive when its centre of curvature lies on the side of fluid 1, and a sphere of radius $a$ with fluid 1 inside has $H = 2/a$.

Suppose that every piece of the interface is in equilibrium under the surface tension $\gamma$ and the two pressures: for every compact region $\Sigma \subset S$ bounded by a smooth simple closed curve $\partial\Sigma$,

$$\gamma\oint_{\partial\Sigma}\nu\,ds + \int_\Sigma (p_1 - p_2)\,n\,dA = 0,$$

where $\nu$ is the unit vector at the points of $\partial\Sigma$ that is tangent to $S$, normal to $\partial\Sigma$ and points out of $\Sigma$, $ds$ is arc length on $\partial\Sigma$ and $dA$ is area on $S$. Then at every point of $S$

$$p_1 - p_2 = \gamma H .$$

## Depends on

- [Mean curvature of a level set](../../../Geometry/differential-geometry/curves-and-surfaces/surfaces-and-hypersurfaces/curvature-of-hypersurfaces/curvature-of-regular-level-sets/level-set-mean-curvature.md)

## Proof depends on

- [Stokes’ theorem for a smooth manifold with boundary](../../../Geometry/differential-geometry/differentiable-manifolds/differential-forms-and-integration/stokes-theorem-on-manifolds-with-boundary/stokes-for-a-smooth-manifold-with-boundary.md)

## Remarks

The source's claims beyond the statement above. The tension acting across a line in the interface depends only on the two fluids and on the temperature; it is about 74 dynes per centimetre for water against air at 20 °C, falls slowly as the temperature rises, and is about 540 for mercury against air (Lamb, Art. 265, p. 455). Equivalently, the free energy of the system contains the surface tension times the area of the interface, so that in stable equilibrium the interface shrinks as far as the other constraints allow (Art. 265, pp. 455–456). The jump formula follows from resolving along the normal the forces on a small element of the interface bounded by lines of curvature (Art. 265, p. 456). For a slightly disturbed plane interface $y = \eta(x, t)$, with pressure $p$ on the side $y < 0$ and $p'$ on the other, the condition becomes $p - p' + \gamma\,\partial^2\eta/\partial x^2 = 0$ at $y = 0$ to first order (Art. 266, Eq. (5), p. 457), and Tong uses the same linearised form, $P - P_0 = -\gamma\nabla^2\eta$, for a surface $z = \eta(x, y, t)$ with the liquid below (Tong, Section 4.1.3, Eq. (4.20), p. 122). For a section of a cylinder that differs slightly from the circle $r = a$, the curvature is $1/a - (\zeta + \partial^2\zeta/\partial\theta^2)/a^2$ to first order (Lamb, Art. 273, Eq. (6), p. 471), and a circular liquid column of radius $R_0$ with zero pressure outside has the uniform pressure $\gamma/R_0$ inside (Tong, Section 5.2, Eq. (5.12), p. 192). In Maxwell's history of the subject, Young founded the theory of capillarity on surface tension in 1804, in an essay printed in 1805, and gave reasons why the force pulling a surface particle toward the centre of curvature is proportional to the sum of the curvatures of two perpendicular normal sections; Laplace, in 1806, derived from molecular attraction a pressure inside the liquid of the same form, a constant plus a multiple of that sum (Maxwell, pp. 545–546).

## Sources

- H. Lamb, *Hydrodynamics*, 6th edition (Cambridge University Press, 1932), read in the first American edition (Dover Publications, New York, 1945), Chapter IX, Art. 265, "Capillarity. Surface-condition", pp. 455–456, Art. 266, Eq. (5), p. 457, and Art. 273, Eqs. (6)–(7), p. 471; [public-domain scan (Internet Archive)](https://archive.org/details/hydrodynamics00lamb).
- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 4.1.3, "Surface Tension", Eq. (4.20), p. 122, and Section 5.2, Eq. (5.12), p. 192; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
- J. C. Maxwell, "Capillary Action", *Encyclopaedia Britannica*, 9th edition, reprinted in *The Scientific Papers of James Clerk Maxwell*, Vol. II (Cambridge University Press, 1890), pp. 541–591, historical introduction, pp. 545–546; [public-domain scan (Internet Archive)](https://archive.org/details/scientificpapers02maxwuoft).
