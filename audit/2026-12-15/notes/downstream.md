# Conditional audit of R28: P9 through (3.10)

## Scope and verdict

This note audits the passage from the displayed estimate (P9) to (3.8), (3.9), and (3.10) in `FV_R28_Proof_EN.tex`. It **assumes** that (P9) has been proved with its stated nonnegative integrands and its stated right-hand side. It does not validate the derivation of (P9). In particular, the capped variational inequality by itself is not substituted for (P9).

Conditional on (P9), the established (L^1) integrability of (A,N), the mass bounds (2.6), and closedness of the signed current $\mathcal B=\Theta_A+\Pi_{\rm lo}-\Pi_{\rm up}$, the conclusions (3.8)--(3.10) are justified. The source needs fuller localization and representative bookkeeping, but there is no additional fatal gap in this passage. The correct conclusions are:

* The first Gaussian deficit estimate has a constant (C_K), with (K) fixed. The two multiplier estimates retain (CK), provided (P9) has the advertised uniform constant.
* The lower multiplier is singular with respect to coordinate Lebesgue measure, hence to any smooth volume measure.
* $H$ and each active $\sqrt{W_\ell}$ belong to $W^{1,2}_{\rm loc}$. The weighted energy is locally finite, with a bound depending on (K). This passage supplies no uniform-in-(K) Sobolev or energy bound.
* At almost every strictly feasible point, the **localized weak derivative** of $\Theta_A$ vanishes. The positive-root identity then gives the second assertion in (3.10). This is not a statement that $\Theta_A$ is globally distributionally closed, nor a statement of closedness on an open neighborhood of every strictly feasible point.

The argument does not require defining (H) on the singular support of either multiplier. Whenever (H_x) occurs in a pairing with a measure in the variable (y), the variable (x) is integrated against Lebesgue measure or is chosen from a Lebesgue-full good set.

## 1. Local data, coefficient freezing, and integrability

Work in a coordinate chart of real dimension (d=2n), with nested relatively compact subcharts. At fixed (K), the cap implies

\[
0<H(x)\le B K I\qquad\text{for almost every }x,
\]

where (B) depends on the fixed chart and background metric, not on (K). For every active summand,

\[
\mu_\ell\in\{1,n-2\},\qquad
W_\ell(H)=(\det H)^{-\mu_\ell},\qquad
\widehat N=\sum_\ell c_\ell(x,H)W_\ell(H),\qquad
\widehat A=\widehat N H^{-1}.
\]

The laws in the source give, at fixed cap,

\[
0<a_K\le c_\ell(x,H)\le b_K<\infty
\]

on the bounded positive cone under consideration. The coefficients are smooth functions of (x,H) on the positive cone and have bounded derivatives on every compact spectral subrange. Terms that vanish identically, such as (c_1) in Law I, are omitted. In dimension three the powers can coincide; keeping the summands separate causes no difficulty.

Since $\widehat N\in L^1$ and the active coefficients have positive lower bounds, every active $W_\ell$ belongs to $L^1$. Thus $\sqrt{W_\ell}\in L^2$ before any derivative assertion is made. Also $\widehat A\in L^1$, with local matrix trace norm equivalent to the global positive-current mass.

The frozen divergence has the exact expansion

\[
D(x,y)=\widehat A_x:H_y+
\sum_\ell \frac{c_{\ell,x}}{\mu_\ell}W_{\ell,y}
-\sum_\ell\left(n+\frac1{\mu_\ell}\right)c_{\ell,x}W_{\ell,x}.
\tag{D1}
\]

Here (c_{\ell,x}=c_\ell(x,H_x)). It is frozen both in its spatial argument and in its dependence on the matrix. In particular,

\[
0\le D(x,y)\le BK\operatorname{tr}\widehat A_x+
C_K\sum_\ell W_{\ell,y}.
\tag{D2}
\]

Consequently (D) and its reversal are integrable over products of relatively compact charts. This is the precise endpoint integrability needed to dispose of Gaussian tails. One must not replace (D) by the Bregman divergence of a function in which the (H)-dependent coefficients are differentiated: that would be a different expression.

### Why the monotonicity deficit controls both orientations

Let $\phi_\ell(V)=(\det V)^{-\mu_\ell}/\mu_\ell$. For a Hermitian increment (Z),

