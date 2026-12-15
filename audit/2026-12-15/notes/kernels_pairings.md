# Independent audit of R28: kernels, local regularization, and exact pairings

## Conclusion and scope

**P1–P6 are valid, with the chart-interior convention made explicit below.** The first-order matrix formula in P5 has the correct transpose, adjoint, and sign for the manuscript's reversed trace pairing. P6 has a useful exact formula, obtained by integration by parts:

\[
\int_{\mathbb R^{2n}}L_h(x,y)\,dx
=
\bigl(w_h*[\operatorname{Hess}_{\mathbb C}\theta
-(\Box_0\theta)I]\bigr)(y).
\tag{A}
\]

Consequently its norm is \(O(h^2)\), uniformly in \(y\). This validates the proposed integration-by-parts proof of P6. The estimate applies to the kernel's average in \(x\), and therefore to a matrix frozen at \(y\). It does not by itself give an \(O(h^2)\) bound after multiplication by an arbitrary bounded matrix field depending on \(x\).

The exact identity P4 is rigorous: first show that \(\mathcal B_h\) is an \(L^1\), closed form, then extend the affine constraint to this class by closed \(L^1\) approximation. No product of the original singular measure \(\mathcal B\) with \(H\) occurs.

This note audits the statements in Section 3.2–3.3, plus the immediately relevant cutoff estimates. It assumes that Section 2 has produced a finite, real, closed order-zero current \(\mathcal B\); it does not independently prove its existence. It does not certify P7–P9 or any later estimate.

| Assertion | Result | Qualification |
|---|---|---|
| P1 | Valid | The radial volume constant must correspond to the manuscript's \(dx\). |
| P2 | Valid | Strong \(L^1\) approximation is for closed \(L^1\) forms. It is not strong \(L^1\) approximation of a singular measure. |
| P3 | Valid | The simultaneous partition cancellation makes \(\mathcal B_h\) an \(L^1\) form. It need not be smooth or positive. |
| P4 | Valid | Requires the stated affine constraint, \(H\in L^\infty\), and \(dd^c\omega=0\). |
| P5 | Valid | Precisely the displayed \(L_hW+WL_h^*\) formula under the manuscript's trace convention. |
| P6 | Valid | Integrate the full compactly supported \(x\)-kernel, with \(y\) fixed. |
| Terms with second derivatives of cutoffs | \(O(Kh^2\|\mathcal B\|)\) | Here \(\|\mathcal B\|\) means total variation in any fixed equivalent form norm. |

No actual false assertion was found in P1–P6. The additional regularity and support details supplied below are proofs and clarifications, not changes in the mathematical claim.

## 1. Conventions, measures, and local convolution

Write \(z_j=x_j+iy_j\), \(d=2n\), and

\[
\partial_j=\frac12(\partial_{x_j}-i\partial_{y_j}),\qquad
\bar\partial_j=\frac12(\partial_{x_j}+i\partial_{y_j}).
\]

The manuscript uses

\[
d^c=\frac i2(\bar\partial-\partial),\qquad
dd^c=i\partial\bar\partial,\qquad
\Box_0=\sum_j\partial_j\bar\partial_j
=\frac14\Delta_{\mathbb R^{d}}.
\]

Its coordinate volume is

\[
dx=\bigwedge_j(i\,dz_j\wedge d\bar z_j)
=2^n\,d\lambda_{2n}.
\]

Thus, if \(r=|z|\) is the ordinary Euclidean radius, the radial volume constant is
\(b_d=2^n|\mathbb S^{d-1}|\). Taking \(b_d\) to mean this constant makes the normalization in P1 exact. Equivalently one can perform every computation with ordinary real Lebesgue measure and modify the common normalization constants consistently. The Dirac distribution \(\delta_0\) always has mass one, namely \(\langle\delta_0,\phi\rangle=\phi(0)\).

A real order-zero \((n-1,n-1)\)-current on a chart is represented by a finite Hermitian matrix-valued measure \(M=(M_{ij})\). Its convention is

