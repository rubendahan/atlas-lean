# Hele-Shaw flow has a velocity potential proportional to the pressure and no circulation

Between two close parallel plates, a slow viscous flow driven by a pressure that varies only along the plates has a parabolic profile across the gap, and its velocity along the plates at each height is the gradient of a multiple of the pressure, so that its circulation around every closed curve, in particular around an obstacle, is zero.

Let $h > 0$ and $\mu > 0$, let $\Omega \subseteq \mathbb R^2$ be open, and let $P \in C^2(\Omega)$ be real-valued. In the gap $\Omega \times [0, h]$ between the plates $z = 0$ and $z = h$ define the Hele-Shaw velocity field

$$u = \frac{z(z - h)}{2\mu}\,\frac{\partial P}{\partial x}, \qquad v = \frac{z(z - h)}{2\mu}\,\frac{\partial P}{\partial y}, \qquad w = 0,$$

with the pressure $P(x, y)$ independent of $z$. Then:

1. $u$, $v$ and $w$ vanish on $z = 0$ and on $z = h$, and in $\Omega \times (0, h)$

    $$\mu\,\frac{\partial^2 u}{\partial z^2} = \frac{\partial P}{\partial x}, \qquad \mu\,\frac{\partial^2 v}{\partial z^2} = \frac{\partial P}{\partial y}, \qquad \frac{\partial P}{\partial z} = 0,$$

    which are the Stokes equations without the in-plane second derivatives of the velocity.
2. For each $z \in [0, h]$, the velocity $(u, v)$ at height $z$ is the gradient on $\Omega$ of $\phi_z = z(z - h)P/(2\mu)$, and the velocity averaged across the gap is

    $$(\bar u, \bar v) = \frac{1}{h}\int_0^h (u, v)\,dz = -\frac{h^2}{12\mu}\,\nabla P .$$

3. For every closed piecewise $C^1$ curve $\gamma$ in $\Omega$ and every $z \in [0, h]$, the circulation $\oint_\gamma (u\,dx + v\,dy)$ of the velocity at height $z$ is zero.

## Depends on

- [Partial derivative along a coordinate axis](../../../Analysis/real-functions/multivariable-calculus/partial-derivatives-and-symmetry-of-mixed-partia/partial-deriv.md)

## Proof depends on

- [Integral of a derivative on an ordered interval](../../../Analysis/real-functions/integration/integral-of-a-derivative-on-an-ordered-interval.md)

## Remarks

The source's claims beyond the statement above. Tong assumes the gap to be far narrower than any other length in the problem, so that derivatives across the gap dominate and the pressure gradient alone balances them; the profile across the gap is then that of Poiseuille flow (Section 3.4.4, p. 89), the profile of [The Reynolds equation from the lubrication approximation](../thin-film-lubrication/the-reynolds-equation-from-the-lubrication-approximation.md) when neither wall moves. He identifies the in-plane flow with the two-dimensional potential flow of his Section 2.4, so that a cylinder spanning the gap, perpendicular to the plates, is passed by the potential flow around a cylinder of his Eq. (2.34). In his words the irony is that very viscous fluid between plates realises the inviscid potential flows, which a fluid at high Reynolds number does not because of its boundary layers. Since the pressure is single-valued, Hele-Shaw flows cannot include the circulating flows that give an obstacle lift (p. 90). Lamb, for an obstacle that fills the gap, finds the streamlines to agree with those of frictionless planar flow past a cylinder of the same cross-section, except within a distance comparable to the gap from the obstacle, where the viscous fluid cannot slip along its edge; bringing the plates closer makes the two patterns as close as one likes, which he credits to Stokes (Art. 330, p. 582). Allowing a moving wall and a slowly varying gap, he obtains from the same formulas the theory of lubrication (Art. 330a, p. 583), the subject of [thin-film lubrication](../thin-film-lubrication/README.md).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 3.4.4, "Hele-Shaw Flow", pp. 89–90; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
- H. Lamb, *Hydrodynamics*, 6th edition, Cambridge University Press, 1932, read in the Dover reprint of the sixth edition (New York, 1945), Art. 330, Eqs. (5)–(8), p. 582; [scan at the Internet Archive](https://archive.org/details/hydrodynamics00lamb).
