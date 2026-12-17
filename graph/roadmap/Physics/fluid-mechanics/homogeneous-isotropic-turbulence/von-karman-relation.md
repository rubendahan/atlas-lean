# Von Kármán relation between the longitudinal and transverse correlations

In homogeneous isotropic turbulence of an incompressible fluid, the transverse velocity correlation is determined by the longitudinal one: $C_{TT} = C_{LL} + \frac r2 C_{LL}'$, and the same relation holds between the longitudinal and transverse structure functions.

Let $u$ be a homogeneous and isotropic random velocity field with two-point correlation $C_{ij}$, and let $C_{LL}, C_{TT}, S_{LL}, S_{TT}$ be its longitudinal and transverse correlation and structure functions, functions of $r = |\mathbf r| > 0$ by [Isotropic form of the two-point velocity correlation](isotropic-form-of-the-two-point-velocity-correlation.md). Suppose that $C_{ij}$ is continuously differentiable on $\mathbb R^3 \setminus \{0\}$ and that for $j = 1, 2, 3$ the vector field $\mathbf r \mapsto (C_{1j}(\mathbf r), C_{2j}(\mathbf r), C_{3j}(\mathbf r))$ has zero [divergence](../../../Analysis/partial-differential-equations/singularity-formation-for-the-euler-equations/div.md) there,

$$\frac{\partial C_{ij}}{\partial r_i}(\mathbf r) = 0 \qquad (\mathbf r \neq 0,\ j = 1, 2, 3),$$

which is the form the incompressibility $\nabla\cdot u = 0$ takes for the correlation when the derivative may be taken inside the average. Then $C_{LL}$ and $C_{TT}$ are continuously differentiable on $(0, \infty)$, and for every $r > 0$

$$C_{TT}(r) = C_{LL}(r) + \frac r2\,C_{LL}'(r), \qquad S_{TT}(r) = S_{LL}(r) + \frac r2\,S_{LL}'(r).$$

## Depends on

- [Velocity correlation and structure functions of homogeneous isotropic turbulence](velocity-correlation-and-structure-functions.md)
- [Isotropic form of the two-point velocity correlation](isotropic-form-of-the-two-point-velocity-correlation.md)
- [Divergence](../../../Analysis/partial-differential-equations/singularity-formation-for-the-euler-equations/div.md)

## Proof depends on

None.

## Remarks

The source's claims beyond the statement above. The source applies the relation in the inertial range, where the [Kolmogorov 1941 hypotheses](kolmogorov-1941-hypotheses-on-the-inertial-range.md) lead it to expect structure functions proportional to $r^{2/3}$, and concludes that $S_{TT} = \frac43 S_{LL}$ there; the relation gives this ratio wherever $S_{LL}$ is exactly a constant multiple of $r^{2/3}$ on an interval. The source warns that the $r^{2/3}$ scaling is not exact, although it expects it to be a fair approximation (Section 6.3, p. 233).

## Sources

- D. Tong, *Fluid Mechanics*, University of Cambridge lecture notes, PDF version dated 10 June 2026, Section 6.3, "Velocity Correlations", the incompressibility condition on the correlation and the von Kármán relation (6.19), p. 232, and the same relation for the structure function, p. 233; [lecture notes (PDF)](https://www.damtp.cam.ac.uk/user/tong/fluids/fluids.pdf).
