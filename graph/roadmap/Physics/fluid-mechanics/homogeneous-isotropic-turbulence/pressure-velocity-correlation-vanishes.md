# The pressure–velocity correlation of isotropic incompressible turbulence vanishes

In homogeneous isotropic turbulence of an incompressible fluid, the average of the product of the velocity at one point and the pressure at another vanishes, provided it stays bounded as the two points merge.

Let $u$ be a random velocity field and $P$ a random pressure field on $\mathbb R^3$ at a fixed time, defined on one probability space with average $\langle\cdot\rangle$, such that each product $u_i(\mathbf x_1)P(\mathbf x_2)$ is integrable. Suppose that:

- (homogeneity) there is a function $B : \mathbb R^3 \to \mathbb R^3$ with $\langle u_i(\mathbf x_1)\,P(\mathbf x_2)\rangle = B_i(\mathbf x_1 - \mathbf x_2)$ for all $\mathbf x_1, \mathbf x_2 \in \mathbb R^3$ and $i = 1, 2, 3$;
- (isotropy, reflections included) $B(R\mathbf r) = R\,B(\mathbf r)$ for every $R \in O(3)$ and every $\mathbf r \in \mathbb R^3$;
- (incompressibility) $B$ is continuously differentiable on $\mathbb R^3 \setminus \{0\}$ and has zero [divergence](../../../Analysis/partial-differential-equations/singularity-formation-for-the-euler-equations/div.md) there, $\partial B_i/\partial r_i = 0$, which is the form $\nabla\cdot u = 0$ takes for the correlation when the derivative may be taken inside the average;
- (finiteness at coincidence) $B$ is bounded on $\{\mathbf r : 0 < |\mathbf r| < \delta\}$ for some $\delta > 0$.

Then $B \equiv 0$: $\langle u_i(\mathbf x_1)\,P(\mathbf x_2)\rangle = 0$ for all $\mathbf x_1, \mathbf x_2 \in \mathbb R^3$ and $i = 1, 2, 3$.

## Depends on

- [Real $n$-space with the Euclidean norm](../../../Analysis/function-spaces/radial-sobolev-embedding/rn.md)
- [Probability measure](../../../Probability/foundations/probability-measures/is-probability-measure.md)
- [Expected value of a random variable](../../../Probability/foundations/laws-of-random-variables-and-identical-distribut/expectation/expectation-random-variable.md)
- [Divergence](../../../Analysis/partial-differential-equations/singularity-formation-for-the-euler-equations/div.md)
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md)

## Proof depends on

- [Integral of a derivative on an ordered interval](../../../Analysis/real-functions/integration/integral-of-a-derivative-on-an-ordered-interval.md)
- [Derivative of a product of functions with values in a normed algebra](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/derivative-of-a-product-in-a-normed-algebra.md)
- [Fréchet derivative of a composition](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/fr-chet-differentiability/composition.md)
- [Composition of continuously differentiable maps on sets](../../../Analysis/calculus-in-normed-spaces/smooth-maps/composition-on-sets.md)
- [Fréchet derivative of the norm at a nonzero point](../../../Analysis/hilbert-spaces/derivatives-of-the-norm/has-fderiv-at-norm.md)
- [Derivatives and integrals of power laws](../../../Analysis/real-functions/integration/elementary-derivatives-and-integrals/has-deriv-at-and-integral-power-law.md)

## Remarks

The source's claims beyond the statement above. The source uses the result to drop the two pressure terms from the evolution equation of the two-point velocity correlation, the step that leads to the [von Kármán–Howarth equation](von-karman-howarth-equation.md) (Section 6.3.1, pp. 233–234).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 6.3.1, "Navier-Stokes for Correlation Functions", the claim that the pressure terms vanish and its proof, p. 234; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
