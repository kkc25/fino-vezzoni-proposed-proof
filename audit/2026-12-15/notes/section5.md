# Independent audit of R28, Section 5

## Verdict

**Section 5 is valid conditional on the earlier analytic inputs (3.9), (3.10), and finiteness of \(\mathcal G\).** The sign and all coefficients in (5.3) are correct. The stated order \(l\to\infty\) first, at fixed \(K,M\), followed by \(M\to\infty\), removes the only estimate whose constant depends on \(M\). The resulting constant in (5.2) is exactly \(2m\), and the constant in (5.1) can be chosen independently of \(\mathsf b\).

In fact, for the cutoff \(\chi_0\) in the manuscript, a direct conservative choice is

\[
C=(8m+9)\|\chi_0'\|_\infty^2,\qquad m=n-1,
\tag{S0}
\]

once \(K\) is sufficiently large that the support of \(\eta_0\) lies in the strictly feasible region. This exhibits the claimed uniformity explicitly.

No false assertion or counterexample was found in this section under its stated earlier inputs. This result does not establish those inputs or the final geometric conclusion. In particular, this audit must not be read as proving (3.10) or the passage to (4.1).

## 1. Exact inputs used

Let \(X\) be compact without boundary, \(n\ge3\), with a fixed smooth Hermitian form \(\omega\). Write

\[
dd^c=i\partial\bar\partial,\qquad
d^c=\frac i2(\bar\partial-\partial),\qquad
dV=\omega^n/n!,\qquad m=n-1.
\]

The argument requires the following facts about a fixed capped solution \(H\):

1. \(H\) is a real \((1,1)\)-form, positive definite almost everywhere, bounded by the cap, and belongs to \(W^{1,2}\).
2. \(dd^cH=0\) in distributions.
3. With \(N\) given by either law, \(\int_XN\,dV<\infty\), and in every chart
   \[
   \int\widehat N(1+|Y|^2)\,dx<\infty,\qquad
   Y_i=H^{-1/2}(\partial_iH)H^{-1/2}.
   \tag{S1}
   \]
4. The localized derivative identity (3.10) holds almost everywhere on
   \(\{H>0,\ \kappa(H)<K\}\).
5. \(\mathcal G=\int_X|\partial\log\tau|_A^2\,dV<\infty\).

Define

\[
\Delta=\det_\omega H,\quad
mT=\log(N/\Delta),\quad
\widehat H=e^TH,\quad
\Theta_A=\widehat H^{n-1}/(n-1)!,\quad
P_{\widehat H}=\widehat H^{n-2}/(n-2)!,
\]

\[
A=NH^{-1},\qquad
\mathcal D=(\det_\omega\widehat H)
|\partial\widehat H|_{\widehat H}^2.
\]

Derivatives of \(T,\widehat H\), and the exterior powers are understood initially through smooth spectral truncations, as in (3.10). Their almost-everywhere localized derivatives are well defined by exhausting the positive definite cone. No global distributional closedness of \(\Theta_A\) is used.

The fixed-atlas Sobolev statements give global \(W^{1,2}\) for \(H\), since \(X\) is compact and the cover is finite.

### Finiteness of \(\mathcal G\)

The argument at the beginning of Section 5 is valid if the positive square in (4.1) is known to be integrable. At fixed \(K\), \(\varrho(q_j)>0\) has a positive lower bound on the capped trace interval. Together with

\[
|p|_{\widehat A}^2\le q_j\widehat N|Y|^2,
\]

this implies \(\int\psi_j|\partial q_j|_{\widehat A}^2dx<\infty\).
The derivative formula

\[
\partial\log\tau
=\sum_j\psi_j\frac{\partial q_j}{4+q_j}
+\sum_j(\partial\psi_j)
\bigl[\log(4+q_j)-\log(4+Q)\bigr]
\]

is then sufficient. Weighted Jensen bounds the first sum, while fixed-atlas comparability makes the covector in the second sum uniformly bounded. Its \(A\)-norm has finite integral by \(\int\operatorname{tr}A\,dV<\infty\). Thus \(\mathcal G<\infty\) follows without using (5.1), so this part is not circular.

## 2. The cutoffs really give a compact spectral range

Take a bounded smooth scalar function \(\eta=\eta(\tau)\), supported in
\(\{\tau\le K^{4/5}\}\), and assume
\[
E_\eta:=\int_X|\partial\eta|_A^2\,dV<\infty.
\]