\[
D^2\phi_\ell(H)[Z,Z]
=W_\ell(H)\left(\left|H^{-1/2}ZH^{-1/2}\right|^2
 +\mu_\ell\left|\operatorname{tr}(H^{-1}Z)\right|^2\right).
\tag{D3}
\]

The estimate in (2.2), at fixed cap, retains a positive multiple depending on (K) of this quadratic form for every active summand. For Law II the factor (1/J) and the comparison of the coefficient along the segment with its frozen endpoint value may enter this constant. All points on the segment stay in the bounded positive cone. Coefficient values at the two spatial base points are also comparable at fixed (K). Integration with the Taylor weights (1-s) and (s) gives

\[
D(x,y)+D(y,x)\le C_K\mathcal M_y(x,y).
\tag{D4}
\]

This use of (C_K) is legitimate for (3.8)--(3.10), but it cannot be silently promoted to a cap-independent estimate.

## 2. P9 implies the Gaussian bounds

Take an inner ball and a larger ball on which one member of the regularizing partition is bounded below by a positive constant. This is permitted because that partition is independent of the partition defining $\tau$; equivalently, cover a compact subchart by finitely many regions where some fixed partition member is positive. Choose (r) small enough that every pair being used remains in the chart.

For the kernel in (P1),

\[
k_{2r}(z)\ge c r^{-d}\qquad (|z|\le r).
\]

The nonnegative terms in (P9), with (D4), therefore give local ball bounds of the form

\[
\begin{aligned}
\iint_{|x-y|\le r}D(x,y)\,dx\,dy&\le C_K r^{d+2},\\
\int\!\int_{|x-y|\le r}H_y:d\Pi_{\rm lo}(x)\,dy&\le CK r^{d+2},\\
\int\!\int_{|x-y|\le r}\mathfrak g(y,x)\,d\sigma_{\rm up}(x)\,dy
&\le CK r^{d+2}.
\end{aligned}
\tag{D5}
\]

These estimates also hold after reversing the roles of the inner and outer variables, upon choosing the nested balls appropriately. This is not merely a formal renaming of a restricted double integral: it follows directly from the partition lower bound in (P9). The first term has the sum $\theta_x+\theta_y$; the other terms have a positive partition weight at the Lebesgue variable. A smaller inner ball leaves room for either arrangement.

For $G_t(z)=c_nt^{-d/2}e^{-|z|^2/t}$, partition a neighborhood of the diagonal into the ball of radius $\sqrt t$ and the shells of radii $2^j\sqrt t$. On the (j)-th shell the Gaussian is bounded by

\[
Ct^{-d/2}e^{-c4^j}.
\]

Combining with (D5) gives a convergent bound proportional to

\[
t\sum_{j\ge0}2^{j(d+2)}e^{-c4^j}.
\]

The off-diagonal contribution has the factor $t^{-d/2}e^{-c/t}$. For (D), (D2) supplies an integrable dominating endpoint expression with mass bounded by a constant depending on (K). For the lower multiplier, $H\le BK I$ and $\|\Pi_{\rm lo}\|\le C$ give a bound (CK) for the total mass of the relevant product measure. For the upper multiplier,

\[
0\le\mathfrak g(y,x)\le CK,
\qquad \|\Pi_{\rm up}\|\le C/K,
\]

so its off-diagonal product mass is bounded independently of (K). Coordinate trace mass and background-current mass are uniformly equivalent on the fixed chart. Since $t^{-d/2}e^{-c/t}=O(t)$, these tails have the required orders.

This proves (3.8), with (C_Kt) for (D) and (CKt) for each multiplier. The same reasoning supplies the reversed-orientation estimates needed below.

## 3. The lower multiplier is singular

Write locally

\[
\Pi_{\rm lo}=M(x)\,dx+\Pi_{\rm lo}^{s},\qquad M(x)\ge0.
\]

The second Gaussian bound, restricted to an inner ball, implies

\[
0\le\int (G_t*H)(x):M(x)\,dx\le CKt.
\]

Here the convolution is over a sufficiently large chart; the omitted exterior part is harmless. At almost every Lebesgue point of the bounded matrix field (H), $(G_t*H)(x)\to H_x$. Fatou's lemma yields

\[
\int H_x:M(x)\,dx=0.
\]

As $H_x>0$ almost everywhere and $M\ge0$,

