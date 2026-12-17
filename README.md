# Optimal Regularity for Stationary Weak Solutions of Singular MEMS Equations

[Download the manuscript (PDF, 34 pages)](./MEMS-Optimal-Regularity.pdf?raw=true) · [Preview on GitHub](./MEMS-Optimal-Regularity.pdf)

> We plan to post a revised version on arXiv with a more detailed account of the main ideas and the key steps in the proofs.

The manuscript establishes sharp interior regularity for stationary weak solutions in every dimension $n \geq 2$ and for all $p>0$. The main difficulty arises at the rupture set, where the solution vanishes and the source becomes singular. No prior continuity, stability, or approximation by positive solutions is assumed.

## Authors

| Author | Affiliation | Email |
| --- | --- | --- |
| Wei Wang | Peking University | [2201110024@stu.pku.edu.cn](mailto:2201110024@stu.pku.edu.cn) |
| Kelei Wang | Wuhan University | [wangkelei@whu.edu.cn](mailto:wangkelei@whu.edu.cn) |
| Hanqing Zhao | Wuhan University | [zhq25math@whu.edu.cn](mailto:zhq25math@whu.edu.cn) |

## Author contributions and use of AI

Drawing on earlier work on rupture sets, we formulated the questions studied in this paper. We selected the relevant literature, compared different approaches, and checked and revised the proofs.

