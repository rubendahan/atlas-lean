# Reynolds transport theorem for a region with Lipschitz boundary

This node covers the boundary-flux form of the Reynolds transport theorem when the region carried by the flow starts as a bounded open set whose boundary is only Lipschitz. Take $U$, $I$, $t_0$, the continuously differentiable velocity field $v$, the particle paths $X$ and the regions $\Omega(t) = \{X(t, a) : a \in \Omega_0\}$ as in [the volume form](reynolds-transport-theorem-volume-form.md), now with $\Omega_0$ a bounded open set with Lipschitz boundary whose closure lies in $U_0$, and let $f : U \times I \to \mathbb R$ be continuously differentiable. The node's claim is that for every $t \in I$

$$\frac{d}{dt} \int_{\Omega(t)} f(x, t)\, dx = \int_{\Omega(t)} \frac{\partial f}{\partial t}(x, t)\, dx + \int_{\partial \Omega(t)} f(x, t)\, \big(v(x, t) \cdot n_t(x)\big)\, dA(x),$$

where $n_t$ is the outward unit normal of $\Omega(t)$, defined at almost every point of $\partial \Omega(t)$ for surface measure $dA$. [The boundary-flux form](reynolds-transport-theorem-flux-form.md) states the case of $C^1$ boundaries.

## Expansion

A good expansion adds a page for the divergence theorem on bounded open subsets of $\mathbb R^3$ with Lipschitz boundary, with the outward unit normal defined almost everywhere on the boundary for surface measure, and a page showing that a $C^1$ diffeomorphism defined near the closure of such a set maps it onto a bounded open set with Lipschitz boundary. The formula then follows from the volume form, as the $C^1$ case does. Each new page needs a settled source read first-hand, cited at an exact locator.

## Sources

- R. L. Panton, *Incompressible Flow*, 4th edition, Wiley, 2013, for the transport theorem and integral balances, without a locator (not read; unverified).