\[
H_x:M(x)\ge\lambda_{\min}(H_x)\operatorname{tr}M(x)
\]

forces $M=0$ almost everywhere. This proves singularity.

There is no pairing of an arbitrary $L^\infty$ representative with the singular part in this proof. The original measure pairing is with the smooth convolution $G_t*H$; the pointwise limit is used only against the absolutely continuous part.

## 4. The Sobolev conclusions

### 4.1 Two directed deficits control ordinary increments

For $V=H_x$, $U=H_y$, $Z=U-V$, and $H_s=V+sZ$, positivity of the endpoint coefficients gives

\[
D(x,y)+D(y,x)
\ge c_K\sum_\ell\int_0^1D^2\phi_\ell(H_s)[Z,Z],ds.
\tag{D6}
\]

Indeed, for each fixed power the two frozen Bregman divergences have weights (1-s) and (s); their sum dominates the full Hessian integral after using a common positive lower bound for the two endpoint coefficients.

The bounds $H_s\le BK I$ and $W_\ell(H_s)\ge(BK)^{-n\mu_\ell}$ show that the right-hand side controls $|H_y-H_x|^2$ with a positive fixed-(K) constant.

For $w_\ell(H)=\sqrt{W_\ell(H)}$,

\[
\frac d{ds}w_\ell(H_s)
=-\frac{\mu_\ell}{2}\sqrt{W_\ell(H_s)}\operatorname{tr}(H_s^{-1}Z).
\]

Cauchy--Schwarz on ([0,1]) gives

\[
|w_\ell(H_y)-w_\ell(H_x)|^2
\le\frac{\mu_\ell^2}{4}\int_0^1W_\ell(H_s)
\left|\operatorname{tr}(H_s^{-1}Z)\right|^2,ds.
\tag{D7}
\]

Equations (D6)--(D7), followed by the Gaussian bounds in both orientations on nested subcharts, give

\[
\iint G_t(x-y)|H_y-H_x|^2\,dx\,dy\le C_Kt,
\]

and the same estimate for the squared increments of every active $w_\ell$.

### 4.2 A complete local mollification argument

If $u\in L^2_{\rm loc}$ satisfies such an increment estimate, multiply by a smooth cutoff supported in a slightly larger chart and extend by zero. The extra increments of the cutoff contribute at most

\[
C\iint G_t(x-y)|x-y|^2|u_y|^2\,dx\,dy
\le Ct\|u\|_2^2;
\]

pairs separated from the cutoff support are exponentially small. Thus the resulting global $L^2$ function $v$ still has a Gaussian increment bound $O(t)$.

Using $\int\nabla G_t=0$,

\[
\nabla(G_t*v)(x)=\int\nabla G_t(x-y)(v_y-v_x)\,dy.
\]

Cauchy--Schwarz and $\int|\nabla G_t|^2/G_t=2d/t$ give a uniform $L^2$ bound on this gradient. Since $G_t*v\to v$ in $L^2$, weak compactness and the definition of distributional derivatives give $v\in W^{1,2}$. This proves the local Sobolev claims without an additional regularity hypothesis.

## 5. The weighted energy

For a localized $W^{1,2}$ matrix field, ordinary Sobolev difference quotients satisfy

\[
\frac{H(x+\varepsilon z)-H_x}{\varepsilon}
\longrightarrow D_zH(x)
\quad\text{strongly in }L^2(dx\,G_1(z)dz).
\]

One elementary justification is the segment identity for difference quotients, continuity of translations of $\nabla H$ in $L^2$, and the bound by $|z|\|\nabla H\|_2$; the Gaussian has finite second moment. Extract a subsequence with almost-everywhere convergence in $(x,z)$.

At points with $H_x>0$, Taylor expansion of the **frozen** expression (3.7) gives

\[
\frac{D(x,x+\varepsilon z)}{\varepsilon^2}
\longrightarrow\frac12\sum_\ell c_{\ell,x}W_{\ell,x}
\left(\operatorname{tr}(Y_z^2)+\mu_\ell(\operatorname{tr}Y_z)^2\right),
\]

where $Y_z=H_x^{-1/2}(D_zH)H_x^{-1/2}$. No derivative of $c_\ell$ appears here, because the first argument is fixed.

