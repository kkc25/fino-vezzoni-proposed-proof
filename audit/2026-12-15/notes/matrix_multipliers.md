# Independent audit: noncommuting matrix estimates and P7–P9

Source: `input/FV_R28_Proof_EN.tex`, especially (2.2)–(2.6), (3.1)–(3.3), and (P5)–(P9). This note treats all matrix products as ordinary products; no simultaneous diagonalization of the two endpoint matrices or of a field and a multiplier is used.

## Conclusion and scope

**The finite-dimensional estimate (3.3), the spatial freezing estimate (P8), and the separate lower/upper multiplier absorptions in (P9) are valid.** Given the pairing identity (P4), the stated commutator representation (P5), its cancellation (P6), and the mass bound (2.6), their errors sum to a bound of the form **C K h² with C independent of K**. I found no counterexample to these matrix or multiplier steps. This is a conditional verification of this part of the argument, not a verification of all of P1–P6 or of the rest of the paper.

Two distinctions should be explicit in a rewrite:

1. In P7, only the *spatial variables* are frozen: the dependence of N on the matrix remains active. In (3.7), the scalar coefficients are frozen also in their matrix dependence. Those are different operations.
2. Cancellation of the frozen first-order terms occurs **after integration in x**. Taking their absolute values pointwise before integrating would give an inadequate O(Kh) error. The remainders can be estimated pointwise.

The later comparison between the directed divergence D and the monotonicity deficit M requires a constant C_K. The manuscript allows this in (3.8); this loss is not used in the uniform P9 estimate.

## 1. Constants, coordinates, and notation

Work in one fixed coordinate chart. All norms below are flat Hilbert–Schmidt norms unless stated otherwise. Smooth metric equivalence on the finite atlas gives

\[
0\le H_x\le C_0 K I,
\]

where C₀ depends on the background metric and the charts, not K. Local coordinate masses of positive matrix measures are comparable to their masses in (2.6).

Write

\[
U=H_x,\quad V=H_y,\quad Z=U-V,\quad
A_y(V)=\widehat N_y(V)V^{-1},\quad
M_y=(A_y(V)-A_y(U)):Z.
\]

Here `A_y` denotes the coordinate density denoted `\widehat A_y` in the source. Let k=k_h(x−y). The relevant kernel properties are

\[
k\ge0,\quad \int k_h=1,\quad k_h(z)=k_h(-z),\quad
\operatorname{supp} k_h\subset B_h,\quad
\int |z|^2 k_h(z)\,dz\le h^2.
\]

For a partition member θ=η²,

\[
|\nabla\theta|\le C\sqrt\theta,\qquad
|\theta_x-\theta_y|\le C|x-y|\sqrt{\theta_x+\theta_y}.
\]

The latter follows from `|η_x²−η_y²|≤|η_x−η_y|(|η_x|+|η_y|)`. The construction can be made with chart buffers so that all convolutions and swaps are taken over a fixed, symmetric product domain; equivalently, extend the cutoffs by zero and use the full coordinate space.

Constants may depend on n, uniform metric bounds and the relevant first/second spatial derivatives, the fixed finite atlas and partitions, and (for Law I) the fixed positive smooth r and its logarithmic derivatives. They do not depend on K or h once K is above the prescribed threshold and h is below a fixed geometric threshold. The scalar-law estimates used here require only a≤1 and fixed metric comparison; the parameter b does not cause an additional constant in P7–P9 beyond the admissible lower bound on K.

## 2. The basic product bound for the lower multiplier

If H≥0, H≤C₀KI, W≥0, and tr W=1, then

\[
\begin{aligned}
\|HW\|_{HS}^2
 &=\operatorname{tr}(H^2W^2)\\
 &\le C_0K\operatorname{tr}(HW^2)
 \le C_0K\operatorname{tr}(HW).
\end{aligned}
\]

The first inequality uses H²≤C₀KH and positivity of W². The second uses W²≤W and positivity of H. These are trace-order inequalities; neither HW nor H²W² is being assumed positive or Hermitian.

