# Independent conditional audit of Section 4

## Verdict and exact assumptions

The argument in Section 4, including (4.9)--(4.15), is valid provided that the preceding Gaussian deficit and multiplier estimates (3.8), the fixed-cap Sobolev and weighted-energy conclusions (3.9), the mass bounds (2.6), and the closedness identities already stated in the manuscript have actually been proved. In particular, this audit does not itself prove (P9), which is proved in the separate Section 3 supplement.

I found no additional fatal gap in the strong scalar pairing, the diagonal mollification argument, the uniform-integrability argument, or the direction of the limiting inequality. Several details deserve expansion in a standalone proof, and are supplied below.

The distinction between two kinds of constants is essential. Fixed-\(K\) constants are sufficient for the convergence arguments (4.9), (4.12)--(4.15), and reverse Fatou. The final cap-independent upper bound in (4.1), however, requires the multiplier estimates in (3.8) with the advertised \(CKt\) bound and the mass bounds with constants independent of \(K\). A replacement of these by unspecified \(C_Kt\) bounds would not justify the uniform conclusion of (4.1).

At a fixed cap, use the following established data on nested coordinate charts:

* \(H>0\) almost everywhere, \(H\le CKI\), and \(\partial\bar\partial H=0\) distributionally.
* \(H,w_\ell=\sqrt{W_\ell}\in W^{1,2}_{\rm loc}\), with \(W_\ell\in L^1_{\rm loc}\).
* \(\widehat N=\sum_\ell c_\ell W_\ell\), \(\widehat A=\widehat N H^{-1}\), and
  \[
  \int \widehat N\sum_i|H^{-1/2}(\partial_iH)H^{-1/2}|^2<\infty.
  \]
* The actual coefficients \(c_\ell(x,H)\) in the two scalar laws have bounded first derivatives on the bounded semidefinite cone at fixed \(K\). This stronger statement about the coefficients, unlike one merely asserting smoothness on the open positive cone, follows here from their dependence on shifted traces \(4+q_j\), smooth background metrics, and the fixed smooth function \(r\).
* The positive current \(\mathfrak A=\widehat A\,dx+\Pi_{\rm lo}\) equals \(\mathcal B+\Pi_{\rm up}\), with \(d\mathcal B=0\).
* The three bounds of (3.8) hold on all required nested subcharts. The lower multiplier is singular, although several estimates below would also apply to an absolutely continuous positive component.

No global Sobolev regularity of \(\widehat A\), and no values of \(H\) on the singular support of a multiplier, are needed.

## 1. Kernel identities and normalizations

The probability measure

\[
d\mu(s)=\frac{b^{b+1}}{\Gamma(b+1)}
s^{-b-2}e^{-b/s}\,ds
\]

has

\[
\int d\mu=1,\qquad \int s\,d\mu=1,\qquad
\int s^2\,d\mu=\frac b{b-1}.
\]

Thus both \(P_t=K_{0,t}\) and \(L_t=K_{1,t}\) have mass one. The second real moment of \(P_t\) is \(tI/2\), because the heat kernel of \(\Box_0=\frac14\Delta_{\mathbb R^{2n}}\) has real coordinate variance \(t/2\), and \(\int s\,d\mu=1\).

Differentiating the Gaussian under the mixture gives exactly

\[
\dot P_t=\Box_0L_t,\qquad \dot L_t=\Box_0K_{2,t},
\]

\[
\partial_jL_t=-\frac{\bar z_j}{t}P_t,\qquad
\bar\partial_i\partial_jK_{2,t}
=\frac{z_i\bar z_j}{t^2}P_t-\frac{\delta_{ij}}tL_t.
\]

The explicit polynomial formula in the manuscript yields

\[
P_t\le CL_t,\quad |t\dot K_{a,t}|\le CK_{a,t},\quad
|\nabla L_t|\le Ct^{-1/2}L_t.
\]

The relevant absolute second moments are finite. In particular,

\[
\int z_i z_j\dot P_1(z)\,dz=\frac{\delta_{ij}}2,
\qquad
\int |\dot P_1(z)|\,|z|^2\,dz<\infty.
\tag{S1}
\]

The first identity follows by differentiating the second moment of \(P_t\). The sign in this formula is positive.

