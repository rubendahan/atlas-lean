# Isotropic form of the triple velocity correlation

In homogeneous isotropic turbulence of an incompressible fluid, the triple velocity correlation, a priori a rank-three tensor function of the separation, is determined by one scalar function $A$ of the distance, and the longitudinal third-order structure function is $12A$.

Let $u$ be a homogeneous and isotropic random velocity field, with triple velocity correlation $C_{ij,k}$, third-order structure function $S_{ijk}$ and longitudinal third-order structure function $S_{LLL}$, as defined in [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md). Write $r = |\mathbf r|$ and $\hat{\mathbf r} = \mathbf r/r$ for $\mathbf r \neq 0$. Then:

1. $C_{ij,k}(\mathbf r) = C_{ji,k}(\mathbf r) = -C_{ij,k}(-\mathbf r)$ for every $\mathbf r$, and there are functions $A, B, D : (0, \infty) \to \mathbb R$ such that for every $\mathbf r \neq 0$

    $$C_{ij,k}(\mathbf r) = A(r)\,\delta_{ij}\hat r_k + B(r)\,(\delta_{ik}\hat r_j + \delta_{jk}\hat r_i) + D(r)\,\hat r_i\hat r_j\hat r_k .$$

2. $S_{ijk}(\mathbf r) = -2\big(C_{ij,k}(\mathbf r) + C_{ik,j}(\mathbf r) + C_{jk,i}(\mathbf r)\big)$ for every $\mathbf r$.

Suppose moreover that $C_{ij,k}$ is continuously differentiable on $\mathbb R^3 \setminus \{0\}$ and that for all $i, j$ the vector field $\mathbf r \mapsto (C_{ij,1}(\mathbf r), C_{ij,2}(\mathbf r), C_{ij,3}(\mathbf r))$ has zero [divergence](../../../Analysis/partial-differential-equations/singularity-formation-for-the-euler-equations/div.md) there, $\partial C_{ij,k}/\partial r_k = 0$ for $\mathbf r \neq 0$ (the form the incompressibility $\nabla\cdot u = 0$ at the point $\mathbf x_2$ takes for the correlation when the derivative may be taken inside the average), and that $C_{ij,k}$ is bounded on $\{\mathbf r : 0 < |\mathbf r| < \delta\}$ for some $\delta > 0$. Then $A$ is continuously differentiable on $(0, \infty)$, and:

3. $B = -\dfrac{1}{2r}\dfrac{d(r^2A)}{dr}$ and $3A + 2B + D = 0$, so that $D = rA' - A$ and, for $\mathbf r \neq 0$,

    $$C_{ij,k}(\mathbf r) = A\,\delta_{ij}\hat r_k - \tfrac12(rA' + 2A)(\delta_{ik}\hat r_j + \delta_{jk}\hat r_i) + (rA' - A)\,\hat r_i\hat r_j\hat r_k ,$$

    with $A$ and $A'$ evaluated at $r$.

4. For $\mathbf r \neq 0$,

    $$S_{ijk}(\mathbf r) = 2(A + rA')(\delta_{ij}\hat r_k + \delta_{ik}\hat r_j + \delta_{jk}\hat r_i) - 6(rA' - A)\,\hat r_i\hat r_j\hat r_k ,$$

    and in particular $S_{LLL}(\mathbf r) = 12A(r)$.

## Depends on

- [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md)
- [Divergence](../../../Analysis/partial-differential-equations/singularity-formation-for-the-euler-equations/div.md)
- [Continuous differentiability on a set](../../../Analysis/calculus-in-normed-spaces/smooth-maps/continuous-differentiability-on-a-set.md)

## Proof depends on

- [Integral of a derivative on an ordered interval](../../../Analysis/real-functions/integration/integral-of-a-derivative-on-an-ordered-interval.md)
- [Derivative of a product of functions with values in a normed algebra](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/derivative-of-a-product-in-a-normed-algebra.md)
- [Fréchet derivative of a composition](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/fr-chet-differentiability/composition.md)
- [Composition of continuously differentiable maps on sets](../../../Analysis/calculus-in-normed-spaces/smooth-maps/composition-on-sets.md)
- [Fréchet derivative of the norm at a nonzero point](../../../Analysis/hilbert-spaces/derivatives-of-the-norm/has-fderiv-at-norm.md)
- [Derivatives and integrals of power laws](../../../Analysis/real-functions/integration/elementary-derivatives-and-integrals/has-deriv-at-and-integral-power-law.md)
- [Additivity of the integral of integrable functions](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/additivity-of-the-integral/integral-add.md)
- [Homogeneity of the integral](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/additivity-of-the-integral/integral-smul.md)

## Remarks

The source's claims beyond the statement above. The odd parity of the triple correlation comes from its odd number of velocities (Section 6.3.2, p. 236). The source fixes the constant in $r^2(3A + 2B + D) = \text{const}$ by noting that the triple correlation vanishes at zero separation, since no invariant rank-three tensor has the required symmetry (p. 237), and it uses $S_{LLL}$ to represent the three-point function thereafter (p. 238).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 6.3.2, "The Structure of the Three-Point Function", the symmetries (6.30) and the three-function form, p. 236, the incompressibility relations (6.31)–(6.33) with their proof and the one-function form (6.34), p. 237, and the structure function in terms of the correlation, the form (6.35) and $S_{LLL} = 12A$, p. 238; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
