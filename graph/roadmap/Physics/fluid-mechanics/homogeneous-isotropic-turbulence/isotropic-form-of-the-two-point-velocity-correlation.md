# Isotropic form of the two-point velocity correlation

In homogeneous isotropic turbulence the two-point velocity correlation is a symmetric, even tensor function of the separation that is fixed by two scalar functions of the distance, the longitudinal and transverse correlations; at zero separation it is a multiple of the identity fixed by the kinetic energy, and the second-order structure function has the same form.

Let $u$ be a homogeneous and isotropic random velocity field, with two-point correlation $C_{ij}$, kinetic energy per unit mass $E$, second-order structure function $S_{ij}$, and longitudinal and transverse functions $C_{LL}, C_{TT}, S_{LL}, S_{TT}$, all as defined in [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md). Write $r = |\mathbf r|$ and $\hat{\mathbf r} = \mathbf r/r$ for $\mathbf r \neq 0$. Then:

1. $C_{ij}(\mathbf r) = C_{ji}(\mathbf r) = C_{ij}(-\mathbf r)$ for every $\mathbf r \in \mathbb R^3$.
2. $C_{LL}(\mathbf r)$ and $C_{TT}(\mathbf r)$ depend only on $r$, and, writing $C_{LL}(r)$ and $C_{TT}(r)$ for these functions of $r > 0$, for every $\mathbf r \neq 0$

    $$C_{ij}(\mathbf r) = C_{TT}(r)\,(\delta_{ij} - \hat r_i\hat r_j) + C_{LL}(r)\,\hat r_i\hat r_j .$$

3. At zero separation, $C_{ij}(0) = \frac23 E\,\delta_{ij}$.
4. For every $\mathbf r$, $S_{ij}(\mathbf r) = 2C_{ij}(0) - 2C_{ij}(\mathbf r) = \frac43E\,\delta_{ij} - 2C_{ij}(\mathbf r)$; in particular $S_{ij}(0) = 0$. For $\mathbf r \neq 0$, $S_{LL}$ and $S_{TT}$ depend only on $r$,

    $$S_{ij}(\mathbf r) = S_{TT}(r)\,(\delta_{ij} - \hat r_i\hat r_j) + S_{LL}(r)\,\hat r_i\hat r_j, \qquad S_{LL} = \tfrac43E - 2C_{LL}, \qquad S_{TT} = \tfrac43E - 2C_{TT}.$$

## Depends on

- [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md)

## Proof depends on

- [Additivity of the integral of integrable functions](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/additivity-of-the-integral/integral-add.md)
- [Homogeneity of the integral](../../../MeasureTheory/integration/nonnegative-lebesgue-integral/additivity-of-the-integral/integral-smul.md)

## Remarks

The source's claims beyond the statement above. At zero separation the correlation has the form that the [Boussinesq closure of the Reynolds stress](../ensemble-averaged-momentum-the-exact-mean-moment/modeled-reynolds-stress.md) takes when the mean flow vanishes, with $E$ the turbulent kinetic energy per unit mass; the source contrasts the two: the closure is postulated, while here the form is forced because the identity is the only symmetric invariant two-tensor available (Section 6.3, p. 232). The incompressibility of the flow ties the longitudinal and transverse functions together, by the [von Kármán relation](von-karman-relation.md) (p. 232).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 6.3, "Velocity Correlations", the decomposition (6.17) and its parity symmetry, p. 231, the value (6.18) at zero separation and the structure function (6.20) in terms of the correlation, p. 232, and the longitudinal and transverse structure functions (6.21), p. 233; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
