# Velocity correlation and structure functions of homogeneous isotropic turbulence

The statistics of a turbulent velocity field with no mean flow, at second and third order, are described by its two-point and triple velocity correlations and by the moments of its velocity differences, the structure functions; the components along and across the separation of the two points are the longitudinal and transverse functions.

Let $u(\mathbf x) = (u_1(\mathbf x), u_2(\mathbf x), u_3(\mathbf x))$, $\mathbf x \in \mathbb R^3$, be a random velocity field on $\mathbb R^3$ at a fixed time: a family of random vectors on one probability space, with average (expectation) $\langle\cdot\rangle$, such that $\langle|u(\mathbf x)|^3\rangle < \infty$ for every $\mathbf x$. Indices run over $\{1, 2, 3\}$ and repeated indices are summed. Call $u$ *homogeneous and isotropic* (in the sense used here: for its moments of order at most three that involve at most two locations) if $\langle u(\mathbf x)\rangle = 0$ for every $\mathbf x$ and there are functions $C_{ij}, C_{ij,k} : \mathbb R^3 \to \mathbb R$ such that:

- (homogeneity) for all $\mathbf x_1, \mathbf x_2 \in \mathbb R^3$, with $\mathbf r = \mathbf x_1 - \mathbf x_2$,

    $$\langle u_i(\mathbf x_1)\,u_j(\mathbf x_2)\rangle = C_{ij}(\mathbf r), \qquad \langle u_i(\mathbf x_1)\,u_j(\mathbf x_1)\,u_k(\mathbf x_2)\rangle = C_{ij,k}(\mathbf r);$$

- (isotropy, reflections included) for every orthogonal matrix $R \in O(3)$ and every $\mathbf r \in \mathbb R^3$,

    $$C_{ij}(R\mathbf r) = R_{ia}R_{jb}\,C_{ab}(\mathbf r), \qquad C_{ij,k}(R\mathbf r) = R_{ia}R_{jb}R_{kc}\,C_{ab,c}(\mathbf r).$$

$C_{ij}$ is the *two-point velocity correlation* and $C_{ij,k}$ the *triple velocity correlation*: two of its velocities are taken at $\mathbf x_1$ and the third at $\mathbf x_2$, and the comma does not denote a derivative. For such a field define:

1. the *kinetic energy per unit mass* $E = \frac12\langle|u(\mathbf x)|^2\rangle = \frac12 C_{ii}(0)$;
2. the *second- and third-order structure functions*, for any $\mathbf x_1, \mathbf x_2$ with $\mathbf x_1 - \mathbf x_2 = \mathbf r$ (by homogeneity the averages depend only on $\mathbf r$),

    $$S_{ij}(\mathbf r) = \big\langle (u_i(\mathbf x_1) - u_i(\mathbf x_2))(u_j(\mathbf x_1) - u_j(\mathbf x_2))\big\rangle,$$

    $$S_{ijk}(\mathbf r) = \big\langle (u_i(\mathbf x_1) - u_i(\mathbf x_2))(u_j(\mathbf x_1) - u_j(\mathbf x_2))(u_k(\mathbf x_1) - u_k(\mathbf x_2))\big\rangle;$$

3. for $\mathbf r \neq 0$, with $r = |\mathbf r|$ and unit vector $\hat{\mathbf r} = \mathbf r/r$, the *longitudinal* and *transverse correlation functions*

    $$C_{LL}(\mathbf r) = \hat r_i\hat r_j\,C_{ij}(\mathbf r), \qquad C_{TT}(\mathbf r) = \tfrac12(\delta_{ij} - \hat r_i\hat r_j)\,C_{ij}(\mathbf r),$$

    the longitudinal and transverse structure functions $S_{LL}(\mathbf r) = \hat r_i\hat r_j\,S_{ij}(\mathbf r)$ and $S_{TT}(\mathbf r) = \frac12(\delta_{ij} - \hat r_i\hat r_j)\,S_{ij}(\mathbf r)$, and the *longitudinal third-order structure function* $S_{LLL}(\mathbf r) = \hat r_i\hat r_j\hat r_k\,S_{ijk}(\mathbf r)$.

For a field that also depends on time $t$, all these functions are taken at each fixed $t$ and written $C_{ij}(\mathbf r; t)$, $E(t)$, and so on.

## Depends on

- [Real $n$-space with the Euclidean norm](../../../Analysis/function-spaces/radial-sobolev-embedding/rn.md)
- [Probability measure](../../../Probability/foundations/probability-measures/is-probability-measure.md)
- [Expected value of a random variable](../../../Probability/foundations/laws-of-random-variables-and-identical-distribut/expectation/expectation-random-variable.md)

## Proof depends on

- [Hölder's inequality for functions with values in $[0, \infty]$](../../../MeasureTheory/lp-spaces/h-lder-and-minkowski-inequalities-for-integrals/h-lder-s-inequality/lintegral-mul-le-lp-mul-lq.md)
- [Additivity of the integral of integrable functions](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/additivity-of-the-integral/integral-add.md)
- [Homogeneity of the integral](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/additivity-of-the-integral/integral-smul.md)
- [Integrability of a finite pointwise sum](../../../MeasureTheory/integration/integrability-of-sums-and-constant-multiples/integrable-finset-sum.md)
- [Integrability of a constant left multiple](../../../MeasureTheory/integration/integrability-of-sums-and-constant-multiples/integrable-const-mul.md)

## Remarks

The source's claims beyond the statement above. The source sets the mean flow to zero, so that the fluctuation is the whole velocity, and calls the resulting setting, in which no point or direction is statistically preferred, homogeneous and isotropic turbulence; it suggests that the analysis also applies locally to a flow with a mean flow, in a frame moving with the local mean velocity (Section 6.3, p. 231). With no mean flow, as here, the velocity is its own fluctuation, so the correlation at coincident points, $C_{ij}(0) = \langle u_i(\mathbf x)u_j(\mathbf x)\rangle$, is the [Reynolds stress](../ensemble-averaged-momentum-the-exact-mean-moment/reynolds-stress.md) per unit density, the one-point covariance of the velocity fluctuations, and by homogeneity it does not depend on the point (p. 231); for a flow with a mean, the Reynolds stress per unit density is the covariance of the fluctuation $u - \langle u\rangle$ instead. The longitudinal and transverse functions $C_{LL}$, $C_{TT}$, $S_{LL}$ and $S_{TT}$ depend on $\mathbf r$ only through $r$ and are the coefficients of the decomposition of $C_{ij}$ and $S_{ij}$ along and across $\hat{\mathbf r}$ ((6.17), (6.21), pp. 231–233; see [Isotropic form of the two-point velocity correlation](isotropic-form-of-the-two-point-velocity-correlation.md)), and for an incompressible flow $S_{LLL}$ is $12A(r)$, a function of $r$ alone (p. 238; see [Isotropic form of the triple velocity correlation](isotropic-form-of-the-triple-velocity-correlation.md), which states the conditions), so these functions are written with the argument $r$. The averages of Chapter 6 are introduced as time averages, and the source says that ensemble, space and time averages are expected, without proof, to agree, which it calls the ergodic hypothesis (Section 6.1, p. 220).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 6.1, "Mean Flow", averages and the ergodic hypothesis, p. 220; Section 6.3, "Velocity Correlations", the correlation function, the energy $E$, the structure function (6.20) and its longitudinal and transverse parts, pp. 231–233; Section 6.3.2, "The Structure of the Three-Point Function", the triple correlation, the third-order structure function and its longitudinal part, pp. 236–238; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
