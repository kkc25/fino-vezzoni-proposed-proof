# Independent audit of R28: Section 2 and the global closure in Section 7

## 1. Verdict and exact scope

**The Section 2 construction and estimates are valid. The global implication stated at the beginning of Section 7 is also valid.** No additional gap was found in the variational existence argument, measure separation, Law I volume bound, Law II current construction, or the final use of Boucksom–Guedj–Lu and Chiose.

This is an affirmative mathematical conclusion with a precise scope:

- Section 2 follows from the specified scalar laws, cap, affine constraint, and the two given metrics. It does not require a smooth optimizer or an \(L^2\) bound for \(A\).
- Section 7 follows if its stated inputs from Sections 2–6 are available, including the uniform bounds (5.1) and (6.1). The proof below verifies that implication independently.
- This note does not itself re-prove P9, (3.10), the passage to (4.1), or the absorption estimates in Section 6. If those are established by the other audit components, Section 7 needs no further mathematical hypothesis to obtain a Kähler metric.
- External peer-review status is separate from this conditional mathematical closure. No conclusion here is based on the conjecture's historical status.

The original manuscript was not modified. The primary PDFs for the two final geometric results were inspected directly.

## 2. Fixed setup and the first moment bound

Let \(X\) be connected and compact, \(n\ge3\), \(m=n-1\), and let \(\omega>0\) be the given smooth SKT form. Let
\(\Theta_0=\omega_{\mathrm b}^{n-1}/(n-1)!\), which is smooth, strictly positive, and closed.
Use the R28 convention
\[
dd^c=i\partial\bar\partial,\qquad dV=\omega^n/n!.
\]

The feasible set consists of measurable real \((1,1)\)-forms satisfying
\[
H\ge0,\quad \kappa(H)=\operatorname{tr}_\omega H+|H|_\omega\le K,
\quad
\int_X(H-\omega)\wedge\Psi=0
\]
for every smooth closed real complementary form \(\Psi\).

Testing with \(\Theta_0\) gives
\[
\int_XH\wedge\Theta_0=\int_X\omega\wedge\Theta_0.
\]
Pointwise positivity and compactness give
\[
\int_XQ\,dV\le C_{\rm mom},\qquad Q=\operatorname{tr}_\omega H,
\tag{G1}
\]
where the constant depends only on the two background forms. In particular, it is independent of \(K\), the scalar law, and the probability density \(r\).
Testing with \(dd^c\Phi\) also gives \(dd^cH=0\) distributionally.

For a positive definite \(H\), write
\[
\Delta=\det_\omega H,\qquad A=NH^{-1}.
\]
The laws are
\[
\begin{array}{ll}
\mathrm I:&N=r^m\Delta^{-(n-2)},\\
\mathrm{II}:&N=F_K(\tau)^2/\Delta+\Delta^{-(n-2)}.
\end{array}
\]

## 3. Section 2.1: existence and uniqueness of the capped variational inequality

### 3.1 Monotonicity has the required sign