\[
\langle\mathcal B,U\rangle
=\int\operatorname{tr}(U\,dM)
=\sum_{i,j}\int U_{i\bar j}\,dM_{ji}
\]

for smooth compactly supported test \((1,1)\)-forms
\(U=i\sum U_{i\bar j}dz_i\wedge d\bar z_j\).
For a positive current we may write \(dM=W\,d\sigma\), with
\(\sigma=\operatorname{tr}M\), \(W\ge0\), and \(\operatorname{tr}W=1\) almost everywhere for \(\sigma\).
For a signed current use a positive total-variation measure \(\sigma\) and a Hermitian polar \(W\); one must not impose \(\operatorname{tr}W=1\) in that case.

All convolutions are coefficientwise. If \(v\in L^1(\mathbb R^d)\), then

\[
(v*M)(x)=\int v(x-y)W(y)\,d\sigma(y)
\]

exists for Lebesgue almost every \(x\), is an \(L^1\) matrix function, and satisfies
\(\|v*M\|_1\le\|v\|_1\int|W|\,d\sigma\).
If \(v\in W^{1,1}\), then \(v*M\in W^{1,1}\) and its first derivatives are \((\nabla v)*M\). These are componentwise Young/Tonelli estimates. Pointwise divergence on a null set is harmless.

For a cutoff \(\theta\Subset\Omega\), choose \(h<\operatorname{dist}(\operatorname{supp}\theta,\partial\Omega)\). More formally, multiply the local coefficients of \(\mathcal B\) by a smooth auxiliary cutoff equal to one on the closed \(h\)-neighborhood of \(\operatorname{supp}\theta\), then extend by zero to \(\mathbb R^d\). The convolution is independent of that extension on the needed neighborhood. Closedness of the convolution is asserted only there. Extending a current by zero across the chart boundary does not in general preserve its closedness globally.

The compactness and finite atlas in the manuscript provide a common positive support margin and hence a single sufficiently small \(h\).

## 2. P1: kernel equation and estimates

Put

\[
I_\chi=\int_0^1\chi(t)\,dt,\qquad
c=\frac1{b_d I_\chi},\qquad
k_h(r)=\frac{c}{h}\,r^{1-d}\chi(r/h).
\]

Then \(k_h\ge0\), is supported in \(\overline B_h\), has mass one, and is integrable at the origin. Define its radial tail

\[
T_h(r)=\int_r^h k_h(u)b_du^{d-1}\,du
=\frac1{I_\chi}\int_{r/h}^1\chi(t)\,dt.
\]

The proposed derivative and corresponding function are

\[
w'_h(r)=-\frac{4T_h(r)}{b_dr^{d-1}},\qquad
w_h(r)=\frac4{b_d}\int_r^h s^{1-d}T_h(s)\,ds.
\]

Thus \(w_h\ge0\), and \(w_h=0\) for \(r\ge h\). Both \(w_h\) and \(\nabla w_h\) are integrable near zero: their leading singularities are respectively \(r^{2-d}\) and \(r^{1-d}\) when \(d>2\). The manuscript works in \(d\ge6\).

For \(r>0\),