The Gaussian estimates pass to \(P_t,L_t\) by integrating in \(s\). For \(st\) above a fixed small time, the integrable endpoint bounds and multiplier masses give a bounded expression, which is at most a constant times \(st\). The moment \(\int s^2d\mu<\infty\) is enough for the \(L_t\) bound.

The large choice of \(b\) makes the stated localization errors harmless. For example, away from \(z=0\), \(L_t(z)=O(t^b)\) and \(\Box_0L_t(z)=O(t^b)\), with the appropriate inverse powers of \(|z|\). The less rapidly decaying \(K_{2,t}\) still has a large positive power of \(t\). Compactly supported modifications of \(H,w_\ell,q,c_\ell\), made outside a neighborhood of the support of \(\psi\), therefore contribute \(o_K(t^2)\) at all the derivative orders actually used. Multiplication by an \(L^1\) endpoint density or a finite multiplier measure preserves the required small error.

## 2. The exact coefficient in the two quadratic identities

The twice-contracted pluriclosed equation is

\[
\sum_{i,j}\bar\partial_i\partial_jH_{i\bar j}=\Box_0q.
\]

Consequently, with \(U=L_t*H\), \(u=L_t*q\), and \(\zeta=\overline{x-y}\),

\[
B_t=\frac1{t^2}\int P_t(x-y)\zeta^*H_y\zeta\,dy
=\dot u+\frac ut+o_K(t).
\]

The coefficient of \(u/t\) is exactly one. Moreover \(0\le B_t\le CK/t\).

For positive matrices \(A'\) and \(H_y\),

\[
H_yA'H_y\le (A':H_y)H_y.
\]

