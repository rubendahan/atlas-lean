# Area formula for locally Lipschitz maps

This node covers the area formula, which computes the Hausdorff measure of the image of a Lipschitz map, counted with multiplicity, as the integral of its Jacobian. Let $n \le m$ be positive integers, let $U \subseteq \mathbb R^n$ be open, and let $f : U \to \mathbb R^m$ be locally Lipschitz, that is, Lipschitz on each closed ball contained in $U$. At each point $x$ where $f$ is differentiable, which is almost every point of $U$ by Rademacher's theorem, put

$$J_f(x) = \sqrt{\det\big(Df(x)^{\mathsf T} Df(x)\big)} = \sqrt{\det\big(\partial_i f(x) \cdot \partial_j f(x)\big)_{i, j = 1}^{n}}.$$

Write $\mathcal L^n$ for Lebesgue measure on $\mathbb R^n$ and $\mathcal H^n$ for the normalized $n$-dimensional Hausdorff measure on $\mathbb R^m$. The node's claim is that for every Lebesgue measurable set $A \subseteq U$ the number of points of $A \cap f^{-1}(y)$, a value in $\{0, 1, 2, \dots\} \cup \{\infty\}$, is an $\mathcal H^n$-measurable function of $y \in \mathbb R^m$, and

$$\int_A J_f\, d\mathcal L^n = \int_{\mathbb R^m} \#\big(A \cap f^{-1}(y)\big)\, d\mathcal H^n(y),$$

both integrals being lower Lebesgue integrals of nonnegative functions, with values in $[0, \infty]$.

In particular $\int_A J_f\, d\mathcal L^n = \mathcal H^n(f(A))$ when $f$ is injective on $A$.

## Expansion

A good expansion follows the proof in the cited source. It uses the existing pages [Hausdorff measure on Euclidean space](hausdorff-measure-eq-smul-volume.md) and [Normalized Hausdorff Measure euclidean Space](../../../Geometry/differential-geometry/differentiable-manifolds/riemannian-geometry/riemannian-volume/normalized-hausdorff-measure-euclidean-s.md) for the agreement of $\mathcal H^n$ with Lebesgue measure on $\mathbb R^n$, and needs pages for Rademacher's theorem; for the formula $\mathcal L^n(T(A)) = \lvert \det T \rvert\, \mathcal L^n(A)$ for a linear map $T$ of $\mathbb R^n$; for the linear case, $\mathcal H^n(L(A)) = \sqrt{\det(L^{\mathsf T} L)}\, \mathcal L^n(A)$ for a linear map $L : \mathbb R^n \to \mathbb R^m$ of rank $n$, obtained by writing $L$ as an isometry composed with the symmetric square root of $L^{\mathsf T} L$; and for the bound $\mathcal H^n(g(B)) \le (\operatorname{Lip} g)^n\, \mathcal H^n(B)$ for a Lipschitz map $g$. The proof splits $A$ into three parts. Where $f$ is differentiable with $J_f > 0$, it cuts $A$ into countably many measurable pieces on each of which $f$ is, up to a factor $1 \pm \varepsilon$, a fixed linear map of rank $n$, compares both sides on each piece, and lets $\varepsilon \to 0$. Where $J_f = 0$, or where $f$ is not differentiable, both sides vanish.

## Sources

- L. Simon, *Introduction to Geometric Measure Theory*, lecture notes, version © 2017, 2018, PDF dated 7 March 2018, [Chapter 2, §3, equations (3.1)–(3.2) and Theorem 3.3, p. 57, Remark 3.4(1), p. 58, and the proof of Theorem 3.3, pp. 58–60](https://math.stanford.edu/~lms/ntu-gmt-text.pdf), which uses the Lipschitz bound (1.8) of Chapter 2, §1, p. 48, and Corollary 1.20 of Chapter 1, p. 8; the normalization of Hausdorff measure is Chapter 1, §2, equations (2.1)–(2.2), p. 11, under which it agrees with Lebesgue measure on $\mathbb R^n$ (Theorem 2.6, p. 12); closed balls are the convention of the list of notation in the front matter.