\[
\frac14\left(w''_h(r)+\frac{d-1}{r}w'_h(r)\right)
=k_h(r).
\]

The origin flux is

\[
\lim_{r\downarrow0}\frac14b_dr^{d-1}w'_h(r)
=-\lim_{r\downarrow0}T_h(r)=-1.
\]

There is no boundary term at \(r=h\): the smooth cutoff is flat there, and both the function and its radial flux vanish. Integration by parts on punctured balls therefore gives, as scalar distributions relative to \(dx\),

\[
\boxed{\Box_0 w_h=k_h-\delta_0.}
\]

Because \(\chi\) is nonincreasing,

\[
T_h(r)\le
\frac{h-r}{hI_\chi}\chi(r/h).
\]

Hence, for \(0<r<h\),

\[
|w'_h(r)|\le4(h-r)k_h(r)\le4h\,k_h(r).
\]

The radial function \(k_h\) is nonincreasing. Integrating the preceding estimate from \(r\) to \(h\) yields

\[
0\le w_h(r)\le 4h\int_r^h k_h(s)\,ds
\le4h(h-r)k_h(r)\le4h^2k_h(r).
\]

This proves both pointwise inequalities in P1. In particular,

\[
\|\nabla w_h\|_1\le4h,\qquad \|w_h\|_1\le4h^2.
\]

An exact useful identity is

\[
\|w_h\|_1=\int w_h\,dx
=\frac2d\int |z|^2k_h(z)\,dx.
\tag{B}
\]

Indeed, test the compactly supported distributional equation against a smooth function equal to \(|z|^2\) near \(\overline B_h\), and use \(\Box_0|z|^2=d/2=n\). The kernel's second moment is

\[
\int |z|^2 k_h(z)\,dx
=h^2\frac{\int_0^1t^2\chi(t)\,dt}{I_\chi}.
\]

Thus \(\|w_h\|_1\) has exactly the expected \(h^2\) scaling. Also \(\nabla w_h\) is odd and has integral zero.

For the temporary smooth nonnegative radial probability kernel \(\eta_h\) used in P2, the same tail construction gives
\(\|\nabla w_h\|_1\le4h\) and (B) with \(\eta_h\) in place of \(k_h\). The pointwise domination \(|\nabla w_h|\lesssim h\eta_h\) need not hold for a smooth kernel and is not used in P2.

## 3. The flat identity on closed currents

Let \(\iota_k\) and \(\bar\iota_k\) contract with \(\partial/\partial z_k\) and \(\partial/\partial\bar z_k\), respectively, and set

\[
\Lambda_0=-i\sum_k\bar\iota_k\iota_k.
\]

The creation/contraction anticommutation relations give

\[
[\bar\partial,\Lambda_0]
=-i\sum_k\iota_k\bar\partial_k,\qquad
[\partial,\Lambda_0]
=i\sum_k\bar\iota_k\partial_k.
\]

For a pure-bidegree \(d\)-closed current \(D\), both \(\partial D=0\) and \(\bar\partial D=0\). Therefore

\[
\begin{aligned}
dd^c\Lambda_0D
&=i\partial[\bar\partial,\Lambda_0]D\\
&=\sum_k\partial\iota_k\bar\partial_kD\\
&=\sum_k(\partial_k-\iota_k\partial)\bar\partial_kD\\
&=\sum_k\partial_k\bar\partial_kD
=\Box_0D.
\end{aligned}
\tag{C}
\]

Every operator here has constant coefficients, so the calculation is valid on distributions directly. It does not require positive currents, coefficient differentiability, or a Kähler background metric on \(X\). The flat \(\Lambda_0\) is essential; the analogous manipulation with an arbitrary variable Hermitian metric would introduce additional terms.

## 4. P2: smooth closed forms are dense in the closed \(L^1\) class

Let \(D\) be a real closed \((n-1,n-1)\)-form with \(L^1\) coefficients. Use the temporary smooth radial probability kernel \(\eta_h\) and its associated \(w_h\). Define

\[
R_{\theta,h}D
=D+dd^c\bigl[\theta\Lambda_0(w_h*D)\bigr].
\]

The bracket is compactly supported in the chart and extends by zero as a global distributional form of bidegree \((n-2,n-2)\). With \(S=w_h*D\), the product rule and (C) give

\[
\begin{aligned}
R_{\theta,h}D
={}&(1-\theta)D+\theta(\eta_h*D)\\
&+i\partial\theta\wedge\bar\partial\Lambda_0S
-i\bar\partial\theta\wedge\partial\Lambda_0S
+dd^c\theta\wedge\Lambda_0S.
\end{aligned}
\tag{D}
\]

All terms are in \(L^1\). The last three terms have \(L^1\) norm at most

\[
C_\theta(\|\nabla w_h\|_1+\|w_h\|_1)\|D\|_{L^1(\Omega)}
\le C_\theta(h+h^2)\|D\|_{L^1(\Omega)}.
\]

The remaining difference from \(D\) is \(\theta(\eta_h*D-D)\), which tends to zero strongly in \(L^1\). Consequently
\(\|R_{\theta,h}D-D\|_1\to0\).
The operation preserves reality and bidegree. It preserves closedness because \(d\,dd^c=0\).

On the interior of \(\{\theta=1\}\), formula (D) reduces to \(\eta_h*D\), which is smooth. The operation also preserves smoothness on every open set where \(D\) was already smooth. To verify this last statement near a point, split \(D\) into a smooth compactly supported piece agreeing with \(D\) near that point, plus a remainder supported away from it. Convolution of the first piece with \(w_h\) is smooth by transferring derivatives to the smooth piece; convolution of the remainder is smooth locally because \(w_h\) is smooth off zero.

Now choose finitely many chart cutoffs \(\theta^{(1)},\ldots,\theta^{(J)}\) whose interiors of level one cover \(X\). Given \(\varepsilon>0\), apply the operations successively and choose each radius so small that the \(L^1\) change in that step is below \(\varepsilon/J\). The current input at every step remains closed and \(L^1\), so this choice is available. Previously obtained smoothness is preserved. The final form \(D_\varepsilon\) is globally smooth and closed, and

\[
\|D_\varepsilon-D\|_1<\varepsilon.
\]

This proves exactly the density statement needed in P4. The argument is not a claim that a singular measure can be approximated in total variation by \(L^1\) densities.

## 5. P3 and P4: cancellation first, then an exact pairing

Return to the singular \(k_h\) of P1, and suppose \(\mathcal B\) is a finite real closed order-zero current. For the partition \(\sum_j\theta_j=1\), let

\[
T_h=\sum_j\theta_j\Lambda_{0,j}(w_h*\mathcal B),\qquad
\mathcal B_h=\mathcal B+dd^cT_h.
\]

Expand each summand by the analogue of (D). The measure-valued part is
\(\mathcal B-\sum_j\theta_j\mathcal B=0\). What remains is

\[
\mathcal B_h
=\sum_j\left[
\theta_j(k_h*\mathcal B)
F_{\theta_j,h}\mathcal B
+dd^c\theta_j\wedge\Lambda_{0,j}(w_h*\mathcal B)
\right],
\tag{E}
\]

where \(F_{\theta,h}\) denotes the two first-order terms in (D). Every term in (E) is \(L^1\), because \(k_h,w_h,\nabla w_h\in L^1\) and the input coefficients are finite measures. Thus \(\mathcal B_h\) is a real closed \(L^1\) form, with

\[
\|\mathcal B_h\|_1\le C\|\mathcal B\|,\qquad
\|T_h\|_1\le Ch^2\|\mathcal B\|.
\]

It is generally neither smooth nor positive. Also \(\mathcal B_h\to\mathcal B\) distributionally, with the quantitative estimate

\[
|\langle\mathcal B_h-\mathcal B,U\rangle|
\le Ch^2\|\mathcal B\|\,\|dd^cU\|_\infty
\]

for smooth test forms \(U\). This convergence is not a license to pair the singular limit with an arbitrary \(L^\infty\) form.

Assume now that \(H\in L^\infty\) obeys (1.1). By Section 4 of this note, for every real closed \(L^1\) complementary form \(D\),

\[
\int_X(H-\omega)\wedge D
=\lim_{\varepsilon\downarrow0}
\int_X(H-\omega)\wedge D_\varepsilon=0.
\]

Apply this to \(D=\mathcal B_h\). Since \(\omega\) is smooth,
distributional integration by parts is legitimate against \(T_h\); the SKT condition gives

\[
\begin{aligned}
\int_XH\wedge\mathcal B_h
&=\int_X\omega\wedge\mathcal B_h\\
&=\int_X\omega\wedge\mathcal B
+\langle dd^cT_h,\omega\rangle\\
&=\int_X\omega\wedge\mathcal B
+\langle T_h,dd^c\omega\rangle\\
&=\int_X\omega\wedge\mathcal B.
\end{aligned}
\]

This is P4. Positivity and the cap on \(H\) are not needed for this identity; they matter in subsequent estimates. The three products actually used are \(H\mathcal B_h\), \(\omega\mathcal B_h\), and \(\omega\mathcal B\). The first two are \(L^\infty\)-against-\(L^1\) pairings and the last is a smooth-against-measure pairing.

## 6. P5: exact derivation of the matrix action

Write \(S=w_h*\mathcal B\). On the support of the cutoff it is closed. The first-order terms are

\[
F_{\theta,h}\mathcal B
=i\partial\theta\wedge\bar\partial\Lambda_0S
-i\bar\partial\theta\wedge\partial\Lambda_0S.
\]

By the commutators in Section 3,

\[
F_{\theta,h}\mathcal B
=
\sum_{i,k}\partial_i\theta\,dz_i\wedge\iota_k\,\bar\partial_k S
+
\sum_{i,k}\bar\partial_i\theta\,d\bar z_i\wedge\bar\iota_k\,\partial_k S.
\tag{F}
\]

For completeness, let \(E_{ik}\) be the elementary matrix. The operator
\(dz_i\wedge\iota_k\) is a degree-zero derivation, acts on a top form as \(\delta_{ik}\), and acts on the matrix of a test \((1,1)\)-form \(U\) by \(U\mapsto E_{ik}U\). Therefore its action on a complementary matrix \(W\) is determined by

\[
\begin{aligned}
\operatorname{tr}\bigl(U\,\mathcal T_{ik}W\bigr)
&=\delta_{ik}\operatorname{tr}(UW)
-\operatorname{tr}((E_{ik}U)W)\\
&=\operatorname{tr}\bigl(UW(\delta_{ik}I-E_{ik})\bigr).
\end{aligned}
\]

Thus

\[
\mathcal T_{ik}W=W(\delta_{ik}I-E_{ik}).
\]

The conjugate operator \(d\bar z_i\wedge\bar\iota_k\) acts on \(U\) by \(U\mapsto UE_{ki}\) and on \(W\) by
\((\delta_{ik}I-E_{ki})W\).

Define exactly as in the manuscript

\[
D'_{ik}(x,y)=\partial_i\theta(x)\bar\partial_k w_h(x-y).
\]

Using (F), the two complementary matrix actions sum to

\[
W[(\operatorname{tr}D')I-D']
+[\overline{\operatorname{tr}D'}I-(D')^*]W.
\]

Hence with

\[
\boxed{L_h=\overline{\operatorname{tr}D'}I-(D')^*}
\]

the kernel action is precisely

\[
\boxed{W\longmapsto L_hW+WL_h^*.}
\]

For Hermitian \(W\) this output is Hermitian, as required for a real current. The norm estimate is

\[
|L_h(x,y)|\le C_n|\nabla\theta(x)|\,|\nabla w_h(x-y)|
\le Ch\,|\nabla\theta(x)|\,k_h(x-y).
\]

This is P5, including its orientation under the reversed trace convention.

## 7. P6: exact integration by parts and its precise scope

Let \(\theta\) be real and \(C_c^2\), extended by zero outside the chart. Since \(w_h\in W^{1,1}\), integration by parts is valid:

\[
\begin{aligned}
\int D'_{ik}(x,y)\,dx
&=\int\partial_i\theta(x)\bar\partial_k w_h(x-y)\,dx\\
&=-\int\partial_i\bar\partial_k\theta(x)w_h(x-y)\,dx.
\end{aligned}
\]

Set

\[
A_h(y)=\int w_h(x-y)\,
(\partial_i\bar\partial_k\theta(x))_{ik}\,dx.
\]

It is Hermitian because \(\theta\) is real. Therefore

\[
\int L_h(x,y)\,dx=A_h(y)-(\operatorname{tr}A_h(y))I.
\]

Since \(w_h\) is even, this is formula (A). In particular,

\[
\sup_y\left|\int L_h(x,y)\,dx\right|
\le C_n\|\operatorname{Hess}_{\mathbb C}\theta\|_\infty
\|w_h\|_1
\le C_\theta h^2.
\]

No square-root property of the cutoff is needed for P6 itself. No values of \(H\) or any other nonsmooth field at singular measure points are involved.

The manuscript's alternative argument is equally valid: subtract
\(\partial_i\theta(y)\) in \(D'_{ik}\), since \(\int\bar\partial_k w_h=0\), then bound the remainder by
\(\|\nabla^2\theta\|_\infty\int|x-y|\,|\nabla w_h(x-y)|\,dx=O(h^2)\).

### What P6 permits in the later pairings

For any Hermitian matrix \(C(y)\) independent of \(x\) with
\(|C(y)|\le CK\), and any integrable Hermitian polar \(W(y)\),

\[
\left|
\iint\operatorname{tr}\!\left(C(y)[L_h(x,y)W(y)+W(y)L_h(x,y)^*]\right)
\,dx\,d\sigma(y)
\right|
\le CK h^2\int|W|\,d\sigma.
\tag{G}
\]

Thus freezing a matrix at \(y\) is legitimate even when \(\sigma\) is singular, provided that frozen matrix is itself defined \(\sigma\)-almost everywhere.

For the absolutely continuous density in the manuscript, take
\(V(y)=H_y\), \(W(y)=\widehat A_y=\widehat N_yV(y)^{-1}\). Then
\(VW=WV=\widehat N_yI\), so the integrand in (G) is exactly

\[
2\widehat N_y\,\operatorname{Re}\operatorname{tr}L_h(x,y).
\]

Consequently the frozen contribution is \(O(h^2)\int\widehat N_y\,dy\), without a condition-number loss. Here \(H_y\) is evaluated only Lebesgue almost everywhere.

For the upper multiplier, the valid frozen matrix is
\(C(y)=K U_y(W_y)\), defined from the polar \(W_y\) and the smooth feasible fiber, not from a representative of \(H\) on the singular support. Its coordinate norm is \(O(K)\), giving \(O(Kh^2\|\Pi_{\mathrm{up}}\|)\) by (G).

For a general \(x\)-dependent \(H_x\), P5 and the cap alone yield only

\[
\iint
\left|\operatorname{tr}\!\left(H_x[L_hW_y+W_yL_h^*]\right)\right|
\,dx\,d\sigma(y)
\le CKh\,\|\mathcal B\|.
\]

Obtaining an \(h^2\) estimate for this remaining term requires precisely the difference/subtraction and deficit absorption used later in the manuscript. P6 is not a substitute for those arguments.

## 8. Cutoff errors and the role of squares

### Second derivatives of the cutoff

The term containing second derivatives of \(\theta\) is

\[
Q_{\theta,h}\mathcal B
=dd^c\theta\wedge\Lambda_0(w_h*\mathcal B).
\]

By the fixed-chart algebraic norm bound and Young's inequality,

\[
\|Q_{\theta,h}\mathcal B\|_1
\le C\|D^2\theta\|_\infty\|w_h\|_1\|\mathcal B\|
\le Ch^2\|\mathcal B\|.
\]

The cap implies \(\|H\|_\infty\le CK\) in every fixed coordinate chart. Hence

\[
\boxed{
\left|\int H\wedge Q_{\theta,h}\mathcal B\right|
\le CKh^2\|\mathcal B\|.
}
\]

This estimate works directly for signed \(\mathcal B\), with total variation, and contains no hidden differentiability assumption on \(H\).

### Principal-term averaging

Evenness and unit mass of \(k_h\) imply

\[
\|k_h*\theta-\theta\|_\infty
\le \tfrac12\|D^2\theta\|_\infty
\int|z|^2k_h(z)\,dx
\le C_\theta h^2.
\]

Thus the stated \(O(h^2)\) partition-averaging error is valid. For an additional \(x\)-dependent coefficient such as \(\rho_x(W_y)\), the same reasoning also needs a uniform quadratic Taylor remainder in that coefficient; that is a separate hypothesis verified elsewhere, not a consequence of P6.

### Why squared cutoffs enter absorption

If \(\theta=s^2\) with \(s\) smooth, then

\[
|\nabla\theta|\le C\sqrt\theta,\qquad
|\theta(x)-\theta(y)|
\le C|x-y|\sqrt{\theta(x)+\theta(y)}.
\]

These inequalities follow from \(\nabla\theta=2s\nabla s\) and
\(s(x)^2-s(y)^2=(s(x)-s(y))(s(x)+s(y))\). They are valid even where the cutoff vanishes.

For example, for a positive polar \(W\ge0\), \(\operatorname{tr}W=1\), and \(H\ge0\), \(\|H\|\le CK\),

\[
|HW|^2=\operatorname{tr}(H^2W^2)
\le CK\operatorname{tr}(HW^2)
\le CK\operatorname{tr}(HW).
\]

P5 therefore gives the pointwise lower-multiplier estimate

\[
\begin{aligned}
\left|\operatorname{tr}(H[L_hW+WL_h^*])\right|
&\le Ch\,k_h\sqrt\theta\,|HW|\\
&\le\varepsilon\theta k_h(H:W)
+C_\varepsilon Kh^2k_h.
\end{aligned}
\]

This verifies the displayed absorption for the lower multiplier in Section 3.5. It controls the first-order term by a fraction of the nonnegative principal term plus an \(h^2\) error, and does not assert a standalone \(h^2\) absolute bound for the first-order term.

Similarly, if the separately established upper-multiplier estimate is
\[
|H_x-KU_y(W_y)|\le C\sqrt{K\mathfrak g(x,y)}+CKh,
\]
then P5 and the square-cutoff inequality imply
\[
|\text{remaining upper first-order integrand}|
\le\varepsilon\theta_xk_h\mathfrak g(x,y)
+C_\varepsilon Kh^2k_h.
\]
The \(KU_y(W_y)\) contribution is already covered by (G). Establishing that separate maximizer estimate remains outside P1–P6.

## 9. Suggested precise statements for a proof audit

The following facts can be accepted as proved independently of later steps:

1. The kernels satisfy P1 with the manuscript's exact normalization and have \(W^{1,1}\) potential kernel \(w_h\).
2. Every closed real \(L^1\) complementary form on \(X\) admits smooth closed approximants converging strongly in \(L^1\).
3. P3 produces a closed \(L^1\) form from a finite closed order-zero current, and P4 is an exact well-defined identity.
4. P5 is the correct coordinate matrix formula.
5. P6 is a uniform \(h^2\) average-kernel estimate and has exact formula (A).
6. Pairing the second-derivative cutoff terms with a capped \(H\) gives \(O(Kh^2\|\mathcal B\|)\).
7. The square-cutoff lower-multiplier absorption follows from P5 and elementary positive-matrix inequalities.

The following statements must not be inferred from this audit:

- strong \(L^1\) convergence \(\mathcal B_h\to\mathcal B\) when \(\mathcal B\) has a singular part;
- a well-defined measure \(H\mathcal B\) for an arbitrary \(L^\infty(dx)\) representative;
- an \(O(h^2)\) bound for the entire first-order pairing without its deficit/subtraction estimates;
- certification of the full P9, the later Sobolev passage, or the final geometric theorem.

## Source verification

The manuscript itself supplies all definitions needed for the calculations above: Section 1.2 for \(dd^c,\Box_0,dx\) and the matrix pairing; (1.1) for the affine constraint; (2.5) for the hypothesized closed current; and Section 3.2–3.3 for P1–P6. These calculations were derived directly, rather than inferred from an unspecified regularization theorem.

For a primary reference consistent with the flat commutator calculation, see Jean-Pierre Demailly, *Complex Analytic and Differential Geometry*, June 21, 2012, Chapter VI, Section 6.1, Lemma 6.3 and Theorem 6.4, printed pages 304–305:

https://www-fourier.univ-grenoble-alpes.fr/~demailly/manuscripts/agbook.pdf

The source was opened and the relevant statements inspected. The webpage reference available to the parent audit is turn540623777view0 (also turn396856872view0); a parent wishing to cite it should open the URL or reference itself. Demailly gives the commutation relations for the same flat Kähler form \(i\sum dz_j\wedge d\bar z_j\). The explicit derivation (C) above fixes the manuscript's \(dd^c\) and Laplacian signs without relying on any convention implicit in a citation.