Indeed, the largest eigenvalue of \(H_y^{1/2}A'H_y^{1/2}\) is at most its trace. Vector-valued Cauchy--Schwarz therefore gives

\[
\left|\frac1t\int P_t\gamma H_y\zeta\,dy\right|_{A'}^2
\le B_t\int P_t|\gamma|^2(A':H_y)\,dy.
\]

Here again the leading constant is exactly one. These exact constants are important: the positivity margin later used is only of order \(f/J\), and an uncontrolled fixed multiplicative constant in the leading term could destroy it.

## 3. Differentiation of the deficit functional and choice of times

The formula for \(D(x,y)\) with coefficients frozen at \(x\), together with \(\dot P_t=\Box_0L_t\), gives (4.6). The only time derivative of the coefficient \(\psi f(u)c_\ell\) is through \(u\); \(c_\ell(x,H_x)\) is independent of the convolution time. The endpoint densities are integrable, and the kernel derivative estimates justify differentiation for every \(t>0\).

The elementary sequence selection in (4.5) is correct. If \(F(t)\ge0\), \(F(t)\le C_Kt\), and \(F\) is differentiable, then

\[
\limsup_{t\downarrow0}\left(F'(t)-\frac{F(t)}t\right)\ge0.
\]

Otherwise, for some \(\epsilon>0\),
\[
\left(\frac{F(t)}t\right)'\le-\frac\epsilon t
\]
near zero, and integration would force \(F(t)/t\) to be unbounded as \(t\downarrow0\). Hence a sequence can be chosen with
\[
F'(t_\nu)\ge F(t_\nu)/t_\nu-o(1).
\]
One may subsequently take subsequences for the difference quotients without losing this property.

For completeness, the integration-by-parts identity (4.7) also has the correct signs. If \(s=\psi f(u)\), closedness of \(\mathcal B\) gives

\[
\int s\,\Box_0U:d\mathcal B
=-2(\partial s,v)_{\mathcal B}
+(\partial s,\partial u)_{\mathcal B}.
\]

Using \(\partial s=f\partial\psi-\psi\varrho\,\partial u\) gives the difference of squares in (4.7), its cross term, and
\[
-f(\partial\psi,\partial u)_{\mathcal B}
=-\bigl(\partial\psi,\partial\Phi(u)\bigr)_{\mathcal B}
=\int\Phi(u)\,dd^c\psi\wedge\mathcal B.
\]
Replacing \(\mathcal B\) by \(\mathfrak A-\Pi_{\rm up}\) yields exactly the displayed remainder \(\mathcal R_t\).

## 4. Proof of the strong scalar pairing (4.9)

Fix an active summand and write \(w=\sqrt{W_\ell}\), \(c=c_\ell\). All functions in this section can be localized on a larger chart; the tails were accounted for above.

### 4.1 Weighted products

At fixed \(K\), the weighted energy implies

\[
w\nabla q,\quad w\nabla c\in L^2.
\]

Indeed, \(W_\ell\le C_K\widehat N\), \(|\nabla H|\le C_K|Y|\), and
\[
|\nabla c|\le C_K(1+|\nabla H|).
\]
Together with \(w\in L^2\) this proves the assertion. Truncating \(w\) at height \(M\) and using the displayed integrable majorants proves
\[
wq,\ wc\in W^{1,2}.
\]
The chain rule, first on compact spectral ranges and then by exhaustion, gives
\[
\partial W_\ell=2w\,\partial w=-\mu_\ell W_\ell\,\operatorname{tr}Y.
\]
In particular \(W_\ell\in W^{1,1}_{\rm loc}\).

### 4.2 Strong convergence of the weighted gradient

The exact commutator identity is

\[
w_x\nabla u(x)
=\nabla L_t*(wq)(x)
-\int\nabla L_t(x-y)(w_y-w_x)q_y\,dy.
\tag{S2}
\]

After \(y=x+\sqrt t\,z\), the second term is

\[
\int \nabla L_1(-z)
\frac{w(x+\sqrt t\,z)-w_x}{\sqrt t}\,
q(x+\sqrt t\,z)\,dz.
\]

For each fixed \(z\), the difference quotient of \(w\) converges strongly in \(L^2(dx)\) to \(D_zw\). The translates of \(q\) are uniformly bounded and converge in measure to \(q\). Therefore their product converges strongly in \(L^2\) to \(qD_zw\). Its \(L^2\) norm is bounded by
\[
C_K|z|\,|\nabla L_1(z)|\,\|\nabla w\|_2,
\]
which is integrable in \(z\). The identity
\[
\int\nabla L_1(-z)z^{\mathsf t}\,dz=I
\]
shows that the commutator converges strongly to \(q\nabla w\). The first term in (S2) converges strongly to \(\nabla(wq)\). Hence

\[
w\nabla u\longrightarrow w\nabla q
\quad\text{strongly in }L^2.
\tag{S3}
\]

This is stronger than unweighted convergence of \(\nabla u\), and is precisely what the scalar pairing requires.

Set
\[
b_t=\psi f(u)c,\qquad b_*=\psi f(q)c.
\]
The functions \(b_t\) are uniformly bounded at fixed cap and converge in measure to \(b_*\). The product rule, (S3), and the already established \(L^2\) bounds for \(\nabla w,w\nabla c\) prove
\[
wb_t\longrightarrow wb_*
\quad\text{strongly in }W^{1,2}.
\tag{S4}
\]
For example, the only new derivative term is \(w\psi c f'(u)\nabla u\), and it converges strongly by (S3), boundedness of \(f'\), and convergence in measure of \(f'(u)\).

### 4.3 Symmetrization and the constant

Evenness and zero mass of \(\dot P_t\) give

\[
\int b_t\,\Box_0(L_t*W_\ell)\,dx
=-\frac12\int\dot P_1(z)\int
\frac{\delta w}{\sqrt t}\,
\frac{2\delta(wb_t)-(b_t(y)+b_t(x))\delta w}{\sqrt t}\,dx\,dz.
\tag{S5}
\]

The algebraic identity behind this formula is
\[
2\delta(wb_t)-(b_t(y)+b_t(x))\delta w
=(w_y+w_x)\delta b_t.
\]
For each fixed \(z\), the two quotients in (S5) converge strongly in \(L^2\) to
\[
D_zw,\qquad 2wD_zb_*.
\]
The second convergence follows from (S4), since
\[
\left\|\frac{\delta(wb_t-wb_*)}{\sqrt t}\right\|_2
\le |z|\|\nabla(wb_t-wb_*)\|_2,
\]
and the bounded factors \(b_t(y)+b_t(x)\) converge in measure. Both quotient norms are bounded by \(C_K|z|\), permitting integration against \(|\dot P_1|\).

Using (S1), the limit of (S5) is

\[
-\frac14\int\nabla W_\ell\cdot\nabla b_*\,dx
=-\int(\partial b_*,\partial W_\ell)_I\,dx.
\]

This establishes (4.9) with the stated sign and normalization. All pairings are finite, because \(\nabla W_\ell=2w\nabla w\) and \(w\nabla b_*\in L^2\).

## 5. The pointwise deficit-square estimate

Write

\[
e_x(y)=\sqrt{\widehat N_x}
\min\{1,|H_x^{-1/2}H_yH_x^{-1/2}-I|\}.
\]

If the norm in the minimum is at most one, then
\[
\widehat A_x^{1/2}(H_y-H_x)
=\sqrt{\widehat N_x}(Z_{xy}-I)H_x^{1/2}
\]
and the error term in (4.11) alone controls the left-hand side.

Otherwise \(e_x(y)=\sqrt{\widehat N_x}\), and (3.7) gives
\[
\widehat A_x:H_y\le D(x,y)+(n+1)\widehat N_x.
\]
Apply the positive-matrix inequality in Section 2 to \(H_y\zeta\), and use \(H_x,H_y\le CKI\). The triangle inequality yields

\[
|(H_y-H_x)\zeta|_{\widehat A_x}
\le\sqrt{D(x,y)}\sqrt{\zeta^*H_y\zeta}
+C_Ke_x(y)|\zeta|.
\]

Oddness removes the constant \(H_x\) in the formula for \(v\). Cauchy--Schwarz and the second moment of \(P_t\) then give

\[
|v|_{\widehat A_x}
\le\sqrt{B_tD_t^a}+C_K\sqrt{\mathfrak q_t},
\qquad
\mathfrak q_t=\frac1t\int P_t(x-y)e_x(y)^2\,dy.
\]

The coefficient of \(\sqrt{B_tD_t^a}\) remains exactly one.

## 6. The common gradient bound and the diagonal issue

### 6.1 A bound independent of the parameter \(x\)

For each fixed good \(x\), the map
\[
V\longmapsto\sqrt{\widehat N_x}
\min\{1,|H_x^{-1/2}VH_x^{-1/2}-I|\}
\]
is globally Lipschitz in the matrix \(V\). Its Lipschitz constant may depend on \(x\), which is harmless for composing with \(H\).

On the set \(|Z_{xy}-I|<1\),
\[
H_y\le2H_x,\qquad
\|H_x^{-1/2}H_y^{1/2}\|_{\rm op}\le\sqrt2.
\]
For each active power,
\[
W_{\ell,x}\le 2^{n\mu_\ell}W_{\ell,y}.
\]
The positive fixed-\(K\) bounds on the coefficients consequently imply
\[
\widehat N_x\le C_K\widehat N_y.
\]
Differentiating in \(y\), while \(x\) is held fixed, gives
\[
|\nabla_y e_x(y)|^2
\le C_K\widehat N_y|Y_y|^2=:g_*(y)\in L^1_{\rm loc}.
\tag{S6}
\]
Outside that set the minimum is constant. On its boundary level set, locality of weak derivatives gives the same estimate almost everywhere. Constants converting real to complex derivative norms can be absorbed in \(C_K\).

It is essential that \(g_*\) is independent of the parameter \(x\).

### 6.2 Why the diagonal endpoint \(y=x\) is legitimate

A direct appeal to absolute continuity on lines for every family member \(e_x\) would not be sufficient: a family of exceptional sets can contain the diagonal. The source's separate mollification argument resolves this issue.

Fix a displacement \(h\) small enough that the segment stays in the intermediate chart. For each fixed good parameter \(x\), mollify only in \(y\):
\[
e_x^\epsilon=\rho_\epsilon*e_x.
\]
Jensen's inequality and (S6) give
\[
|\nabla e_x^\epsilon(y)|^2\le(\rho_\epsilon*g_*)(y).
\]
The ordinary fundamental theorem of calculus along the segment yields
\[
|e_x^\epsilon(x+h)-e_x^\epsilon(x)|^2
\le |h|^2\int_0^1(\rho_\epsilon*g_*)(x+sh)\,ds.
\tag{S7}
\]

For almost every \(x\), both \(x\) and \(x+h\) are Lebesgue points of \(H\). Because the matrix map defining \(e_x\) is Lipschitz for this fixed \(x\), the left side tends to
\[
|e_x(x+h)-e_x(x)|^2=e_x(x+h)^2.
\]
This endpoint convergence is justified by Lebesgue differentiation of \(H\) itself and does not require a parameter-independent exceptional set for arbitrary Sobolev compositions.

For the right side of (S7),
\[
\left\|\int_0^1[(\rho_\epsilon*g_*)-g_*](\,\cdot+sh)\,ds\right\|_{L^1}
\le\|\rho_\epsilon*g_*-g_*\|_{L^1}\to0.
\]
Choose a subsequence in \(\epsilon\) for this fixed \(h\); it is common to almost every \(x\). Passage to the limit proves
\[
e_x(x+h)^2
\le |h|^2\int_0^1g_*(x+sh)\,ds
\tag{S8}
\]
for almost every \(x\).

Both sides are jointly measurable in \((x,h)\). Since (S8) holds for almost every \(x\) for each fixed \(h\), Fubini's theorem gives it for almost every pair. This is enough for the subsequent integration with \(h=\sqrt t\,z\). No assertion of validity on every line or every diagonal point is being made.

## 7. Local uniform integrability of \(\mathfrak q_t\)

Extend \(g_*\) by zero outside an intermediate chart. For \(x\) in the smaller chart and \(|h|\) below a fixed margin, (S8) bounds the near part of \(\mathfrak q_t\) by

\[
R_t(x)=\int P_1(z)|z|^2\int_0^1g_*(x+s\sqrt t\,z)\,ds\,dz.
\]

Translation continuity in \(L^1\), dominated by \(2\|g_*\|_1|z|^2P_1(z)\), gives

\[
R_t\longrightarrow
\left(\int P_1(z)|z|^2\,dz\right)g_*
\quad\text{strongly in }L^1.
\]
Thus the family \(R_t\) is uniformly integrable as \(t\downarrow0\).

The far part uses only \(e_x(y)^2\le\widehat N_x\). The polynomial tail gives, for a fixed \(\delta>0\),

\[
\frac1t\int_{|z|>\delta/\sqrt t}P_1(z)\,dz
=O(t^b).
\]
Hence the far part is bounded by \(Ct^b\widehat N_x\) and tends to zero in \(L^1\). The near part is nonnegative and dominated by \(R_t\); the far part is itself \(L^1\)-convergent. Therefore \(\{\mathfrak q_t\}\) is locally uniformly integrable.

The source correctly claims uniform integrability, not strong convergence of \(\mathfrak q_t\) to a specified energy. The latter would require an additional argument and is unnecessary here.

## 8. Positivity margin, (4.15), and the singular measure

Since \(\varrho(u)=\beta f(u)/(4+u)\),

\[
f(u)-u\varrho(u)\ge\frac{f(u)}J.
\]

At fixed \(K\), \(u\le CK\), so the right-hand side has a positive uniform lower bound \(m_K\). Using the exact identity for \(B_t\),

\[
f(u)+\varrho(u)t\dot u-\varrho(u)tB_t
=f(u)-u\varrho(u)+o_K(1).
\]
The bound \(tB_t\le CK\) allows one to choose a fixed \(\delta_K>0\) such that, for all sufficiently small \(t\),

\[
f(u)+\varrho t\dot u-(1+\delta_K)\varrho tB_t\ge0
\]
throughout the required smaller charts.

Squaring the pointwise estimate of Section 5 with Young's inequality gives
\[
\varrho|v|_{\widehat A}^2
-\bigl(f(u)+\varrho t\dot u\bigr)\frac{D_t^a}{t}
\le C_K\mathfrak q_t.
\tag{S9}
\]
The \(K\)-dependent constant is used only to establish uniform integrability of the positive parts on this fixed-cap limit process.

For \(\Pi_{\rm lo}\), the exact matrix Cauchy--Schwarz estimate gives
\[
|v|_{\Pi_{\rm lo}}^2\le B_t\,(P_t*H):\Pi_{\rm lo}.
\]
Consequently its corresponding deficit-minus-square expression is nonpositive. All quantities paired with this singular measure are smooth convolutions. No value of \(H_x\) on its support is used.

## 9. The one-sided limit and reverse Fatou

Along a subsequence of the times selected in Section 3, Sobolev difference quotients of \(H\) converge almost everywhere in \((x,z)\), with the weight \(P_1(z)\,dz\). The frozen second-order expansion gives

\[
\lim_{\nu\to\infty}\frac{D(x,x+\sqrt{t_\nu}z)}{t_\nu}
=\frac12\sum_\ell c_\ell W_\ell
\left(\operatorname{tr}(Y_z^2)+\mu_\ell(\operatorname{tr}Y_z)^2\right).
\]

The covariance \(I/2\) of \(P_1\) and the Taylor coefficient \(1/2\) give precisely the complex derivative energy \(\mathcal E\). Fatou in \(z\) therefore yields

\[
\liminf_{\nu\to\infty}\frac{D_{t_\nu}^a(x)}{t_\nu}\ge\mathcal E(x)
\quad\text{almost everywhere}.
\tag{S10}
\]

The direction is a lower bound, which is the correct direction because \(D_t^a/t\) enters (S9) with a minus sign.

At Lebesgue points of the Sobolev fields,
\[
u\to q,\quad v\to p,\quad\partial u\to\partial q,\quad t\dot u\to0.
\]
For the last assertion, \(t\dot L_t\) has zero mass and absolute value bounded by \(CL_t\); subtract the central value of \(q\). Thus the pointwise upper limit of the left side of (S9) is at most

\[
\varrho(q)|p|_{\widehat A}^2-f(q)\mathcal E.
\tag{S11}
\]

Since the positive parts in (S9) are uniformly integrable, the same upper bound holds after integration with \(\psi\). A precise version of the needed reverse-Fatou statement is: if the positive parts of integrable \(F_\nu\) are uniformly integrable on a finite-measure region, then
\[
\limsup_\nu\int F_\nu\le\int\limsup_\nu F_\nu,
\]
with the usual extended-integral convention when the negative part diverges. To prove it, apply ordinary reverse Fatou to \(F_\nu\wedge M\), whose upper bound is \(M\), and then let \(M\to\infty\), using uniform integrability of the positive tails. The source's instruction to truncate from above is therefore correct.

## 10. The remaining square and reconstruction of (4.1)

For \(z=v-\partial u\), complete the square:

\[
-\psi\varrho|z|_{\mathfrak A}^2
-2f(\partial\psi,z)_{\mathfrak A}
=-\psi\varrho\left|z+\frac f{\psi\varrho}\partial\psi\right|_{\mathfrak A}^2
+\frac{f^2}{\psi\varrho}|\partial\psi|_{\mathfrak A}^2.
\]

Because \(\psi\) is a square of a smooth function, \(|\partial\psi|^2/\psi\) has a bounded extension (set to zero at zero points when necessary for a pointwise bound), and \(f^2/\varrho\le C\) uniformly in \(K\). The positive remainder is bounded by a fixed multiple of the trace measure of \(\mathfrak A\).

On \(\Pi_{\rm lo}\), use this bound directly. On the absolutely continuous part, apply reverse Fatou to the completed-square expression. If the limiting negative square had infinite integral, the upper limit of \(F'(t)-F(t)/t\) would be \(-\infty\), contradicting the selected times.

All the other limiting terms are finite at fixed cap. In particular,

\[
|p|_{\widehat A}^2\le q\widehat N|Y|^2
\]
follows from Cauchy--Schwarz in a flat unitary basis diagonalizing \(H\). The energy and the scalar pairing were already shown to be integrable. The shift used in completing the square is also square integrable with its indicated weight. Therefore the square can be expanded after the limit, yielding the claimed integrability of the positive square in (4.1).

Combining (S11), (4.9), and this completed-square limit with the bounded multiplier and partition terms gives

\[
\begin{aligned}
\sum_j\int\Big[
&\psi f\mathcal E
+\psi\varrho\bigl(|p-\partial q|_{\widehat A}^2-|p|_{\widehat A}^2\bigr)
+2f(\partial\psi,p-\partial q)_{\widehat A}\\
&+\sum_\ell\frac1{\mu_\ell}
(\partial(\psi f c_\ell),\partial W_\ell)_I
\Big]\,dx\le C.
\end{aligned}
\]

The scalar-pairing term has the plus sign shown here because (4.9) produces a minus sign on the right side of the differentiated identity before that term is moved to the left.

## 11. Uniformity of the multiplier and partition remainders

These parts of Section 4 also withstand checking, conditional on the stated earlier uniform bounds.

### 11.1 The estimates in (4.8)

The support deficit controls
\[
|H_y-KU_y(W_x)|^2\le CK\,\mathfrak g(y,x).
\]
Lipschitz dependence of \(U_y(W_x)\) on \(y\), the second moment of \(L_t\), and the third bound in (3.8) give
\[
\iint L_t(x-y)|H_y-KU_x(W_x)|^2\,dy\,d\sigma(x)
\le CK^2t.
\]
Subtracting \(KU_x(W_x)\) inside the differentiated convolution and using
\[
\int|\nabla L_t|^2/L_t\le C/t
\]
proves \(\int|\nabla U|^2\,d\sigma\le CK^2\).

For the second estimate, write
\[
W_x:H_y=K\rho_y(W_x)-\mathfrak g(y,x).
\]
The gap term is bounded by \(|t\dot P_t|\le CP_t\) and (3.8), giving \(CK\). In the support-function term, the constant and linear Taylor terms vanish against \(\dot P_t\) by zero mass and evenness. The uniform quadratic Taylor remainder, the absolute second moment of \(\dot P_t\), and \(K\|\Pi_{\rm up}\|\le C\) give a cap-independent bound. Thus
\[
\int|W:\Box_0U|\,d\sigma\le CK.
\]

### 11.2 Large and small values of \(u\)

On \(u\ge c_1K\), \(f(u)\le C/K\) and \(\varrho(u)\le C/K^2\). The two preceding estimates bound all upper-multiplier terms in \(\mathcal R_t\).

On \(u<c_1K\), Markov's inequality for the probability kernel \(L_t\) shows that a fixed positive amount of its mass lies where \(q_y\le3c_1K\), within the intermediate chart. For sufficiently small fixed \(c_1\), this implies \(\kappa_y(H_y)\le K/2\), hence \(\mathfrak g(y,x)\ge cK\). The integrated upper-deficit estimate yields
\[
\sigma\{u<c_1K\}\le Ct.
\]
Positivity of \(H\) and the pointwise kernel derivative bounds give
\[
|\nabla U|\le Cu/\sqrt t,\qquad |\Box_0U|\le Cu/t.
\]
The uniform scalar bounds \(uf(u)\le C\), \(\varrho(u)u^2\le C\), together with the \(Ct\) measure estimate, bound the remaining integrals by \(C\). Therefore \(|\mathcal R_t|\le C+o_K(1)\).

### 11.3 Cancellation of the \(\Phi\) terms

On overlapping compact chart supports, coordinate distances, volume densities, and positive-matrix traces are uniformly comparable. The explicit polynomial kernels then show that the two smoothed traces at a common time are comparable up to additive \(o_K(t)\) errors. If \(u,v\) are comparable, the estimate \(sf(s)\le C\) gives
\[
|\Phi(u)-\Phi(v)|\le C,
\]
uniformly in \(K\); additive small errors are harmless because \(f\) is uniformly bounded.

At each point choose one contributing chart and subtract its value of \(\Phi(u)\) from all terms. This is allowed even against a singular signed current: the coefficient functions being paired are smooth convolutions, and the selected comparison value is merely a bounded measurable common scalar. The identity \(\sum_jdd^c\psi_j=0\) cancels the common part exactly. The mass bound for \(\mathcal B\) bounds the remaining sum uniformly.

These are the only places where a numerical \(C\) survives the limiting argument. The fixed-\(K\) constants used in (S2)--(S10) supply convergence or uniform integrability and do not appear as additive errors in the final inequality.

## 12. Recommended scope of a paper-style rewrite

A justified rewrite may present Section 4 as a conditional proposition with the preceding deficit estimates stated as hypotheses. It should include:

1. The weighted commutator proof of \(w\nabla u\to w\nabla q\), rather than invoking an unweighted mollification theorem.
2. The common majorant \(g_*\) and the mollification proof of the diagonal estimate, rather than a bare appeal to ACL.
3. The distinction between the lower limit of \(D_t^a/t\) and the upper limit of the deficit-minus-square expression.
4. The exact coefficient one in the two quadratic identities, since the \(f/J\) margin is small.
5. The uniformity ledger separating constants needed only at fixed cap from the constants surviving in (4.1).

No stronger regularity assumption is needed for these steps. Conversely, this successful conditional audit does not itself supply the order-\(h^2\) estimate in (P9) or the later geometric implications; those are proved in the other audit components.