In late August 2026, a generative AI system produced an initial draft for the planar case *p* > 1. Generative AI also produced the main proofs in this paper and assisted with writing and editing. We used Astra 6.3 in developing the proof for the critical case *p* = 1. See the [Research history](#research-history) section below for details.

## Main result

Let $\Omega \subset \mathbb{R}^n$ be open. Consider the equation

$$
\Delta u = \kappa u^{-p} \quad \text{in } \Omega,
\qquad \kappa > 0, \quad p > 0.
$$

We assume that $u \geq 0$, $u \in H^1_{\mathrm{loc}}(\Omega)$, and $u^{-p} \in L^1_{\mathrm{loc}}(\Omega)$. Both the distributional equation and the stationarity identity for domain variations hold throughout $\Omega$, including across the zero set (Definition 1.1).

The scaling exponent $\alpha=2/(1+p)$ determines the three regimes in **Theorem 1.2**.

| Range | Interior regularity |
| --- | --- |
| $p>1$ | $u$ is locally Hölder continuous with exponent $2/(1+p)$. |
| $p=1$ | $u$ is locally Lipschitz but may fail to be differentiable at a zero. |
| $0<p<1$ | $u$ is continuously differentiable. Its gradient is locally Hölder continuous with exponent $(1-p)/(1+p)$ and vanishes on the zero set. |

For fixed $n$, $p$, and radius, the estimates depend only on $\kappa$ and the local $L^2$ norm of $\nabla u$. They are independent of the mean of $u$ and require no positive lower bound for $u$. Corollary 1.3 gives the corresponding growth estimates at rupture points.

## Research history

**Origins of the question.** For $p>1$, [Juan Dávila, Kelei Wang, and Juncheng Wei (2016)](https://ems.press/journals/aihpc/articles/4077810) proved sharp Hölder estimates for sequences of positive smooth solutions under a uniform energy bound. Their [theorem on rupture sets](https://www.numdam.org/item/AIHPC_2016__33_1_221_0.pdf#page=2) (Theorem 1.2, p. 222) assumed that stationary solutions were Hölder continuous with exponent $2/(p+1)$. In his unpublished manuscript *Hölder continuity of stationary solutions for an MEMS problem*, Kelei Wang investigated whether the weak equation and stationarity alone imply this estimate. Wei Wang and Zhifei Zhang raised the question in a more general setting that allows a forcing term (see [Remark 1.9 in the published version](https://www.cambridge.org/core/journals/forum-of-mathematics-sigma/article/fine-structure-of-rupture-set-for-semilinear-elliptic-equation-with-singular-nonlinearity/E4BB3D705737811733AC0F50255901EF#remark4)).

**Higher dimensions.** The planar argument for $p>1$ relied on an estimate for the Hopf differential that does not extend directly to higher dimensions. We gave the AI system [Fu, Wang, Wang, and Wu’s paper on small-energy regularity for the Liouville equation](https://arxiv.org/abs/2609.26026) as a reference and asked it to develop an approach in higher dimensions. The system proposed combining an almost-monotonicity estimate for the centered frequency with a dyadic estimate for negative moments. Section 3 now uses this approach to obtain initial Hölder regularity for every $p>0$. Compactness and a frequency gap restrict the possible blow-up limits in Section 4. For $p>1$, a Liouville argument in Section 5 gives the sharp exponent.

**The link with two-valued maps.** The Hopf differential also plays a key role in the planar theory of stationary two-valued harmonic maps. This led us to study Kelei Wang and Lubo Wang’s manuscript [*Hölder regularity and continuous representatives for stationary two-valued harmonic maps*](https://www.researchgate.net/publication/418218799_HOLDER_REGULARITY_AND_CONTINUOUS_REPRESENTATIVES_FOR_STATIONARY_TWO-VALUED_HARMONIC_MAPS). Earlier proofs for $0<p\leq 1$ used their positive source tensor to obtain initial Hölder estimates. Their approach to the selection of scales also informed the argument in Section 3 of the present manuscript.

**The critical case.** The proof of the Lipschitz estimate in the critical case $p=1$ emerged gradually through successive investigations with Astra 6.3. A blow-up limit can be a fold $v(x)=|e\cdot x|$ with $e$ a unit vector. Its radial and angular derivatives both contribute to the energy, yet the gradient projected onto $e^\perp$ vanishes almost everywhere. In Sections 6–7, odd test functions detect the displacement of the fold, and a positive term in the stress identity controls changes in slope across scales. For $0<p<1$, Section 8 uses the vanishing flux through low level sets to obtain the sharp gradient estimate.

**Sharpness (Section 9).** Explicit solutions attain the exponents in Theorem 1.2. Examples 9.4 and 9.5 explain why both weak identities are needed. The first satisfies the scalar equation but violates the stationarity identity. The second is stationary but has an additional surface source on the zero set.

<details>
<summary>Research timeline (2026, UTC+8)</summary>

This timeline is based on project notes, drafts, and our recollections.

| Date | Development |
| --- | --- |
| Late August | An AI-generated draft addressed the planar case $p>1$ using the Hopf differential. |
| 5 September | We began investigating whether the planar result for $p>1$ extends to higher dimensions. |
| 8 September | For $0<p<1$, we explored a conditional bound on spherical averages of $u^{-p}$. This differs from the later estimate on dyadic cubes. |
| 3 October | A draft for $p>1$ combined control of growth at smaller radii with a dyadic stopping-time argument for negative moments. |
| 3 December | We explored the use of Wang and Wang’s positive source tensor for $0<p<1$. |
| 9 December | A working draft used the tensor and the associated energy estimate to derive initial Hölder regularity. |
| 11 December | In the planar case $p=1$, the angular integral of the logarithmic potential near a fold yielded a favorable sign. This draft left the higher-dimensional Lipschitz estimate open. |
| 12 December | A draft treated folds for $0<p\leq 1$ using odd test functions and the stress identity. It also gave a common argument for initial Hölder regularity for all $p>0$. |
| 14 December | The revision clarified when the corrected frequency is monotone (Section 3) and why the projected gradient is useful near a fold (Section 6). |

</details>

## Acknowledgments

We are particularly indebted to Professor Ke Wu and Dr. Lubo Wang for their generous support, numerous insightful discussions, and valuable suggestions throughout the course of this project.

## Comments and corrections

We welcome questions about the proofs, corrections, and suggestions for additional references. Please identify the manuscript version and the relevant theorem, equation, or page. If you have access to the GitHub repository, you can use its **Issues** tab.

## Suggested citation

> Wei Wang, Kelei Wang, and Hanqing Zhao. *Optimal Regularity for Stationary Weak Solutions of Singular MEMS Equations*. Research manuscript, 2026, 34 pp.

To cite a specific revision, include a link to the corresponding Git commit.