For the heat kernel of $\Box_0=\frac14\Delta_{\mathbb R^{2n}}$, each real coordinate has variance $1/2$ at time one. The Taylor factor $1/2$, combined with this variance, converts the real derivative sum exactly into the complex derivative expression

\[
\mathcal E=\sum_\ell c_\ell W_\ell\sum_{i=1}^n
\left(|Y_i|^2+\mu_\ell|\operatorname{tr}Y_i|^2\right),
\qquad Y_i=H^{-1/2}(\partial_iH)H^{-1/2}.
\]

Fatou's lemma and the first bound of (3.8) yield

\[
\int_{\Omega'}\mathcal E\,dx\le C_{K,\Omega'}.
\tag{D8}
\]

In particular $\int\widehat N|Y|^2<\infty$, as in (3.9). All inverse matrices and derivatives in this display are evaluated on the Lebesgue-full set where $H>0$ and the Sobolev derivative exists. Standard smooth truncations in the positive cone identify derivatives of $\sqrt{W_\ell}$, and later of $W_\ell$, with their formal chain-rule expressions. This identification does not assume global differentiability of the inverse map at a degenerate matrix.

## 6. Localized closedness: a detailed proof

### 6.1 A dyadic full-measure set

For a Lebesgue point (x) with $H_x>0$ and $\kappa_x(H_x)<K$, define $I_h(x)$ exactly as in the source:

\[
I_h(x)=h^{-d}\left[
\int_{B_h(x)}D(y,x)\,dy+
H_x:\Pi_{\rm lo}(B_h(x))+
\int_{B_h(x)}\mathfrak g(x,y)\,d\sigma_{\rm up}(y)
\right].
\]

The local ball bounds, or the Gaussian bounds with the required variable roles, imply