The atlas distortion gives \(\tau\ge(1-\varepsilon)Q\). Since \(H\ge0\),
\(|H|_{\mathrm{HS}}\le Q\), hence

\[
\kappa(H)\le2Q
\le\frac{2\tau}{1-\varepsilon}
\le\frac{2K^{4/5}}{1-\varepsilon}<K
\tag{S2}
\]

for all sufficiently large \(K\). Thus the support of \(\eta\), and every place where its contribution to the differentiated test form is nonzero, lies strictly inside the cap. For example, \(K^{1/5}>2/(1-\varepsilon)\) suffices.

At fixed \(K\), the cap bounds \(\Delta\) above. The two laws have a positive lower bound \(N\ge c_K>0\); in Law I the constant may also depend on \(\min r>0\).

Choose

\[
\Lambda_M=(1+e^{T-M})^{-1},\qquad
\Phi_M=e^T\Lambda_M,\qquad
\zeta=\zeta_l(\log\operatorname{tr}A),
\]

where \(\zeta_l\) equals one below \(l\), vanishes above \(2l\), takes values in \([0,1]\), and satisfies \(|\zeta_l'|\le C/l\).

Where \(\zeta\) or its derivatives contribute,
\(\operatorname{tr}A\le e^{2l}\). Consequently

\[
\operatorname{tr}H^{-1}
=\frac{\operatorname{tr}A}{N}
\le c_K^{-1}e^{2l}.
\]

Together with the cap, this bounds the eigenvalues of \(H\) above and away from zero. For fixed \(K,M,l\), all functions of \(H\) in

\[
\Xi_{K,M,l}
=\eta^2\zeta^2\Phi_M P_{\widehat H}
\tag{S3}
\]

therefore lie in a compact subset of the positive definite cone. Their dependence on \(x\) is smooth through the prescribed background coefficients.

More explicitly, insert an auxiliary smooth spectral cutoff equal to one on this compact set and supported in a slightly larger compact set. Extend the resulting coefficient functions smoothly with bounded first derivatives to all Hermitian matrices. On the actual capped field this gives precisely (S3) and its first derivative. The Sobolev chain and product rules then give
\(\Xi_{K,M,l}\in W^{1,2}\) of type \((n-2,n-2)\).

This construction does not require a uniform lower eigenvalue bound as \(l\to\infty\). The cutoff is used to justify each fixed-\(l\) test and then removed by a separate estimate.

## 3. The weak integration by parts is legitimate

Since \(H\in W^{1,2}\), its first exterior derivative is \(L^2\). The distributional equation \(dd^cH=0\), tested against a smooth \((n-2,n-2)\)-form \(\Xi\), implies

\[
\int_XdH\wedge d^c\Xi=0.
\tag{S4}
\]

The bilinear expression is continuous in the \(W^{1,2}\) norm of \(\Xi\), because it is bounded by a fixed multiple of
\(\|dH\|_2\|d^c\Xi\|_2\). Approximate (S3) strongly in \(W^{1,2}\) by smooth forms of the same bidegree to obtain (S4) for \(\Xi_{K,M,l}\).

Only one integration by parts is taken. There is no use of second weak derivatives of the nonlinear test form, and no product of \(H\) with a singular multiplier measure.

On the support of the test form and its derivative, (S2) permits use of (3.10). All ensuing identities are identities of the almost-everywhere localized first derivatives on a compact spectral range. Outside that range the test form and relevant product-rule contributions vanish.

## 4. Primitive identity, sign, and normalization

Write \(B=\widehat H\), \(P=B^{n-2}/(n-2)!\), and \(\alpha=\partial B\). The localized balanced identity gives

\[
dB\wedge P=0,\qquad
B\wedge dP=0,
\]

and their \(d^c\) analogues. The second identity follows directly from
\(dP=dB\wedge B^{n-3}/(n-3)!\). In particular,
\(\alpha\wedge B^{n-2}=0\), which is the primitive condition for a \((2,1)\)-form.

Because \(B\) is real,

\[
dB=\alpha+\bar\alpha,\qquad
d^cB=\frac i2(\bar\alpha-\alpha).
\]

The degree of \(\alpha\) is three, so \(\bar\alpha\wedge\alpha=-\alpha\wedge\bar\alpha\), and hence

\[
dB\wedge d^cB=i\alpha\wedge\bar\alpha.
\]

It follows that

\[
-dB\wedge d^cP
=-i\alpha\wedge\bar\alpha
\wedge\frac{B^{n-3}}{(n-3)!}.
\tag{S5}
\]

With the standard exterior-power Hermitian norm, the normalized primitive identity is

\[
-i\alpha\wedge\bar\alpha
\wedge\frac{B^{n-3}}{(n-3)!}
=|\alpha|_B^2\,\frac{B^n}{n!}.
\tag{S6}
\]

One can check the normalization directly in a \(B\)-unitary coframe \(e_1,\ldots,e_n\), with \(B=i\sum e_j\wedge\bar e_j\). In fact a general \((2,1)\)-form obeys

\[
\frac{-i\alpha\wedge\bar\alpha\wedge B^{n-3}/(n-3)!}{B^n/n!}
=|\alpha|_B^2-|\Lambda_B\alpha|_B^2.
\tag{S7}
\]

To see this by coefficients, write
\(\alpha=\sum_{i<j,k}a_{ij\bar k}e_i\wedge e_j\wedge\bar e_k\), extend \(a_{ij\bar k}\) antisymmetrically in \(i,j\), and put
\(b_i=\sum_{j\ne i}a_{ij\bar j}\). Then
\(\Lambda_B\alpha=-i\sum_i b_ie_i\).
The wedge expansion in (S7) has a diagonal contribution \(\sum|a_{ij\bar k}|^2\); the cross terms with a repeated index subtract \(\sum_i|b_i|^2\). There are no other nonzero terms because the remaining powers of \(B\) pair identical holomorphic and antiholomorphic index sets. Primitivity makes every \(b_i\) vanish and gives (S6).

For an immediate sign check in dimension three,
\(\alpha=e_1\wedge e_2\wedge\bar e_3\) is primitive and
\(-i\alpha\wedge\bar\alpha=B^3/3!\), with \(|\alpha|_B=1\).

Since \(B^n/n!=(\det_\omega B)dV\), equations (S5)–(S6) give exactly

\[
-d\widehat H\wedge d^cP_{\widehat H}
=\mathcal D\,dV.
\tag{S8}
\]

The other required algebraic identities are

\[
B\wedge P=m\Theta_A,\qquad
du\wedge d^cv\wedge\Theta_A
=(\partial u,\partial v)_A\,dV
\tag{S9}
\]

for real scalar functions \(u,v\). The latter follows from
\[
(du\wedge d^cv)^{1,1}
=\frac i2(\partial u\wedge\bar\partial v
+\partial v\wedge\bar\partial u)
\]
and the manuscript's trace pairing. For \(u=v=T\) it is precisely
\(dT\wedge d^cT\wedge\Theta_A=|\partial T|_A^2dV\).

Thus neither an extra factor of two nor an opposite sign appears in (5.3).

## 5. Derivation of (5.3) without omitted terms

Put \(F=\eta^2\zeta^2\Phi_M(T)\). Since
\[
dH=e^{-T}(dB-dT\wedge B),
\]
equation (S4) becomes

\[
0=\int_Xe^{-T}(dB-dT\wedge B)
\wedge(d^cF\wedge P+F\,d^cP).
\]

There are four terms. Two vanish:

\[
dB\wedge d^cF\wedge P=0
\quad\text{by }dB\wedge P=0,
\]

\[
dT\wedge B\wedge d^cP=0
\quad\text{by }B\wedge d^cP=0.
\]

For the other two, use (S8) and (S9):

\[
0=-\int_Xe^{-T}F\mathcal D\,dV
-m\int_Xe^{-T}dT\wedge d^cF\wedge\Theta_A.
\tag{S10}
\]

Now

\[
e^{-T}\Phi_M=\Lambda_M,\qquad
e^{-T}\Phi_M'=\Lambda_M^2,
\]

and

\[
d^cF
=2\eta\zeta^2\Phi_M\,d^c\eta
+2\eta^2\zeta\Phi_M\,d^c\zeta
+\eta^2\zeta^2\Phi_M'\,d^cT.
\]

Substitution into (S10) gives exactly

\[
\begin{aligned}
&\int_X\eta^2\zeta^2
\bigl(\Lambda_M\mathcal D
+m\Lambda_M^2|\partial T|_A^2\bigr)\,dV\\
&=-2m\int_X\eta\zeta^2\Lambda_M
(\partial T,\partial\eta)_A\,dV\\
&\quad-2m\int_X\eta^2\zeta\Lambda_M
(\partial T,\partial\zeta)_A\,dV.
\end{aligned}
\tag{S11}
\]

This is the manuscript's (5.3).

## 6. The logarithmic cutoff error tends to zero

The key point is to control this error using (S1), rather than assuming the very scalar energy that (5.2) is intended to prove.

### First derivatives of the scalar functions

On each fixed chart,
\[
|\partial T|+|\partial\log\operatorname{tr}A|
\le C_K(1+|Y|).
\tag{S12}
\]

Here the norms without a subscript may be any fixed equivalent smooth coordinate norm. The proof is elementary:

- \(\partial\log\det H=\operatorname{tr}(H^{-1}\partial H)=\operatorname{tr}Y\); passing to \(\Delta\) adds a smooth background derivative.
- For every positive trace \(q=\operatorname{tr}(GH)\), the part of \(\partial\log(4+q)\) coming from \(\partial H\) is a contraction of \(Y\) with a positive matrix of trace at most one. Derivatives of the smooth \(G\)'s and partition functions add a bounded term. Hence \(|\partial\log\tau|\le C(1+|Y|)\).
- \(\partial\log N\) is a convex combination of the logarithmic derivatives of its positive summands. In Law II these are \(2a(\tau)\partial\log\tau-\partial\log\Delta\) and \(-(n-2)\partial\log\Delta\), where \(1/2\le a\le1\). Law I adds the fixed smooth derivative \(m\partial\log r\).
- For \(\operatorname{tr}A=N\operatorname{tr}H^{-1}\), the derivative of \(\log\operatorname{tr}H^{-1}\) again contracts \(Y\) with a positive matrix of trace one, plus smooth background terms.

The manuscript allows \(C_K\), which is more than sufficient for this cutoff limit.

### The \(M\)-cutoff supplies the necessary integrable weight

Law I gives exactly \(e^{-T}=\Delta/r\), while Law II gives \(e^{-T}\le\Delta\), since
\(N\ge\Delta^{-(n-2)}\). Also
\[
\Lambda_M\le e^{M-T}.
\]

Therefore

\[
\begin{aligned}
\Lambda_M\operatorname{tr}A
&\le e^M e^{-T}N\operatorname{tr}H^{-1}\\
&\le C_M N\Delta\operatorname{tr}H^{-1}\\
&=C_M N\,\sigma_{n-1}(H)\\
&\le C_{K,M}N.
\end{aligned}
\tag{S13}
\]

The equality uses eigenvalues relative to \(\omega\); it has no coordinate-density ambiguity. Under the cap, \(\sigma_{n-1}(H)\le nK^{n-1}\), so the last bound is explicit.

Since
\[
|\partial\zeta|
\le\frac C l|\partial\log\operatorname{tr}A|,
\]
the absolute value of the last term in (S11) is at most

\[
\begin{aligned}
|E_{l,M}|
&\le \frac{C}{l}
\int_X\eta^2\Lambda_M\operatorname{tr}A\,
|\partial T|\,|\partial\log\operatorname{tr}A|\,dV\\
&\le\frac{C_{K,M}}l
\sum_j\int_{\Omega_j}\widehat N(1+|Y|^2)\,dx
\longrightarrow0
\end{aligned}
\tag{S14}
\]

as \(l\to\infty\), at fixed \(K,M\).
The finite chart sum is finite by (S1). This estimate does not use a bound for \(\int|\partial T|_A^2\), so no circular argument occurs.

## 7. Removal of the cutoffs and the constant in (5.2)

By Cauchy–Schwarz in the \(A\)-inner product and scalar Young,

\[
\begin{aligned}
2m|\eta|\zeta^2\Lambda_M
|(\partial T,\partial\eta)_A|
&\le
\frac m2\eta^2\zeta^2\Lambda_M^2|\partial T|_A^2
+2m\zeta^2|\partial\eta|_A^2.
\end{aligned}
\]

Consequently (S11) gives

\[
\int_X\eta^2\zeta^2
\left(\Lambda_M\mathcal D
+\frac m2\Lambda_M^2|\partial T|_A^2\right)dV
\le2m\int_X\zeta^2|\partial\eta|_A^2dV+|E_{l,M}|.
\tag{S15}
\]

For fixed \(M\), \(\zeta_l\to1\) almost everywhere because \(0<\operatorname{tr}A<\infty\) almost everywhere. The nonnegative left-hand side is handled by Fatou; the right-hand integral converges by dominated convergence using the assumed finiteness of \(E_\eta\); and (S14) tends to zero. Thus

\[
\int_X\eta^2
\left(\Lambda_M\mathcal D
+\frac m2\Lambda_M^2|\partial T|_A^2\right)dV
\le2mE_\eta.
\tag{S16}
\]

Now \(\Lambda_M\uparrow1\) as \(M\to\infty\), so monotone convergence gives

\[
\boxed{
\int_X\eta^2
\left(\mathcal D+\frac m2|\partial T|_A^2\right)dV
\le2m\int_X|\partial\eta|_A^2dV.
}
\tag{S17}
\]

This proves (5.2). The constants \(C_{K,M}\) occurred only in a term already sent to zero. None survives on the right of (S17). Interchanging the limits is not justified by this argument, but the manuscript does not interchange them.

## 8. Scaling and the uniform estimate (5.1)

Since \(B=e^TH\),

\[
\partial B=e^T(\partial H+\partial T\wedge H).
\]

A \((2,1)\)-form norm squared scales by \(e^{-3T}\) when the metric is scaled from \(H\) to \(e^TH\). Also
\(\det_\omega B=e^{nT}\Delta=Ne^T\). Thus

\[
\mathcal D
=N|\partial H+\partial T\wedge H|_H^2.
\tag{S18}
\]

In an \(H\)-unitary coframe, wedging a \((1,0)\)-covector with \(H\) gives \(n-1=m\) orthogonal terms. Therefore

\[
|\partial T\wedge H|_H^2
=m|\partial T|_H^2,\qquad
N|\partial T\wedge H|_H^2
=m|\partial T|_A^2.
\tag{S19}
\]

Take \(\eta=\eta_0=\chi_0(\log\tau/J)\) and put
\(E=\int_X|\partial\eta_0|_A^2dV\). The chain rule gives

\[
E\le\frac{\|\chi_0'\|_\infty^2}{J^2}\,\mathcal G.
\tag{S20}
\]

On \(\Omega=\{\tau\le K^{1/3}\}\), \(\eta_0=1\), because \(1/3<2/5\). Let
\[
A_0=\int_X\eta_0^2\mathcal D\,dV,\qquad
B_0=\int_X\eta_0^2|\partial T|_A^2\,dV.
\]
Then (S17) says \(A_0+\frac m2B_0\le2mE\).
By (S18)–(S19) and \(|u|^2\le2|u+v|^2+2|v|^2\),

\[
\begin{aligned}
\int_\Omega
\bigl(N|\partial H|_H^2+|\partial T|_A^2\bigr)dV
&\le 2A_0+(2m+1)B_0\\
&\le (8m+4)E.
\end{aligned}
\]

Also \(B_0\le4E\), so
\[
\int_X
\bigl(|\partial\eta_0|_A^2+\eta_0^2|\partial T|_A^2\bigr)dV
\le5E.
\]

Adding and using (S20) proves (5.1) with (S0). This estimate includes the full transition region of \(\eta_0\). Its constant depends only on \(n\) and the fixed scalar cutoff \(\chi_0\), rather than on \(\mathsf b,K,M,l\) or the density \(r\). The threshold for strict feasibility depends on the already fixed distortion.

## 9. What can safely be used in a rewrite

A paper-style replacement can state Section 5 as a conditional energy lemma with inputs (S1), localized primitive closedness on the strictly feasible region, and finite \(E_\eta\). Its proof is (S3)–(S17), followed by the explicit scaling calculation (S18)–(S20).

The following distinctions should remain explicit:

- Localized balanced closedness is used only where the test and its first derivative contribute. The proof never differentiates \(\Theta_A\) globally without a spectral cutoff.
- Strong \(W^{1,2}\) approximation is used for the test form at fixed \(K,M,l\), while Fatou and monotone convergence handle the later limits. These are different operations.
- \(K,M,l\)-dependent spectral bounds justify admissibility, and \(C_{K,M}\) bounds an error that vanishes before \(M\) is removed. They are not used as the constant in (5.1).
- This section does not repair a failure in the derivation of (3.10) or (4.1). If either input remains unproved, the correct conclusion is the conditional energy lemma, not a completed proof of the Fino–Vezzoni assertion.

The sign and factorial checks above are direct finite-dimensional exterior algebra under the manuscript's conventions. No new bibliographic claim is needed to certify them.