The K scaling is sharp already for noncommuting 2×2 matrices. Take

\[
H=\begin{pmatrix}K&0\\0&0\end{pmatrix},\qquad
W=vv^*,\qquad v=(\sqrt t,\sqrt{1-t})^T,
\quad 0<t<1.
\]

Then tr W=1, H and W do not commute, and

\[
\|HW\|_{HS}^2=K^2t=K\operatorname{tr}(HW).
\]

Embedding this block in higher dimension preserves the example. Positive definite H can approximate it if needed; the multiplier estimate itself allows semidefinite H.

## 3. Complete noncommuting proof of (3.3) and P7

### 3.1 Coercivity of the derivative

At one spatial point, write A=NH⁻¹ and set Y=H⁻¹/²ZH⁻¹/². The derivative formula (2.2) gives, for the trace-dependent summand with μ=1,

\[
|Y|^2+L^2-2aDL
=(L-aD)^2+|Y|^2-a^2D^2
\ge \operatorname{tr}((I-P')Y^2).
\]

Here L=tr Y, D=tr(P′Y), `tr P′=1`, `P′≥0`, a≤1, and `D²≤tr(P′Y²)`. The inverse-determinant summand has a=0 and μ≥1 and satisfies at least the same required lower bound.

If P′≥c₀P⁰, with P⁰=H/tr H, apply the positive linear map `B↦(tr B)I−B` to P′−c₀P⁰. Since both P′ and P⁰ have trace one,

\[
I-P'\ge c_0(I-P^0).
\]

Consequently, along H_t=H+t(U−H),

\[
M\ge c\int_0^1 N(H_t)
\operatorname{tr}((I-P_t^0)Y_t^2)\,dt.
\]

No factor 1/J is needed here. This is precisely the role of the rank-sensitive expression `I−P_t⁰`.

### 3.2 The eigenbasis belongs to the relative increment, not H

Set

\[
W=H^{-1/2}(U-H)H^{-1/2},\qquad
H_t=H^{1/2}(I+tW)H^{1/2}.
\]

Choose an orthonormal eigenbasis of W. Denote its eigenvalues by w_i, and in this basis put s_i=H_{ii}, Q=Σs_i, p_i=s_i/Q. H need not be diagonal in this basis.

Trace cyclicity gives the exact identities

\[
\operatorname{tr}(Y_t^2)=\sum_i\frac{w_i^2}{(1+tw_i)^2},
\qquad
\operatorname{tr}(H_tY_t^2)=\sum_i\frac{s_iw_i^2}{1+tw_i}.
\]

Therefore

\[
\operatorname{tr}((I-P_t^0)Y_t^2)
=\sum_i
\frac{\sum_{j\ne i}s_j(1+tw_j)}{\sum_j s_j(1+tw_j)}
\frac{w_i^2}{(1+tw_i)^2}.
\]

Let `ℓ=1+max_i|w_i|` and `S=Σ_i(1−p_i)w_i²`. On `0≤t≤1/(2ℓ)`, every `1+tw_i` lies in [1/2,3/2]. Both scalar laws give `N(H_t)≍N(H)` on this interval, uniformly in K: determinants are comparable, the shifted traces and τ are comparable, and the logarithmic slope of F_K is at most one. Thus

\[
M\ge c N(H)S/\ell.
\]

### 3.3 Product estimate

Define

\[
B_*={H^{-1}\over\operatorname{tr}H^{-1}},\qquad
b_0={\|(U-H)H^{-1}\|_{HS}^2\over\operatorname{tr}H^{-1}}
=\operatorname{tr}(B_*WHW).
\]

In an eigenbasis of H,

\[
B_*\le I-H/Q.
\]

Indeed, its i-th diagonal inequality is equivalent to

\[
1\le\left(\sum_{j\ne i}h_j\right)
\left(\sum_{j\ne i}h_j^{-1}\right),
\]

which holds for dimension at least two. Using positive trace pairings,

\[
b_0\le Q\operatorname{tr}(B_*W^2)
\le Q\operatorname{tr}((I-H/Q)W^2)=QS.
\]

Also B_*≤I, and positivity of U gives W>−I. Therefore

\[
\sum_i s_i|w_i|\le\operatorname{tr}(H+U)\le2K,
\qquad
b_0\le\operatorname{tr}(HW^2)\le2K\max_i|w_i|.
\]

Choose k with `|w_k|=max_i|w_i|`. Then

\[
\begin{aligned}
\ell b_0
&=b_0+p_k|w_k|b_0+(1-p_k)|w_k|b_0\\
&\le QS+s_k|w_k|S+2K(1-p_k)w_k^2
\le5KS.
\end{aligned}
\]

It follows that

\[
\|(U-H)A(H)\|_{HS}^2
=N(H)\operatorname{tr}A(H)\,b_0
\le CK\operatorname{tr}A(H)\,M.
\]

Interchanging H and U proves the other endpoint estimate. Constant changes of frame preserve this up to fixed factors. If each trace is bounded by C₀K, the same proof replaces 5K by 5C₀K. This establishes both inequalities in P7 in the actual coordinate setting.

## 4. Spatial freezing in P8 is uniform even near singular matrices

With a fixed positive definite coordinate matrix U, the coordinate density is `A_x(U)=n̂_x(U)U⁻¹`. The coordinate formulas are

\[
\widehat N_x(U)=\begin{cases}
(r_x\det g_x)^m(\det U)^{-(n-2)},&\mathrm{I},\\
(\det g_x)^2F_K(\tau_x(U))^2(\det U)^{-1}
+(\det g_x)^m(\det U)^{-(n-2)},&\mathrm{II}.
\end{cases}
\]

The determinant of U is fixed in this differentiation. Thus no inverse eigenvalue of U appears in a spatial logarithmic derivative. The background factors have bounded logarithmic derivatives. The formula for τ gives

\[
|\nabla_x\log\tau_x(U)|\le C
\]

uniformly in U: ratios of the shifted local traces are bounded, while each differentiated trace is O(Q) divided by a quantity comparable to 4+Q. The partition derivatives sum to zero, permitting subtraction of a common logarithm. Since `|d log F_K/d log τ|≤1`, each positive summand of n̂ has a uniformly bounded spatial logarithmic derivative. Their positive sum does as well. Hence

\[
e^{-Ch}A_y(U)\le A_x(U)\le e^{Ch}A_y(U)
\]

in the sense of scalar multiples of U⁻¹, and

\[
A_x(U)=(1+\varepsilon_{xy}(U))A_y(U),\qquad
|\varepsilon_{xy}(U)|\le Ch.
\]

This is stronger than a norm comparison and is exactly what is needed to estimate the freezing error by `|ZA_y(U)|`. Its constant is independent of degeneracy of U and of K.

## 5. Density term: exact averaging and absorption

After subtracting `n∫N`, the principal density term in a chart equals, up to `Ch²∫n̂`,

\[
I_A=\iint k\theta_x A_y(V):Z\,dx\,dy.
\]

The error follows from `A_y(V):V=n n̂_y` and `k_h*θ=θ+O(h²)`. All quantities are integrable: H is bounded, A is integrable, and P8 makes the frozen cross density A_y(U) comparable to the endpoint density A_x(U).

Interchanging x and y in the same double integral and averaging is exact:

\[
I_A=\frac12\iint k\,[\theta_xA_y(V)-\theta_yA_x(U)]:Z.
\]

The integrand in brackets divided by two is

\[
\begin{aligned}
&\frac14(\theta_x+\theta_y)M_y\\
&\quad+\frac14(\theta_x-\theta_y)(A_y(V)+A_y(U)):Z\\
&\quad+\frac12\theta_y(A_y(U)-A_x(U)):Z.
\end{aligned}
\]

In particular, the sign and all coefficients in the source's displayed averaging formula are correct.

For the partition error, use `|tr(ZA)|≤√n|ZA|`, P7, and the square-partition estimate. For any δ>0,

\[
|E_\theta|\le
\delta(\theta_x+\theta_y)M_y
+C_\delta Kh^2(\operatorname{tr}A_y(V)+\operatorname{tr}A_y(U)).
\]

For the spatial error, P8 and P7 give

\[
|E_x|\le Ch\theta_y\sqrt{K\operatorname{tr}A_y(U)M_y}
\le\delta(\theta_x+\theta_y)M_y
+C_\delta Kh^2\operatorname{tr}A_y(U),
\]

because `θ_y²/(θ_x+θ_y)≤1`, with the zero/zero value interpreted as zero. P8 then replaces `tr A_y(U)` by `C tr A_x(U)`. Integrating k costs no extra factor.

### Density commutator

By P5, the first-order term is paired with `L A_y+A_y L*`. Write U=V+Z. The frozen part has an exact scalar contraction:

\[
V:(L A_y+A_yL^*)=2\widehat N_y\operatorname{Re}\operatorname{tr}L.
\]

Its x integral is O(h²)n̂_y by P6, not O(h)n̂_y. This uses the identity `VA_y=A_yV=n̂_yI`, which follows from the definition of A; it is not a commutation assumption about two independently chosen matrices.

For the remainder,

\[
|Z:(L A_y+A_yL^*)|
\le2|L|\,|ZA_y|
\le Chk\sqrt{\theta_x}\sqrt{K\operatorname{tr}A_yM_y}.
\]

Young's inequality bounds this by

\[
\delta k(\theta_x+\theta_y)M_y
+C_\delta Kh^2k\operatorname{tr}A_y.
\]

Choosing the finitely many δ's sufficiently small leaves a fixed positive fraction of the coefficient 1/4 on the integrated monotonicity term. The choice is independent of K.

## 6. Support maximizer, including rank-deficient multiplier polars

For the flat constraint `κ(V)=tr V+|V|≤1`, the source's explicit maximizer is correct. Let ρ solve `|(W−ρI)_+|=ρ`. Then, putting P=(W−ρI)_+ and R=(ρI−W)_+,

\[
U=P/\kappa(P),\quad
W=\rho(I+U/|U|)-R,\quad R:U=0.
\]

For any feasible V,

\[
\rho-W:V\ge\rho\{1-\kappa(V)+|V|-(U/|U|):V\}.
\]

The last two terms are `|V| |V/|V|−U/|U||²/2` when V≠0. If κ(V)≥1/2, then `|V|≥1/[2(1+√n)]`; normalization `a↦a/(1+tr a)` is Lipschitz on the unit positive cone. If κ(V)<1/2, the radial term is at least 1/2 while U,V have uniformly bounded norm. These facts yield

\[
\rho(W)-W:V\ge c|W|
\{1-\kappa(V)+|U(W)-V|^2\}.
\]

Here `ρ≥tr W/(n+√n)≥|W|/(n+√n)`. The estimate proves uniqueness, including rank-deficient W≠0.

Adding the estimates tested at the two maximizers gives

\[
(|W|+|W'|)|U(W)-U(W')|\le C|W-W'|.
\]

The usual support-function sandwich then gives

\[
0\le\rho(W')-\rho(W)-U(W):(W'-W)
\le C\frac{|W'-W|^2}{|W|+|W'|}.
\]

These estimates need no differentiability of the spectral positive-part map at its zero eigenvalues.

### Spatial Lipschitz dependence

Let R_x=g_x^{1/2}. In coordinate matrices,

\[
\rho_x(W)=\rho_0(R_xWR_x),\qquad
U_x(W)=R_xU_0(R_xWR_x)R_x.
\]

When tr W=1, the transformed positive matrix has norm bounded above and bounded away from zero uniformly in x and W. The preceding Lipschitz and support-remainder estimates and smoothness of R therefore prove

\[
|U_x(W)-U_y(W)|\le C|x-y|,
\]

and a first-order spatial expansion of ρ_x(W) with a remainder bounded by C|x−y|², uniformly over all these W. In particular,

\[
\int k_h(x-y)\theta_x\rho_x(W)\,dx
=\theta_y\rho_y(W)+O(h^2).
\]

Evenness kills the linear term. Full rank of W is nowhere required.

## 7. Lower multiplier: complete absorption

Write `dΠ_lo(y)=W_y dσ_lo(y)`, with tr W_y=1. The principal integrand is

\[
\theta_x k\,H_x:W_y\ge0.
\]

For its first-order commutator, use cyclicity and Hilbert–Schmidt Cauchy–Schwarz:

\[
\begin{aligned}
|H_x:(L W_y+W_yL^*)|
&\le2|L|\,|H_xW_y|\\
&\le Ch\sqrt{\theta_x}k\sqrt{K(H_x:W_y)}\\
&\le\delta\theta_x k(H_x:W_y)+C_\delta Kh^2k.
\end{aligned}
\]

Taking δ=1/2 leaves half the principal term. Integration gives the error

\[
CKh^2\sigma_{\rm lo}(\text{chart})
\le CKh^2\|\Pi_{\rm lo}\|.
\]

The measure normalization is essential to the product estimate in precisely the harmless way shown in §2. No value of H_y on the lower multiplier's potentially singular support is used.

## 8. Upper multiplier: complete absorption

Write `dΠ_up(y)=W_y dσ_up(y)`, with tr W_y=1, and define

\[
g(x,y)=K\rho_x(W_y)-W_y:H_x\ge0.
\]

The support expansion in §6 replaces the upper mass term `K θ_y ρ_y(W_y)` by its k-average `K θ_x ρ_x(W_y)` at an error bounded by `CKh² dσ_up(y)`. Thus the residual principal term is `θ_x k g(x,y)`.

Applying the quantitative support deficit to H_x/K yields

\[
g(x,y)\ge\frac cK|H_x-KU_x(W_y)|^2.
\]

Spatial Lipschitz dependence then gives

\[
|H_x-KU_y(W_y)|\le C\sqrt{Kg(x,y)}+CKh.
\]

Split the matrix paired with the commutator as

\[
H_x=K U_y(W_y)+[H_x-KU_y(W_y)].
\]

The first part is independent of x. By P6 and boundedness of U_y(W_y), its integrated contribution is bounded by CKh² for each y:

\[
\left|\int K U_y:(L W_y+W_yL^*)\,dx\right|\le CKh^2.
\]

The remaining part satisfies pointwise

\[
\begin{aligned}
|[H_x-KU_y]:(L W_y+W_yL^*)|
&\le Ch\sqrt{\theta_x}k(\sqrt{Kg(x,y)}+Kh)\\
&\le\delta\theta_xk g(x,y)+C_\delta Kh^2k.
\end{aligned}
\]

After integration, all these upper errors are bounded by

\[
CKh^2\|\Pi_{\rm up}\|=O(h^2)
\]

using (2.6). The weaker common bound CKh² is therefore certainly valid. Again, U_y(W_y) is defined by the smooth constraint fiber and the measure polar; it does not require evaluating H at a singular measure point.

## 9. Combined error budget and P9

Let

\[
I_M=\sum_j\iint k(\theta_x+\theta_y)M_y,
\quad I_{\rm lo}=\sum_j\iint k\theta_xH_x:d\Pi_{\rm lo}(y),
\quad I_{\rm up}=\sum_j\iint k\theta_x g(x,y)\,dx\,d\sigma_{\rm up}(y).
\]

The following table records the relevant errors before applying (2.6).

| Source | Absorbable part | Remaining bound |
|---|---:|---:|
| Replacing k*θ by θ in the density diagonal term | — | C h²∫N |
| Density partition asymmetry and spatial freezing | δ I_M | C_δ K h²∫tr A |
| Frozen density first-order term | — | C h²∫N |
| Density first-order remainder | δ I_M | C_δ K h²∫tr A |
| Lower multiplier first-order term | δ I_lo | C_δ K h²‖Π_lo‖ |
| Upper support-function averaging | — | C K h²‖Π_up‖ |
| Frozen upper first-order term | — | C K h²‖Π_up‖ |
| Upper first-order remainder | δ I_up | C_δ K h²‖Π_up‖ |
| Terms containing second derivatives of θ | — | C K h²‖B‖ |

For the final row, `|w_h|≤Ch²k_h`, `|H|≤CK`, and the fixed coefficient bounds suffice. Moreover

\[
\|B\|\le C(\|\Theta_A\|+\|\Pi_{\rm lo}\|+\|\Pi_{\rm up}\|)
\le C
\]

by (2.6). All finite chart sums merely change C.

Choose the δ's as fixed small numbers, leaving a positive multiple of I_M and at least half of each multiplier principal term. The exact identity assumed from P4 is

\[
0=s_K+\int H\wedge B_h-n\int N+K\int\rho(\Pi_{\rm up}).
\]

The preceding lower bounds therefore give

\[
s_K+c(I_M+I_{\rm lo}+I_{\rm up})\le CKh^2.
\]

This is P9 with a genuinely uniform constant. In particular, for each fixed K, `0≤s_K≤CKh²` for arbitrarily small h proves s_K=0 without assigning representatives of H on singular measure supports.

## 10. Directed deficits and fully frozen coefficients

The divergence in (3.7) freezes `c_{ℓ,x}=c_ℓ(x,H_x)` and is the Bregman divergence of

\[
\Phi_x(V)=\sum_\ell\frac{c_{\ell,x}}{\mu_\ell}(\det V)^{-\mu_\ell}.
\]

Its Hessian is

\[
D^2\Phi_x(V)[Z,Z]
=\sum_\ell c_{\ell,x}W_\ell(V)
(|V^{-1/2}ZV^{-1/2}|^2+\mu_\ell|\operatorname{tr}(V^{-1}Z)|^2),
\]

so D≥0. This formula is valid for noncommuting matrices.

On the segment `H_t=H_y+t(H_x−H_y)`, put

\[
Q_{\ell,t}=|Y_t|^2+\mu_\ell|\operatorname{tr}Y_t|^2.
\]

Taylor's theorem gives the exact directional weights

\[
D(x,y)=\int_0^1 t\sum_\ell c_{\ell,x}W_\ell(H_t)Q_{\ell,t}\,dt,
\]

\[
D(y,x)=\int_0^1 (1-t)\sum_\ell c_{\ell,y}W_\ell(H_t)Q_{\ell,t}\,dt.
\]

The actual monotonicity derivative retains the matrix-dependent coefficient and satisfies

\[
M_y\ge\frac1J\int_0^1\sum_\ell
c_\ell(y,H_t)W_\ell(H_t)Q_{\ell,t}\,dt.
\]

Indeed, `2|D L|≤|Y|²+L²≤|Y|²+μL²`, and `a≤1−1/J`. At a fixed K, the positive coefficients c_ℓ on the bounded positive cone have positive lower and finite upper bounds independently of how close det H is to zero. Thus

\[
D(x,y)+D(y,x)\le C_K M_y.
\]

For Law II a coarse ratio bound already gives a loss of order at most `J K²` in this comparison (up to fixed background constants); no such explicit rate is needed in the manuscript. This argument does **not** establish a constant uniform in K, and it should not be cited as doing so. Conversely, it introduces no K loss into P9 because that estimate was proved directly with M_y.

The conversion of the local k_h bounds to Gaussian estimates in (3.8) is consistent with these constant regimes: C_K t for D and CKt for the two multiplier integrals. Integrability away from the diagonal follows from bounded H, integrable A and W_ℓ, and finite multiplier masses; it does not require an additional regularity assertion.

## Suggested corrections in a rewrite

No replacement inequality is required in P7–P9. The proof should be expanded to include the trace-order proof of `|HW|²≤CK tr(HW)`, the exact coordinate support-function transformation, and the explicit distinction between pointwise remainder estimates and integrated frozen-term cancellation. State the error budget before invoking (2.6), and state explicitly that the comparison to the later D-divergences uses a K-dependent constant.

These additions close the matrix and multiplier bookkeeping conditional on the preceding geometric regularization identities. They do not establish the later Section 4–6 estimates or the full proposed theorem.