For a Hermitian increment \(Z\), put
\[
Y=H^{-1/2}ZH^{-1/2},\quad L=\operatorname{tr}Y,\quad
D_0=\operatorname{tr}(P'Y).
\]
For the nonzero summands of \(A\), differentiation gives exactly
\[
-DA_\ell(H)[Z]:Z
=N_\ell\bigl(|Y|^2+\mu_\ell L^2-2a_\ell D_0L\bigr).
\]
Here \(\mu_1=1\), \(\mu_2=n-2\ge1\), \(a_2=0\), and
\(0\le a_1\le1-1/J\). Since \(P'\ge0\) and \(\operatorname{tr}P'=1\),
\(|D_0|\le|Y|\). Thus
\[
|Y|^2+\mu_\ell L^2-2a_\ell D_0L
\ge(1-a_\ell)(|Y|^2+L^2)+(\mu_\ell-1)L^2.
\]
The quadratic form is strictly positive when \(Z\ne0\). Consequently \(A\) is strictly antimonotone and \(-A\) is strictly monotone.

### 3.2 Compactness and finite intersection

Viewed in real \(L^2\), the capped feasible set \(\mathcal T_K\) is bounded, convex, and norm closed. The affine constraints are continuous linear equations in \(L^2\). The pointwise cone and cap are convex, and norm closedness follows by taking an almost-everywhere convergent subsequence of an \(L^2\)-convergent sequence. Hence \(\mathcal T_K\) is weakly compact.

If \(U\in\mathcal T_K\) is uniformly positive definite, then \(A(U)\in L^\infty\), because \(U\) has a fixed positive lower eigenvalue bound and the cap bounds its upper eigenvalues. Thus
\[
\int_XA(U):(U-H)\,dV\le0
\tag{G2}
\]
defines a weakly closed half-space in \(H\).

For finitely many such \(U_i\), suppose their half-spaces have empty intersection with \(\mathcal T_K\). The vector of their left sides ranges over a compact convex set disjoint from the nonpositive orthant. Finite-dimensional separation supplies \(\theta_i\ge0\), \(\sum_i\theta_i=1\), such that the weighted sum is positive for every \(H\in\mathcal T_K\).
At \(\bar H=\sum_i\theta_iU_i\), which is uniformly positive definite and feasible, that sum equals
\[
\sum_i\theta_i\int_X
[A(U_i)-A(\bar H)]:(U_i-\bar H)\,dV\le0.
\]
This contradiction proves the finite intersection property. Weak compactness yields an \(H\in\mathcal T_K\) satisfying (G2) for every uniformly positive definite feasible \(U\).

### 3.3 Fatou proves positivity and \(A\in L^1\)

Take \(U_t=(1-t)H+t\omega\), \(0<t<1/2\). It is uniformly positive and feasible. Dividing (G2) by \(t\), and using an \(\omega\)-unitary frame, gives
\[
\int_Xf_t\,dV\le0,\qquad
f_t=\frac{N(U_t)}{1-t}
\bigl(\operatorname{tr}U_t^{-1}-n\bigr).
\]

On the set where \(f_t<0\), every eigenvalue of \(U_t\) exceeds \(1/n\). The cap and this lower bound imply \(N(U_t)\le C_K\), so \(f_t^-\le C_K\) uniformly in \(t\).
On the set where \(H\) is singular, \(\operatorname{tr}U_t^{-1}\to\infty\), while \(N(U_t)\ge c_K>0\); hence \(f_t\to+\infty\).

Apply Fatou to \(f_t+C_K\). It proves that the singular set of \(H\) has zero volume and that
\[
N(H)(\operatorname{tr}H^{-1}-n)_+\in L^1.
\]
On \(\{\operatorname{tr}H^{-1}\ge2n\}\) this quantity controls \(\operatorname{tr}A/2\). On its complement, \(H\ge(2n)^{-1}\omega\), so \(A\) is bounded at fixed \(K\). Thus
\[
A\in L^1,\qquad N\in L^1.
\]
No \(L^2\) bound for \(A(H)\) was assumed or used.

### 3.4 Moving the operator to \(H\)

For uniformly positive \(U\in\mathcal T_K\), put \(V_t=H+t(U-H)\). Inequality (G2) gives
\[
\int_XA(V_t):(U-H)\,dV\le0.
\]
By antimonotonicity, the integrand increases as \(t\downarrow0\). Subtract its integrable value at \(t=1/2\) and apply monotone convergence to obtain
\[
\int_XA(H):(U-H)\,dV\le0.
\]
For a general \(U\in\mathcal T_K\), replace it first by
\((1-\epsilon)U+\epsilon\omega\), then let \(\epsilon\downarrow0\), using \(A(H)\in L^1\) and boundedness of the competitors.
This proves (2.1).

If \(H_1,H_2\) are two solutions, their two variational inequalities imply
\[
\int_X[A(H_1)-A(H_2)]:(H_2-H_1)\,dV\le0.
\]
The integrand is nonnegative and strictly positive where \(H_1\ne H_2\), by strict antimonotonicity. Thus \(H_1=H_2\) almost everywhere.

## 4. Section 2.2: the support function and its quantitative properties

For \(W\ge0\), \(W\ne0\), the equation
\[
|(W-\rho I)_+|=\rho
\]
has a unique positive solution: its left side is continuous and nonincreasing in \(\rho\), positive at zero, and zero once \(\rho\) reaches the largest eigenvalue, whereas the right side strictly increases.
Set
\[
U=\frac{(W-\rho I)_+}{\kappa((W-\rho I)_+)}.
\]
Then \(\kappa(U)=1\), and the manuscript's identities give
\[
W:U=\rho,\qquad
\rho-W:V\ge
\rho\left[1-\kappa(V)+
\frac{|V|}{2}\left|\frac V{|V|}-\frac U{|U|}\right|^2\right]
\]
for nonzero feasible \(V\); the zero case is immediate.

On \(\{\kappa(V)\ge1/2\}\), \(|V|\) is bounded below and the normalization map on the positive unit sphere is Lipschitz. Thus the bracket controls
\(1-\kappa(V)+|U-V|^2\). On \(\{\kappa(V)<1/2\}\), its first term alone suffices. Since
\(\rho(W)\ge\operatorname{tr}W/(n+\sqrt n)\ge|W|/(n+\sqrt n)\), this proves (2.3), including uniqueness of the maximizer without a rank assumption on \(W\).

Applying (2.3) twice gives
\[
(|W|+|W'|)|U(W)-U(W')|\le C|W-W'|.
\]
The support-function inequalities then imply
\[
0\le\rho(W')-\rho(W)-U(W):(W'-W)
\le C\frac{|W'-W|^2}{|W|}.
\]
This is (2.4). The assertions concern \(W\ne0\), as required by the denominator.

## 5. Section 2.3: separation uses only legal pairings

Let \(E\) be the real Banach space of continuous \((1,1)\)-forms. Let \(\mathcal L\subset E\) be the closed subspace annihilating all smooth closed complementary forms, and let \(\mathcal Q\subset E\) be the pointwise positive capped cone.
The form \(\omega\) lies in \(\operatorname{int}\mathcal Q\) when \(K>n+\sqrt n\).

The functional
\[
F(V)=\int_XA:V\,dV
\]
is continuous on \(E\), because \(A\in L^1\). Put \(M_0=n\int_XN\,dV\).
The variational inequality implies that the open convex set
\[
\{(V,b):V\in\operatorname{int}\mathcal Q,\ b<F(V)\}
\]
is disjoint from \((\omega+\mathcal L)\times\{M_0\}\).

Separate them. The coefficient of \(b\) is nonnegative because \(b\) is unbounded below in the open set. If it were zero, a nonzero linear functional on \(E\) would achieve a maximum at the interior point \(\omega\) of \(\mathcal Q\), which is impossible. After normalization, the separating functional is \(b-\mathcal B(V)\), with \(\mathcal B\in E^*\) annihilating \(\mathcal L\).

Riesz representation identifies \(\mathcal B\) with a finite real Hermitian matrix-valued measure, equivalently an order-zero complementary current. The form \((d\alpha)^{1,1}\) belongs to \(\mathcal L\) for every smooth real one-form \(\alpha\), by Stokes and bidegree. Therefore \(d\mathcal B=0\).
Since convex combinations with \(\omega\) approximate every point of \(\mathcal Q\) from its interior,
\[
\sup_{V\in\mathcal Q}(F-\mathcal B)(V)
\le M_0-\int_X\omega\wedge\mathcal B.
\tag{G3}
\]

Decompose the Hermitian polar of \(F-\mathcal B\), using the background metric, into positive and negative parts:
\[
F-\mathcal B=\Pi_{\rm up}-\Pi_{\rm lo}.
\]
Their polar matrices have orthogonal ranges. At a fixed point, the support maximizer for the positive part has range contained in that part's positive spectral space, so it annihilates the negative part. Consequently the pointwise support function is exactly \(K\rho(\Pi_{\rm up})\).

### Continuous sections realize the integral support function

For completeness, this last pointwise assertion does pass to the supremum over continuous feasible fields:

1. Choose a countable family of globally continuous feasible sections, including zero, whose values are dense in each feasible fiber. Local smooth unitary frames, a countable dense family of positive matrices, and cutoffs equal to one on a finite smaller cover produce such a family.
2. For the first \(L\) sections, choose an index maximizing the polar pairing at each point, breaking ties measurably. This gives a finite measurable partition.
3. For a finite dominating Radon measure, approximate each piece from inside by a compact subset, with arbitrarily small total loss of variation. These finitely many compact subsets are disjoint.
4. Continuous cutoffs with disjoint supports and value one on the compact subsets patch the selected sections into a continuous feasible field. The integral error is controlled by \(CK\) times the lost variation.
5. Let the error tend to zero and then \(L\to\infty\). The maxima are nonnegative because zero was included, so monotone convergence applies.

Thus
\[
\sup_{V\in\mathcal Q}(F-\mathcal B)(V)
=K\int_X\rho(\Pi_{\rm up}).
\]
Equation (G3) gives precisely (2.5), and
\[
\mathcal B=\Theta_A+\Pi_{\rm lo}-\Pi_{\rm up}.
\]

The only measure pairings here are with continuous test forms. In particular, the proof never writes or needs \(H\wedge\mathcal B\), \(H\wedge\Pi_{\rm lo}\), or \(H\wedge\Pi_{\rm up}\) on their singular parts.

## 6. Uniform mass bounds in Section 2

Fix \(\delta>0\). On \(\{\operatorname{tr}H^{-1}\ge1/\delta\}\),
\[
N\le\delta\operatorname{tr}A.
\]
On its complement, every eigenvalue exceeds \(\delta\), so
\[
\Delta\ge\delta^n,\qquad
\Delta\ge\frac{Q}{n}\delta^{n-1}.
\]
For Law I, \(N\) is bounded on this set by a constant depending on \(r,\delta\). For Law II, \(F_K(\tau)\le\tau\le C(4+Q)\) implies
\[
\frac{F_K(\tau)^2}{\Delta}+\Delta^{-(n-2)}
\le C_\delta(1+Q).
\]
Thus for either law
\[
N\le\delta\operatorname{tr}A+C_\delta(1+Q),
\tag{G4}
\]
uniformly in \(K\).

The left side of (2.5) equals
\[
\int_X\operatorname{tr}A\,dV+\|\Pi_{\rm lo}\|-\|\Pi_{\rm up}\|
+K\int_X\rho(\Pi_{\rm up})
\]
and is at least
\[
\int_X\operatorname{tr}A\,dV+\|\Pi_{\rm lo}\|
+\left(\frac K{n+\sqrt n}-1\right)\|\Pi_{\rm up}\|.
\]
Use (G4) on the right side \(n\int N\), choose \(n\delta<1/2\), and use (G1). For sufficiently large \(K\), this bounds
\[
\int_X(Q+N+\operatorname{tr}A)\,dV
+\|\Pi_{\rm lo}\|+K\|\Pi_{\rm up}\|
\le C.
\]
This is (2.6). For Law I, the stated dependence on \(r\) is harmless and is retained explicitly.

## 7. The hypotheses for the remaining global implication

For the rest of the note, assume exactly the analytic inputs listed at the beginning of Section 7, for each fixed smooth positive probability density \(r\) in Law I and for the fixed parameters in Law II.
In particular, the uniform estimates imply
\[
\int_X\bigl(|\partial\eta_0|_A^2
+\eta_0^2|\partial T|_A^2\bigr)dV\le C/J,
\tag{G5}
\]
\[
\int_{\{\tau\le K^{1/3}\}}
\bigl(N|\partial H|_H^2+|\partial T|_A^2\bigr)dV\le C/J.
\tag{G6}
\]
The fixed-\(K\) Sobolev regularity from (3.9) justifies the scalar and matrix compositions below after localization to compact spectral subsets.

The positive root identities are
\[
\begin{array}{ll}
\mathrm I:&\Delta=re^{-T},\quad N=re^{(n-2)T},\\
\mathrm{II}:&e^{mT}=F_K(\tau)^2/\Delta^2+\Delta^{-m}.
\end{array}
\tag{G7}
\]

## 8. Law I: concentration of \(T\)

The mass bound controls \(Q\) in \(L^1\), and controls \(\Delta^{-1}\) in measure, since
\(N\ge c_r\Delta^{-(n-2)}\) and \(n-2>0\).
Where \(Q\) and \(\Delta^{-1}\) are both bounded, \(\Delta\le(Q/n)^n\) and (G7) bound \(T\) above and below. Thus the scalar distributions of \(T\), for normalized volume \(dV/\operatorname{Vol}(X)\), are tight.

Since \(\tau\le C(4+Q)\), the first moment estimate also gives
\(\eta_0\to1\) in measure.
Let \(u\in C_c^\infty(\mathbb R)\), and set \(w_K=\eta_0u(T)\).
On the support of \(u\) and \(u'\), Law I gives a fixed lower bound for \(\Delta=re^{-T}\), and hence, at fixed \(K\), a positive lower eigenvalue bound for \(H\).
Consequently \(w_K\in W^{1,2}\).

By (G5),
\[
\int_X|\partial w_K|_A^2dV\le C_u/J.
\]
On the same support, \(N=re^{(n-2)T}\ge c_u>0\). Since
\(A^{-1}=H/N\), weighted Cauchy–Schwarz gives
\[
\|dw_K\|_1
\le C\left(\int|\partial w_K|_A^2dV\right)^{1/2}
\left(\int_{\{T\in\operatorname{supp}u\}}\operatorname{tr}A^{-1}dV\right)^{1/2}
\le C_uJ^{-1/2},
\]
using (G1).

The global \(L^1\) Poincaré inequality on connected compact \(X\) now gives
\(\|w_K-\overline w_K\|_1\to0\). Boundedness of \(w_K\) implies that its variance tends to zero. Since \(\eta_0\to1\) in measure, the same is true of \(u(T)\).

Take a weakly convergent subsequence of the tight scalar distributions, with limit \(\nu\). Bounded continuity of \(u,u^2\) shows \(\operatorname{Var}_\nu(u)=0\) for every compactly supported smooth \(u\). If \(\nu\) charged two disjoint neighborhoods, a smooth function separating them would have positive variance. Hence \(\nu=\delta_{t_0}\) for some finite \(t_0\), and
\[
T\longrightarrow t_0
\quad\text{in measure along that subsequence.}
\tag{G8}
\]
There is no need to prove that every possible subsequence gives the same \(t_0\).

## 9. Law I: strong \(N\)-convergence and the volume inequality

Put \(V_r=e^{-t_0}\in(0,\infty)\). From (G7)–(G8),
\[
\Delta\to V_rr,\qquad N\to rV_r^{-(n-2)}
\quad\text{in measure}.
\]

The latter convergence is strong in \(L^1\). Indeed,
\[
\operatorname{tr}A
=N\operatorname{tr}H^{-1}
\ge nN\Delta^{-1/n}
\ge c_rN^{1+1/[n(n-2)]}.
\]
The uniform bound for \(\int\operatorname{tr}A\) therefore gives uniform integrability of \(N\), and convergence in measure gives strong \(L^1\) convergence.

After a further almost-everywhere subsequence, Fatou and \(\Delta^{1/n}\le Q/n\) give
\[
V_r^{1/n}\int_Xr^{1/n}dV
\le\liminf_K\frac1n\int_XQ\,dV
\le C_0,
\tag{G9}
\]
where \(C_0\) is independent of \(r\).

Let \(U\ge0\) be any fixed essentially bounded field in the affine class. It lies in \(\mathcal T_K\) for all sufficiently large \(K\). The arithmetic–geometric mean inequality applies even if \(U\) is singular:
\[
N\left(\frac{\det_\omega U}{\Delta}\right)^{1/n}
\le\frac1nA:U.
\]
The variational inequality gives
\[
\int_XN\left(\frac{\det_\omega U}{\Delta}\right)^{1/n}dV
\le\int_XN\,dV.
\]
Use Fatou on the left and strong \(L^1\) convergence on the right. Cancelling the positive common factor yields
\[
\int_Xr^{1-1/n}(\det_\omega U)^{1/n}dV
\le V_r^{1/n}.
\tag{G10}
\]

## 10. The mixture argument removes all dependence on \(r\)

Fix a smooth positive probability density \(r_*\). For each smooth positive probability density \(\rho\), choose
\[
r=\frac{r_*+\rho}{2}.
\]
Then \(r\ge r_*/2\), so (G9) gives
\[
V_r^{1/n}
\le
\frac{2^{1/n}C_0}{\int_Xr_*^{1/n}dV}
=:B,
\tag{G11}
\]
where \(B\) is independent of \(\rho\).

Write \(f=\det_\omega U\) and \(M=\int_Xf\,dV\). If \(M=0\), there is nothing to prove. Otherwise approximate \(f/M\) in \(L^1\) by smooth strictly positive probability densities \(\rho_j\), and pass to an almost-everywhere convergent subsequence.
Since \(r_j\ge\rho_j/2\), equations (G10)–(G11) and Fatou give
\[
2^{-(1-1/n)}M^{1/n}
=2^{-(1-1/n)}
\int_X(f/M)^{1-1/n}f^{1/n}dV
\le B.
\]
Thus
\[
\boxed{
\int_X\det_\omega U\,dV\le C_X
}
\tag{G12}
\]
for every bounded nonnegative competitor, independently of its \(L^\infty\) norm.

The density \(r_j\) may have its own subsequence in \(K\), and all estimates used to pass to that subsequence may depend on \(r_j\). This causes no logical problem: for each fixed \(r_j\), (G10) is obtained first; the only bound retained in (G11) uses the \(r\)-independent first moment. No joint limit in \(j,K\) is taken.

## 11. Bounded mass and the mixed \(\sigma_2\) bound

For every smooth real \(u\) with \(\omega+dd^cu\ge0\), Stokes gives the affine constraint. Hence (G12) implies
\[
\sup_{\omega+dd^cu\ge0}
\int_X(\omega+dd^cu)^n\le n!C_X.
\tag{G13}
\]

The BGL convention is \(dd^c_{\rm BGL}=2i\partial\bar\partial=2dd^c_{\rm R28}\).
Thus
\[
\omega+dd^c_{\rm BGL}\varphi
=\omega+dd^c_{\rm R28}(2\varphi).
\]
The two smooth potential classes in the bounded-mass supremum are exactly the same after this bijective change of variables. Therefore (G13) verifies BGL's bounded mass property without any assumption that \(\omega\) is closed.

For each Law II solution, \((\omega+H_K)/2\) is a bounded nonnegative competitor in the same affine class. Since
\[
\det_\omega((\omega+H_K)/2)
=2^{-n}\det(I+H_K)
=2^{-n}\sum_{j=0}^n\sigma_j(H_K)
\]
and all terms are nonnegative, (G12) yields
\[
\int_X\sigma_2(H_K)\,dV\le2^nC_X.
\tag{G14}
\]

## 12. Law II: a nontrivial positive sequence with vanishing exterior derivative

The mass bounds give a fixed \(L_0\ge1\) such that
\[
E_K=\{Q\le L_0,\ \Delta^{-1}\le L_0\},
\qquad
\operatorname{Vol}(E_K)\ge\operatorname{Vol}(X)/2.
\]
Indeed, Markov bounds the two bad sets by \(C/L_0\) and \(C/L_0^{n-2}\).

On \(E_K\), each eigenvalue lies in \([L_0^{-n},L_0]\): the upper bound follows from the trace, and the lower follows from
\(\Delta\ge L_0^{-1}\) and the upper bounds for the other \(n-1\) eigenvalues.
Equation (G7), \(F_K(\tau)\le C(4+Q)\), and these determinant bounds put \(T\) in a fixed compact interval on \(E_K\).

Choose \(0\le\phi\le1\), smooth and compactly supported in \(\mathbb R\), equal to one on that interval. Let
\[
\eta=\chi_1(\log\tau/J),\qquad S_K=\eta\phi(T)H_K,
\]
where \(\chi_1=1\) below \(1/12\) and zero above \(1/6\).
Then \(S_K\ge0\), \(\int|S_K|\le C\), and \(S_K\in W^{1,2}\) at fixed \(K\).
For the last assertion, where \(\phi\) or \(\phi'\) contributes, \(T\) is bounded and (G7) implies \(\Delta\ge e^{-T}\); together with the cap this gives a compact positive spectral range.

On every region where a product-rule term in \(\partial S_K\) contributes,
\(\tau\le K^{1/6}\) and \(T\) is in a fixed compact set. Since
\(K^{1/6}\le K^{1/5}\), the lower bound for \(F_K\) in Section 1 gives
\[
\Delta\ge e^{-mT/2}F_K(\tau),\qquad
N=e^{mT}\Delta\ge c_\phi(1+Q).
\tag{G15}
\]
The parameter \(\mathsf b\) is now fixed, so dependence of \(c_\phi\) on it is allowed.

### The exterior-form estimates are valid

In an \(\omega\)-unitary eigenframe with \(h_1\ge h_2\ge\cdots\),
\[
|\alpha\wedge H|_\omega^2
=\sum_i|\alpha_i|^2\sum_{j\ne i}h_j^2,
\qquad
|\alpha|_A^2=\sum_i\frac N{h_i}|\alpha_i|^2.
\]
For \(i=1\), \(h_i\sum_{j\ne i}h_j^2\le h_1h_2\sum_{j\ne1}h_j\le Q^2h_2\).
For \(i\ge2\), \(h_i\le h_2\) and the same bound follows from
\(\sum_jh_j^2\le Q^2\).
Therefore
\[
|\alpha\wedge H|_\omega^2
\le\frac{Q^2h_2}{N}|\alpha|_A^2.
\tag{G16}
\]

A coefficient of the \((2,1)\)-form \(\partial H\) has two distinct holomorphic indices \(i,j\). Hence
\(h_ih_jh_\ell\le Q^2h_2\), even when \(\ell\) repeats an index. Comparing induced exterior-power norms gives
\[
|\partial H|_\omega^2
\le\frac{Q^2h_2}{N}\,N|\partial H|_H^2.
\tag{G17}
\]

By (G15),
\[
\frac{Q^2h_2}{N}
\le C_\phi Qh_2
\le nC_\phi\sigma_2(H),
\tag{G18}
\]
whose integral is uniformly bounded by (G14).

The three derivative terms are
\[
\partial S_K
=\phi(T)\partial\eta\wedge H
+\eta\phi'(T)\partial T\wedge H
+\eta\phi(T)\partial H.
\]
The chain rule and (6.1) give
\(\int|\partial\eta|_A^2dV\le C/J\).
The other two terms are supported in \(\{\tau\le K^{1/6}\}\subset\{\tau\le K^{1/3}\}\), so their weighted energies are bounded by (G6).
Apply Cauchy–Schwarz with the common factor (G18) to each term. Since \(S_K\) is real, the conjugate derivative has the same bound. Thus
\[
\boxed{\|dS_K\|_1\le C_\phi J^{-1/2}\longrightarrow0.}
\tag{G19}
\]

## 13. The weak limit has a positive absolutely continuous determinant

For all sufficiently large \(K\), both cutoffs equal one on \(E_K\), so
\[
S_K\ge L_0^{-n}\mathbf1_{E_K}\omega.
\]
Take a common subsequence with
\[
\mathbf1_{E_K}\rightharpoonup^*g_0\text{ in }L^\infty,\qquad
S_K\rightharpoonup S\text{ as currents with measure coefficients}.
\]
The uniform masses provide compactness, and
\[
0\le g_0\le1,\qquad
\int_Xg_0\,dV\ge\operatorname{Vol}(X)/2.
\]
Positivity passes to the limit, while (G19) gives \(dS=0\).

Testing the lower bound against smooth positive complementary forms gives
\[
S\ge L_0^{-n}g_0\omega.
\]
Lebesgue decomposition preserves positivity of matrix-valued measures, so the absolutely continuous form \(M=S_{\rm ac}\) satisfies
\[
M\ge L_0^{-n}g_0\omega
\quad\text{almost everywhere}.
\]
Pointwise determinant monotonicity and Jensen now give
\[
\begin{aligned}
\int_XM^n
&\ge n!L_0^{-n^2}\int_Xg_0^n\,dV\\
&\ge n!L_0^{-n^2}2^{-n}\operatorname{Vol}(X)>0.
\end{aligned}
\tag{G20}
\]

This is initially an extended integral. There is no passage of a nonlinear determinant through weak convergence: the power is taken only after the limiting current and its absolutely continuous part have been identified.

## 14. The non-pluripolar product dominates \(M^n\)

By (G13), BGL's bounded-mass hypothesis already holds. Its Theorem 2.2 supplies a global finite non-pluripolar product \(\langle S^n\rangle\). Closed positive \(S\) is among its admissible currents.

Here is a direct proof of the required local domination, retaining the order of restriction and weak limit.

On a ball write \(S=dd^cu\), with \(u\) plurisubharmonic. On a smaller ball let \(u_\epsilon=u*\rho_\epsilon\), where \(\rho\) is a smooth nonnegative radial probability kernel. Radial spherical means of a subharmonic function increase with radius; hence \(u_\epsilon\downarrow u\) as \(\epsilon\downarrow0\), and \(u_\epsilon\ge u\).

Convolution of each coefficient measure of \(S\) converges almost everywhere to its absolutely continuous density. For the singular part this follows from
\[
|\rho_\epsilon*\mu_s|(x)
\le C\epsilon^{-2n}|\mu_s|(B_\epsilon(x))
\longrightarrow0
\quad\text{for almost every }x.
\]
The absolutely continuous part follows from ordinary Lebesgue differentiation. Thus the smooth matrices \(dd^cu_\epsilon\) converge almost everywhere to \(M\).

Fix \(j>0\), and put
\[
u_j=\max(u,-j),\qquad
w_{j,\epsilon}=\max(u_\epsilon,-j),\qquad
E_j=\{u>-j\}.
\]
The functions \(w_{j,\epsilon}\) decrease to \(u_j\) and are locally uniformly bounded.
On the ordinary open set \(\{u_\epsilon>-j\}\), the bounded-potential locality property identifies
\((dd^cw_{j,\epsilon})^n=(dd^cu_\epsilon)^n\).
Since \(E_j\) is contained in that open set, for every smooth nonnegative compactly supported \(\chi\),
\[
\int\chi(dd^cw_{j,\epsilon})^n
\ge\int_{E_j}\chi(dd^cu_\epsilon)^n.
\]
Bedford–Taylor continuity along decreasing bounded potentials on the left, and Fatou on the right, give
\[
\int\chi(dd^cu_j)^n\ge\int_{E_j}\chi M^n.
\]
Therefore, as measures,
\[
(dd^cu_j)^n\ge\mathbf1_{E_j}M^n.
\tag{G21}
\]

One may now restrict this already established measure inequality to the Borel set \(E_j\).
The set is plurifinely open. Plurifine locality gives
\[
\mathbf1_{E_j}\langle S^n\rangle
=\mathbf1_{E_j}(dd^cu_j)^n.
\tag{G22}
\]

To verify that the local expression in (G22) agrees with BGL's global product, use its representation \(S=\alpha+dd^c\varphi\), with \(\alpha\) smooth and \(\varphi\) quasi-psh. Since \(S\) is closed, \(\alpha\) is closed. On the smaller ball write \(\alpha=dd^ch\), \(h\) smooth, so \(u=\varphi+h\).
For \(k>j+\sup|h|\),
\[
E_j\subset\{\varphi>-k\}.
\]
First truncate the global potential to \(\varphi_k=\max(\varphi,-k)\). On \(E_j\), the bounded local potentials \(\varphi_k+h\) and \(u_j\) coincide. BGL's compatibility with bounded-potential products and their plurifine locality yield (G22). The intermediate current \(\alpha+dd^c\varphi_k\) need not be positive everywhere; bounded quasi-psh products and locality still apply, as explicitly covered by the BGL construction.

Combining (G21)–(G22) and increasing \(j\) gives
\[
\boxed{\langle S^n\rangle\ge(S_{\rm ac})^n=M^n.}
\tag{G23}
\]
The exceptional set \(\{u=-\infty\}\) is pluripolar and has zero Lebesgue measure; the non-pluripolar product does not charge it either.
This proof never inserts \(\mathbf1_{E_j}\) as a test function in a weak-convergence statement. The restriction is made only after (G21) has been proved by smooth tests.

Since the left side has finite mass, (G23) also proves the finiteness of the extended integral in (G20).

## 15. Exact use of the external geometric results

The following primary-source statements were checked in the supplied PDFs:

| Source and locator | Fact used | Verification in R28 |
|---|---|---|
| BGL, Definitions 1.16–1.17 | Bounded mass is finiteness of the smooth-potential Monge–Ampère supremum for a Hermitian form. | (G13), with the factor-two potential rescaling. |
| BGL, Lemma 1.8; Theorem 2.2 and Lemma 2.3 | Admissible currents have smooth-form plus quasi-psh representations; bounded mass gives finite non-pluripolar products, with bounded-potential compatibility and plurifine locality. | \(S\) is closed and positive; (G13) precedes (G23). |
| BGL, Corollary 3.23 | Bounded mass plus a closed positive \((1,1)\)-current of positive top non-pluripolar mass implies Fujiki class \(\mathcal C\). | (G13), (G19), (G20), and (G23). |
| Chiose, Theorem 0.2 | A compact member of \(\mathcal C\) carrying a smooth strictly positive \(i\partial\bar\partial\)-closed \((1,1)\)-form is Kähler. | Use the originally given \(\omega\). |

Primary PDFs:

- [Boucksom–Guedj–Lu, Volumes of Bott–Chern Classes](https://link.springer.com/content/pdf/10.1007/s42543-025-00105-2.pdf).
- [Chiose, Obstructions to the Existence of Kähler Structures on Compact Complex Manifolds](https://www.imar.ro/~cjoita/MC-SCV/Chiose-closedobstruction.pdf).

The factor-two convention causes no change of the current or its wedge product: if \(S=dd^c_{\rm R28}u\), then \(S=dd^c_{\rm BGL}(u/2)\). Positivity, finiteness, and the SKT vanishing condition are preserved.

From (G20) and (G23),
\[
\int_X\langle S^n\rangle>0.
\]
BGL therefore gives \(X\in\mathcal C\), and Chiose applied to the original smooth SKT form gives a smooth positive \(d\)-closed \((1,1)\)-form on \(X\).

Neither theorem requires the constructed \(S\) to be smooth, strictly positive everywhere, or a member of the original affine class. No nef hypothesis is missing from the cited BGL corollary.

## 16. Final assessment for integration into the overall audit

The variational construction, measure multipliers, and uniform mass bounds in Section 2 withstand this independent pass.
Assuming the stated uniform local estimates, Section 7 proves the geometric conclusion. The steps most vulnerable to hidden extra assumptions—the \(r\)-dependent subsequences, the signed measure separator, the nonlinear absolutely continuous determinant, and restriction to plurifine superlevel sets—have valid treatments as written, with the details above.

Thus, if the remaining audit establishes the Section 3–6 inputs for the prescribed fields, there is no separate obstruction in Sections 2 or 7 to mathematical closure of the claimed theorem.

For the parent audit's citation handling, the inspected retrieval references are:

- BGL Corollary 3.23: turn312898019view0.
- BGL Theorem 2.2 and finite-mass construction: turn312898019view1.
- BGL Definitions 1.16–1.17: turn312898019view2.
- BGL Lemma 1.8 and global representation: turn137565862view0.
- BGL normalization and quasi-positive currents: turn137565862view1.
- BGL bounded-potential products/locality: turn137565862view2.
- Chiose Theorem 0.2: turn752078151view1.

The parent should open the relevant URL or reference itself before citing these web sources in its final response.
