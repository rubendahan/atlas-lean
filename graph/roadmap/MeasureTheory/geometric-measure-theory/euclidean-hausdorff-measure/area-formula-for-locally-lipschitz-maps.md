# Area formula for locally Lipschitz maps

This node covers the area formula, which computes the Hausdorff measure of the image of a Lipschitz map, counted with multiplicity, as the integral of its Jacobian. Let $n \le m$ be positive integers, let $U \subseteq \mathbb R^n$ be open, and let $f : U \to \mathbb R^m$ be locally Lipschitz, that is, Lipschitz on each closed ball contained in $U$. At each point $x$ where $f$ is differentiable, which is almost every point of $U$ by Rademacher's theorem, put

$$J_f(x) = \sqrt{\det\big(Df(x)^{\mathsf T} Df(x)\big)} = \sqrt{\det\big(\partial_i f(x) \cdot \partial_j f(x)\big)_{i, j = 1}^{n}},$$

and put $J_f(x) = 0$ at the other points of $U$, which form a Lebesgue-null set.

Write $\mathcal L^n$ for Lebesgue measure on $\mathbb R^n$ and $\mathcal H^n$ for the normalized $n$-dimensional Hausdorff measure on $\mathbb R^m$. Measurability is Carathéodory's: a set $E \subseteq \mathbb R^m$ is $\mathcal H^n$-measurable when $\mathcal H^n(S) = \mathcal H^n(S \setminus E) + \mathcal H^n(S \cap E)$ for every $S \subseteq \mathbb R^m$. These sets form a σ-algebra containing the Borel sets, on which $\mathcal H^n$ is a measure, and the Lebesgue measurable sets are those of $\mathcal L^n$ in the same sense. The node's claim is that for every Lebesgue measurable set $A \subseteq U$ the number of points of $A \cap f^{-1}(y)$, a value in $\{0, 1, 2, \dots\} \cup \{\infty\}$, is an $\mathcal H^n$-measurable function of $y \in \mathbb R^m$, and

$$\int_A J_f\, d\mathcal L^n = \int_{\mathbb R^m} \#\big(A \cap f^{-1}(y)\big)\, d\mathcal H^n(y),$$

both integrals being lower Lebesgue integrals of nonnegative functions, with values in $[0, \infty]$, the right-hand one with respect to $\mathcal H^n$ on the σ-algebra of $\mathcal H^n$-measurable sets.

In particular $\int_A J_f\, d\mathcal L^n = \mathcal H^n(f(A))$ when $f$ is injective on $A$.

## Depends on

- [Fréchet derivative at a point](../../../Analysis/calculus-in-normed-spaces/frechet-derivatives/derivative-at-a-point.md)
- [Partial derivative on Euclidean coordinate space](../../../Probability/stochastic-calculus/fokker-planck-equation/pderiv.md)
- [Determinant of a linear map](../../../LinearAlgebra/determinants-and-matrix-identities/determinants-of-linear-maps/determinant-of-a-linear-map/det.md)
- [Normalized Hausdorff measure](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/riemannian-volume/normalized-hausdorff-measure.md)
- [Carathéodory measurable set](../../measures/carath-odory-measurability-for-outer-measures/carath-odory-measurable-sets/is-caratheodory.md): the $\mathcal H^n$-measurable and Lebesgue measurable sets.
- [Borel sets are Carathéodory measurable for a metric outer measure](../hausdorff-measure/borel-sets-and-metric-outer-measures/borel-le-caratheodory.md): the Borel sets are $\mathcal H^n$-measurable, as the statement says.
- [Lower Lebesgue integral](../../integration/nonnegative-lebesgue-integral/lebesgue-integral/lintegral.md)

## Proof depends on

- [Hausdorff measure on Euclidean space](hausdorff-measure-eq-smul-volume.md) and [Normalized Hausdorff Measure euclidean Space](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/riemannian-volume/normalized-hausdorff-measure-euclidean-s.md): $\mathcal H^n$ agrees with Lebesgue measure on $\mathbb R^n$, which the comparison with linear maps uses.
- [Maximum principle for compact self-adjoint operators in finite dimension](../../../Analysis/operator-theory/spectral-theory/spectral-theorem-for-compact-self-adjoint-operat/exists-finite-eigenvalue-enumeration.md): an orthonormal eigenbasis of the symmetric positive definite map $L^{\mathsf T} L$, for a linear map $L$ of rank $n$, which gives its symmetric square root and writes $L$ as a linear isometry composed with that root.
- [Monotone convergence theorem with suprema](../../integration/monotone-convergence-theorem/lintegral-i-sup.md): the measurable pieces are first taken where the linear comparison holds on balls of radius $1/i$, and increase to the whole piece as $i \to \infty$.
- [An isometry preserves the measure of every image](../../../Geometry/euclidean-geometry/area-and-volume/euclidean-hausdorff-measure/measure-of-an-isometric-image.md): normalized $n$-dimensional Hausdorff measure is unchanged by the linear isometry $Q : \mathbb R^n \to \mathbb R^m$ in $L = Q\, (L^{\mathsf T} L)^{1/2}$.
- [Inner approximation by closed sets](../../lebesgue-measure/lebesgue-measurability/null-measurable-set-iff-forall-exists-is-2.md), the [Heine–Borel theorem](../../../Topology/metric-spaces/heine-borel.md), [the image of a compact subset under a map continuous on it](../../../Topology/compactness/compact-subsets/image-of-compact-subset.md) and [a compact subset of a Hausdorff space is closed](../../../Topology/general-topology/hausdorff-separation/compact-in-hausdorff-closed.md): the image of each bounded measurable piece is a countable union of compact sets and a set of measure zero, so it is $\mathcal H^n$-measurable.

