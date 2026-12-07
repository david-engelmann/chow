# chow: Mathematical Specification

> Looking for the plain-English overview? See [../README.md](../README.md) or [how-it-works.md](./how-it-works.md).

Consider binary latent state $Y \in \{0, 1\}$ ($1$ = valid, $0$ = failure) with prior $P(Y=1) = p \in [0, 1]$, upside $H > 0$, failure loss $L > 0$, and outside option $O \in \mathbb{R}$. Each inspection tier $k$ has cost $c_k > 0$, false-negative rate $\beta_k = P(\text{pass} \mid Y=0) \in [0, 1)$, and false-positive rate $\alpha_k = P(\text{fail} \mid Y=1) \in [0, 1)$:

1. **Direct Actions:**
   $$E[U_{\text{trust}}](p) = pH - (1 - p)L, \qquad E[U_{\text{abstain}}](p) = O$$
2. **Tier-$k$ Bayes-Optimal Inspection:**
   $$P(\text{pass}) = p(1 - \alpha_k) + (1 - p)\beta_k, \qquad P(\text{fail}) = 1 - P(\text{pass})$$
   $$p_{\text{pass}} = \frac{p(1 - \alpha_k)}{P(\text{pass})}, \qquad p_{\text{fail}} = \frac{p\alpha_k}{P(\text{fail})}$$
   $$E[U_k](p) = -c_k + P(\text{pass})\max\!\big(p_{\text{pass}}H - (1 - p_{\text{pass}})L,\; O\big) + P(\text{fail})\max\!\big(p_{\text{fail}}H - (1 - p_{\text{fail}})L,\; O\big)$$
   Because dominated post-signal branches drop out, $\max(U_{\text{abstain}}, U_{\text{trust}}, \max_k E[U_k])$ is the exact upper envelope of affine lines on $[0, 1]$, which `policy.thresholds()` solves analytically via monotone Convex Hull Trick in $O(K \log K)$ without grid discretization.
3. **Randomized Spot Audits (`Trust` Regime):**
   Given adversarial prior $\rho \in [0, 1)$, select the lowest-cost tier $k^*$ with $\beta_{k^*} < 1$ and audit with probability
   $$q^*(p, \rho) = \operatorname{clamp}\!\left(\frac{\rho (1 - p) L}{c_{k^*} + \rho (1 - p) L},\; q_{\min},\; q_{\max}\right)$$
   sampled deterministically via 53-bit `SplitMix64` from `rng_seed`.

---