\[
\int_{\Omega'}I_h(x)\,dx\le C_Kh^2.
\]

Therefore Tonelli's theorem gives

\[
\sum_{j\gg1}2^jI_{2^{-j}}(x)<\infty
\quad\text{for almost every }x.
\tag{D9}
\]

In particular $I_{2^{-j}}(x)/2^{-j}\to0$. The summability, and not merely $I_h\to0$, is what controls a differentiated mollifier.

### 6.2 Converting the deficits to multiplier masses

For the lower multiplier,

\[
H_x:d\Pi_{\rm lo}(y)\ge\lambda_{\min}(H_x)\,d\operatorname{tr}\Pi_{\rm lo}(y).
\]

For the upper multiplier, the support-function inequality gives

\[
\mathfrak g(x,y)
=K\rho_x(W_y)-W_y:H_x
\ge\bigl(K-\kappa_x(H_x)\bigr)\rho_x(W_y).
\]

The coordinate polar is normalized by $\operatorname{tr}W_y=1$; smooth background norm equivalence gives $\rho_x(W_y)\ge c>0$ on the fixed chart. Consequently both normalized local multiplier masses are at most $C_xI_h(x)$. The constant depends on $\lambda_{\min}(H_x)^{-1}$ and $(K-\kappa_x(H_x))^{-1}$, which is entirely acceptable for this almost-everywhere pointwise assertion. It is not a uniform estimate as the point approaches a constraint boundary.

### 6.3 The reversed deficit controls the truncated density error

From (D1) with the arguments reversed and $\mu_\ell\ge1$,

\[
D(y,x)\ge\lambda_{\min}(H_x)\operatorname{tr}\widehat A_y
-(n+1)\widehat N_y.
\tag{D10}
\]

Choose a countable family of smooth scalar cutoffs $\chi_l\in[0,1]$ on the positive cone, equal to one on $l^{-1}I\le H\le BK I$, zero when the least eigenvalue is below $(2l)^{-1}$, and compactly supported in a slightly larger bounded spectral range. Set

\[
\widehat A^{(l)}(x)=\chi_l(H_x)\widehat A(x,H_x).
\]

The upper spectral cutoff can be taken identically one throughout the actual capped range. Hence, wherever $\widehat A^{(l)}\ne\widehat A$, one has $\operatorname{tr}H_y^{-1}>l$. Choose $l$ so large that

\[
l>\frac{2(n+1)}{\lambda_{\min}(H_x)}
\]

and that $\chi_l$ is identically one in a matrix neighborhood of $H_x$. Since $\operatorname{tr}\widehat A_y=\widehat N_y\operatorname{tr}H_y^{-1}$, (D10) yields

\[
|\widehat A_y-\widehat A^{(l)}_y|
\le C_xD(y,x)
\tag{D11}
\]

everywhere the density has been modified, and the inequality is trivial elsewhere. This proves that **(D(y,x)), not (D(x,y)), is the needed orientation**. The fixed positive matrix $H_x$ must occur as the second argument to produce the coercive term $\lambda_{\min}(H_x)\operatorname{tr}\widehat A_y$.

### 6.4 Mollification and removal of null sets

For each fixed $l$, $\widehat A^{(l)}\in W^{1,2}_{\rm loc}$. Indeed it is a smooth function of $(x,H)$ with bounded first derivatives on the relevant compact spectral range, composed with the already established $W^{1,2}$ field $H$. The spatial derivative here is the full derivative: the smooth (x)-dependence of $g,r,\tau$, and the (H)-dependence of the coefficients, are included.

Let $\rho_h$ be a smooth compactly supported probability mollifier. Distributional closedness of $\mathcal B$ gives $d(\rho_h*\mathcal B)=0$ in the smaller chart. The first derivative of the mollifier is bounded by $Ch^{-d-1}$, so (D11) and the multiplier-mass bounds imply

\[
\left|d\bigl(\rho_h*\Theta_{A^{(l)}}\bigr)(x)\right|
\le C_x\frac{I_h(x)}h.
\tag{D12}
\]

The right-hand side tends to zero along the dyadic scales at the points in (D9).

Before selecting $l=l(x)$, remove the null sets of non-Lebesgue points of the weak derivatives of **all** integer-indexed truncations. This is a countable union of null sets. At every remaining point,

\[
d(\rho_h*\Theta_{A^{(l)}})(x)\longrightarrow d\Theta_{A^{(l)}}(x).
\]

Equation (D12) therefore gives $d\Theta_{A^{(l)}}(x)=0$. Since the cutoff is identically one near $H_x$, this equals the localized weak derivative of the original smooth matrix function $\Theta_A(x,H)$ evaluated at $H_x$. Thus the first assertion of (3.10) follows.

The positive-root formula is smooth on the positive cone and gives

\[
\Theta_A=\frac{\widehat H^{n-1}}{(n-1)!}.
\]

Apply the same truncated chain rule at the point. Then

\[
0=d\Theta_A
=d\widehat H\wedge\frac{\widehat H^{n-2}}{(n-2)!},
\]

which is the second assertion of (3.10).

## 7. What is and is not established from the capped VI

The argument above uses only the regularity actually obtained from the deficit estimate. It does not assume that $H$, $A$, or the positive root is initially smooth, and it does not assume global $W^{1,1}$ regularity of $A$. The needed truncated densities are Sobolev because $H\in W^{1,2}_{\rm loc}$ has already been proved.

The logical order must remain:

\[
\text{VI/existence and multiplier construction}
\ \Longrightarrow\ \boxed{\text{P9, if independently proved}}
\ \Longrightarrow\ (3.8)\ \Longrightarrow\ (3.9)\ \Longrightarrow\ (3.10).
\]

The box cannot be omitted. Neither the integrability $A,N\in L^1$, nor positivity of $H$, nor the existence of finite multiplier measures supplies the order-$h^2$ deficit estimate by itself. This audit gives no counterexample to the complete capped VI statement; it simply does not replace the missing derivation of (P9) with a stronger regularity hypothesis.

The manuscript should explicitly preserve these scope restrictions:

1. The regularity and energy statements here are at fixed cap. Later cap-independent estimates need a separate argument.
2. The localized closedness assertion concerns the derivative of a smooth matrix function evaluated through spectral truncations. It is not global distributional closedness of $\Theta_A$.
3. Singular multiplier pairings must remain with smooth convolutions or in two independent variables. Arbitrary $L^\infty$ representatives cannot be evaluated directly against singular multipliers.
4. The closedness proof uses strict feasibility twice: positivity controls the lower multiplier and a positive cap gap controls the upper multiplier. It does not extend to cap-contact points by this argument.
5. Any weakening of (P9) from $O(h^2)$ to $O(h)$ loses both the $O(t)$ Gaussian estimate needed for $W^{1,2}$ and the summable control needed for the differentiated mollifier in (D12).