The proof's other ingredients that are already stated are Mathlib declarations without a page of their own, listed in the Expansion below.

## Expansion

A good expansion follows the proof in the cited source. Several of its ingredients are already stated, on pages of this wiki or as declarations of pinned Mathlib without a page:

- Rademacher's theorem, stated for a map between finite-dimensional real normed spaces that is Lipschitz on a measurable set, with differentiability within that set at almost every point of it for an additive Haar measure on the domain, [`LipschitzOnWith.ae_differentiableWithinAt`](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/Analysis/Calculus/Rademacher.lean#L376 "LipschitzOnWith.ae_differentiableWithinAt"), used for $f : U \to \mathbb R^m$ with Lebesgue measure on $\mathbb R^n$, on each closed ball contained in $U$, where differentiability within the ball at an interior point is differentiability;
- the scaling $\mathcal L^n(T(A)) = \lvert \det T \rvert\, \mathcal L^n(A)$ for a linear map $T$ of $\mathbb R^n$, [`MeasureTheory.Measure.addHaar_image_linearMap`](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/MeasureTheory/Measure/Lebesgue/EqHaar.lean#L297 "MeasureTheory.Measure.addHaar_image_linearMap"), also listed in the [reading guide to solid and spherical geometry](../../../Geometry/euclidean-geometry/solid-and-spherical/reading-guide.md);
- the bound $\mu_H^d(g(B)) \le K^d \mu_H^d(B)$ for a map $g$ that is $K$-Lipschitz on $B$, [`LipschitzOnWith.hausdorffMeasure_image_le`](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/MeasureTheory/Measure/Hausdorff.lean#L733 "LipschitzOnWith.hausdorffMeasure_image_le"), stated for the unnormalized Hausdorff measure $\mu_H^d$ with $d \ge 0$; it is used with $d = n$, and holds for $\mathcal H^n$ because the normalization is a constant factor;
- the invariance of normalized Hausdorff measure under a distance-preserving map, possibly into a space of higher dimension, which the linear case uses for the isometry $Q$, [an isometry preserves the measure of every image](../../../Geometry/euclidean-geometry/area-and-volume/euclidean-hausdorff-measure/measure-of-an-isometric-image.md);
- the agreement of $\mathcal H^n$ with Lebesgue measure on $\mathbb R^n$, [Hausdorff measure on Euclidean space](hausdorff-measure-eq-smul-volume.md) and [Normalized Hausdorff Measure euclidean Space](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/riemannian-volume/normalized-hausdorff-measure-euclidean-s.md).

The expansion still needs a page for the linear case, $\mathcal H^n(L(A)) = \sqrt{\det(L^{\mathsf T} L)}\, \mathcal L^n(A)$ for a linear map $L : \mathbb R^n \to \mathbb R^m$ of rank $n$, obtained by writing $L$ as a linear isometry composed with the symmetric square root of $L^{\mathsf T} L$, and the proof proper. That proof splits $A$ into three parts. Where $f$ is differentiable with $J_f > 0$, it cuts $A$ into countably many measurable pieces on each of which $f$ is, up to a factor $1 \pm \varepsilon$, a fixed linear map of rank $n$, compares both sides on each piece, and lets $\varepsilon \to 0$. Where $J_f = 0$, or where $f$ is not differentiable, both sides vanish. Passing from the pieces to the multiplicity, a sum of indicator functions of their images, needs each image to be $\mathcal H^n$-measurable: a bounded Lebesgue measurable piece $E$ contains closed sets $F_k$ with $\mathcal L^n(E \setminus F_k) < 1/k$, which are compact, so each $f(F_k)$ is compact, hence closed and Borel; and $E \setminus \bigcup_k F_k$ is Lebesgue-null, so its image has $\mathcal H^n$-measure zero by the Lipschitz bound, and a set of measure zero is $\mathcal H^n$-measurable.

## Sources

- L. Simon, *Introduction to Geometric Measure Theory*, lecture notes, version © 2017, 2018, PDF dated 7 March 2018, [Chapter 2, §3, equations (3.1)–(3.2) and Theorem 3.3, p. 57, Remark 3.4(1), p. 58, and the proof of Theorem 3.3, pp. 58–60](https://math.stanford.edu/~lms/ntu-gmt-text.pdf), which uses the Lipschitz bound (1.8) of Chapter 2, §1, p. 48, and Corollary 1.20 of Chapter 1, p. 8; Carathéodory measurability is Chapter 1, Definition 1.2, Lemma 1.7 (which also makes every set of measure zero measurable) and Remark 1.8, pp. 2–3, the inner approximation by closed sets is Theorem 1.22, p. 9, and the Borel sets are $\mathcal H^n$-measurable by the Carathéodory criterion, Theorem 1.15, p. 6, with (2.4)–(2.5), p. 12; the normalization of Hausdorff measure is Chapter 1, §2, equations (2.1)–(2.2), p. 11, under which it agrees with Lebesgue measure on $\mathbb R^n$ (Theorem 2.6, p. 12); closed balls are the convention of the list of notation in the front matter.
