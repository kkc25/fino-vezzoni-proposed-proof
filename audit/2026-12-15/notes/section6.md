# Independent audit of Section 6: complete conditional proof

Source: `input/FV_R28_Proof_EN.tex`, Section 6, equations (6.2)–(6.7). This audit specifically includes complex, non-real off-diagonal inverse metrics and arbitrary complex derivative tensors. It does not assume that H commutes with any chart metric.

## Status

**The algebra and estimates in Section 6 can be proved as stated, conditional on the preceding analytic estimates (2.6), (3.9), (4.1), and (5.1), including the fixed-cap integrability explained in Section 5.1.** I found no counterexample to (6.2)–(6.7). The proofs below establish, rather than merely numerically suggest:

- Both identities and both contraction inequalities in (6.2), with the manuscript's conjugations.
- The linear-frame transformation formulas, including the transformation of p and the coordinate density.
- The principal expression (6.3) and the exact expansion (6.5).
- Both estimates in (6.6), uniformly as H approaches rank one.
- The rank-sensitive cross-chart estimate and the small-distortion absorption in (6.4).
- Control of nonlinear chart errors by an absorbable part plus the already bounded masses.
- The two inequalities used in the final absorption, with the product of their coupling constants independent of the large parameter b.

The numerical and exact example checks at the end are additional diagnostics. They are not substitutes for these proofs. This conclusion does **not** validate the prerequisites (especially the passage to (4.1) and the cutoff argument proving (5.1)); those require their own audits.

## 1. Conventions and the relevant uniform bounds

At one point, freeze a reference coordinate frame, normalize ω=I, and diagonalize H by a constant unitary transformation. Write

\[
H=\operatorname{diag}(h_1,\ldots,h_n),\quad
Q=\sum_i h_i,\quad \lambda_i=h_i/Q,\quad
\Lambda=\operatorname{diag}(\lambda_i).
\]

The derivative tensor is arbitrary complex:

\[
Y_{k;ij}=\frac{\partial_kH_{i\bar j}}{\sqrt{h_i h_j}},
\qquad L_k=\sum_iY_{k;ii}.
\]

No Hermitian symmetry is imposed on a slice Y_k. A real Hermitian field has complex ∂-derivatives whose individual slices need not be Hermitian. All formulas below hold for this general situation.

For an inverse metric G=G* >0, set

\[
q_G=\operatorname{tr}(GH),\quad
D_{G,k}=\frac{1}{q_G}\sum_{i,l}G_{li}\sqrt{h_i h_l}\,Y_{k;il},
\]

\[
p_{G,i}=\sum_{k,l}G_{lk}\sqrt{h_i h_l}\,Y_{k;il},
\quad \mathcal Z(u)_{k;ij}=\delta_{kj}\sqrt{h_k/h_i}\,u_i,
\quad X_G=Y-\mathcal Z(D_G).
\]

The weighted tensor norm contracts only the derivative index:

\[
\|Y\|_G^2=\sum_{i,j}\sum_{k,l}\overline{Y_{k;ij}}G_{kl}Y_{l;ij}.
\]

Take all G_j within ε of I. Then, uniformly over H>0,

\[
(1-C\varepsilon)Q\le q_j\le(1+C\varepsilon)Q,
\quad |Y|_{G_j}^2\asymp|Y|^2.
\]

Put t=Q/(4+Q), u=1−t, d=u+1/J, γ=b/J, and f(Q)=(4+Q)^−β. For J≥4b and b>2,

\[
\gamma\le\tfrac14,\quad\beta=1-J^{-1}\ge\tfrac78,
\quad f(Q)\asymp(4+Q)^{-1},
\]

\[
t_j\asymp t,\quad 1-b_j=1-\beta t_j\asymp d,
\quad b_j\asymp t.
\]

The comparison for f uses Q≤K and J=log K. For chart traces bounded by a fixed multiple of K, the same conclusion has a fixed geometric constant. Important consequences are

\[
Qf(Q)\le C,\qquad f(Q)/d\le C,
\qquad f(Q)/(d+\gamma)\le C,
\]

and

\[
\frac{q_j f_j}{b_j}
=\frac{(4+q_j)^{1/J}}\beta\le C.
\]

All these constants are independent of b subject to J≥4b.

## 2. Exact complex contraction formulas: (6.2)

Let A=NH⁻¹. Directly expanding the indices gives

\[
\begin{aligned}
\|\mathcal Z(u)\|_G^2
&=\sum_{i,j}G_{jj}\frac{h_j}{h_i}|u_i|^2\\
&=q_G\sum_i\frac{|u_i|^2}{h_i}
=\frac{q_G}{N}|u|_A^2.
\end{aligned}
\]

For the complex sesquilinear pairing,

\[
\begin{aligned}
\langle\mathcal Z(u),Y\rangle_G
&=\sum_{i,j,l}\sqrt{h_j/h_i}\,\overline{u_i}\,G_{jl}Y_{l;ij}\\
&=\sum_i\frac{\overline{u_i}}{h_i}
\sum_{j,l}G_{jl}\partial_lH_{i\bar j}
=\frac1N u^*Ap_G.
\end{aligned}
\]

This equality is complex-valued, before taking real parts. In particular, the manuscript's order `G_{lk}` in p_G is correct. A transpose or conjugate inserted in a different place would fail this identity.

Expanding `X_G=Y−Z(D_G)` now proves

\[
|X_G|_G^2=|Y|_G^2+
\frac{|p_G-q_GD_G|_A^2-|p_G|_A^2}{q_GN}.
\]

### The p-contraction inequality

For a general tensor X, set

\[
(T_GX)_i=\sum_{k,l}G_{lk}\sqrt{h_i h_l}\,X_{k;il}.
\]

After division by √h_i, this is a linear functional on the n derivative-index vectors `X_{·;il}`. The squared norm of its dual coefficient in the G metric is

\[
\sum_l h_l\,G_{ll}=q_G.
\]

Cauchy–Schwarz therefore gives

\[
\sum_i\frac{|(T_GX)_i|^2}{h_i}\le q_G|X|_G^2.
\]

Since `T_G Z(u)=q_G u`, one has `T_G X_G=p_G−q_GD_G`. Multiplying by N proves

\[
|p_G-q_GD_G|_A^2\le q_GN|X_G|_G^2.
\]

The trace identity is also exact:

\[
\operatorname{tr}(\mathcal Z(u)_k)=u_k,
\qquad\operatorname{tr}X_G=L-D_G.
\]

Applying Hilbert–Schmidt Cauchy–Schwarz after diagonalizing only the derivative-index metric G gives

\[
|L-D_G|_G^2\le n|X_G|_G^2.
\]

Finally, define the positive trace-one matrix

\[
P_G=H^{1/2}GH^{1/2}/q_G.
\]

Then `D_{G,k}=tr(P_GY_k)` and `|P_G|_{HS}≤1`; hence

\[
|D_G|_G\le|Y|_G,\qquad |D_G|\le|Y|.
\]

These conclusions do not require H and G to commute or Y to be real.

## 3. Linear changes of frame and conjugations

Factor G=VV*. Use the constant coordinate change z=bar(V)w. Then

\[
H'=V^*HV,\qquad
\partial'_a=\sum_k\overline{V_{ka}}\partial_k.
\]

The transformed derivative is

\[
F'_a=V^*\left(\sum_k\overline{V_{ka}}F_k\right)V,
\qquad F_k=\partial_kH.
\]

Let `B=H^{1/2}V(H')^{-1/2}`. Then B*B=I, so B is unitary, and

\[
Y'_a=B^*\left(\sum_k\overline{V_{ka}}Y_k\right)B.
\]

Consequently `Σ_a|Y'_a|²=|Y|_G²`. This proves the relative-derivative transformation even for noncommuting H and VV*.

The contractions satisfy

\[
p'=V^*p_G,\qquad \partial'q'=V^*(q_GD_G),\qquad q'=q_G.
\]

For instance,

\[
p'_i=\sum_a(F'_a)_{i\bar a}
=\sum_r\overline{V_{ri}}\sum_{k,s}G_{sk}\partial_kH_{r\bar s}.
\]

The coordinate density transforms as

\[
\widehat A'=|\det V|^2V^{-1}\widehat A(V^*)^{-1},
\qquad \widehat N'=|\det V|^2\widehat N.
\]

For a covector α'=V*α, one has `|α'|_{Â'}²=|det V|²|α|_Â²`. These factors cancel the volume-coordinate change when the integral is expressed in a single reference frame. Thus the principal terms of (4.1) have exactly the G_j-contracted form used in Section 6.

## 4. Derivation of the principal expression (6.3)

The mean exponent of the determinant weights is

\[
\frac{\mu_1N_1+\mu_2N_2}{N}=R-1,
\quad R=\frac{2N_1+mN_2}{N}\in[2,m].
\]

The principal contribution of the first two terms of (4.1), after using (6.2), is

\[
\psi_j f_jN\{(1-b_j)|Y|_{G_j}^2+b_j|X_j|_{G_j}^2
+(R-1)|L|_{G_j}^2\}.
\]

For the last term in (4.1), use `∂W_ℓ=−μ_ℓW_ℓL`, ignoring for the moment the bounded spatial corrections. The matrix parts are

\[
\partial\log f_j=-b_jD_j,
\qquad \partial\log c_1=2a(\tau)v,
\qquad \partial\log c_2=0.
\]

Their contribution is

\[
\psi_j f_jN(L,b_jD_j-2a(N_1/N)v)_{G_j}.
\]

Since `Ra_*=2aN_1/N`, this proves (6.3) exactly. All omitted terms here are dealt with in §9 below.

## 5. Law I and the outer region of Law II

### Law I

Here a_*=0 and R=m. At b_j=0 the quadratic form is

\[
|Y|_{G_j}^2+(n-2)|L|_{G_j}^2.
\]

At b_j=1, substitute `D_j=L−tr X_j` to obtain

\[
|X_j|_{G_j}^2+(n-1)|L|_{G_j}^2-(L,\operatorname{tr}X_j)_{G_j}.
\]

Completing the diagonal squares gives

\[
\sum_{i\ne l}|(X_j)_{\cdot;il}|_{G_j}^2
+\sum_i|(X_j)_{\cdot;ii}-L/2|_{G_j}^2
+(3n/4-1)|L|_{G_j}^2.
\]

This controls `|X_j|²+|L|²` with a dimension-dependent constant. Interpolation in b_j∈[0,1] yields

\[
\mathcal Q_j\ge c\{(1-b_j)|Y|^2+b_j|X_j|^2\}.
\]

Averaging gives the claimed positive multiple of `P=d|Y|²+tM_X`.

### Law II, τ>K^{1/3}

Here `a(τ)=1/2+O(K^{-1/12})`, with a constant independent of b. Split the form by N₁/N and N₂/N. The second part is the Law I form. In the first part, replacing `2a v` by D_j gives the interpolation of

\[
|Y|_{G_j}^2+|L|_{G_j}^2-(L,D_j)_{G_j}
\]

and

\[
|X_j|_{G_j}^2+|L|_{G_j}^2.
\]

The first controls `|Y|²+|L|²` because `|D_j|_G≤|Y|_G`.

For completeness, the perturbation estimate is uniform in the spectrum of H. Let C_j denote the contraction `Y↦D_j`. Direct calculation gives

\[
C_k\mathcal Z(u)=\Lambda G_k u/r_k,
\qquad r_k=q_k/Q.
\]

Since Y=X_j+Z(D_j),

\[
D_k-D_j=(C_k-C_j)X_j
+\Lambda(G_k/r_k-G_j/r_j)D_j.
\]

The two coefficient differences have operator norm at most Cε; thus

\[
|D_k-D_j|\le C\varepsilon(|X_j|+|D_j|).
\]

Also `1−t_k≤C/(4+Q)=O(K^{-1/3})` on the outer region. Therefore

\[
|2a v-D_j|\le C(\varepsilon+K^{-1/12})(|X_j|+|D_j|).
\]

The trace relation gives `|D_j|≤|L|+√n|X_j|`. Since b_j≥1/2 for sufficiently large K on this region, its endpoint square absorbs the perturbation for ε sufficiently small and K sufficiently large. The choices are independent of b except for the already required lower bound on K. This proves (6.4) outside Ω with no negative derivative term.

## 6. Inner-region algebra and the two rank-uniform estimates (6.6)

On Ω, set a=a_* and E=av−L. Substitute L=av−E. The last two terms of (6.3) become exactly

\[
\begin{aligned}
&a(\beta-a)|v|_{G_j}^2+\beta a(v,\delta_j)_{G_j}
+(R-1)|E|_{G_j}^2\\
&\qquad +(E,((2-R)a-\beta)v-\beta\delta_j)_{G_j}.
\end{aligned}
\]

This verifies (6.5), including the sign of the E,v coefficient. Since a≤a(τ)≤1−b/J,

\[
\beta-a\ge(b-1)/J\ge b/(2J).
\]

### Small trace, Q≤4

Here d≥1/2. Since `|v|≤|Y|`, `|δ_j|≤2|Y|`, and `Σψ_jδ_j=0`, subtracting f(Q)I from f_jG_j gives

\[
\left|\sum_j\psi_j f_j(v,\delta_j)_{G_j}\right|
\le C\varepsilon f(Q)|Y|^2.
\]

The E terms are bounded by an arbitrarily small multiple of `f(Q)|Y|²` plus `C f(Q)|E|²`. Since d+γ≤2, this latter term is bounded by `C f(Q)|E|²/(d+γ)`. Choosing ε small leaves a positive multiple of P, including its tM_X term. This proves the small-trace portion of (6.4).

### Large trace, Q>4

Now t≥1/2. Define

\[
S^2=\sum_i(1-\lambda_i)|v_i|^2,
\qquad T_0=Q|\partial H|_H^2.
\]

We prove

\[
S^2\le C(M_X+T_0),\qquad
\sum_j\psi_j|\delta_j|_{\Lambda^{-1}}^2
\le C(M_X+u^2|Y|^2).
\]

For the first bound, fix j and put z=D_j. When i≠k, the exact tensor identity is

\[
\begin{aligned}
\sqrt{\lambda_k}z_i
={}&\sqrt{\lambda_i\lambda_k}
\left(\frac{Y_{k;ik}}{\sqrt{\lambda_k}}
-\frac{Y_{i;kk}}{\sqrt{\lambda_i}}\right)\\
&+\sqrt{\lambda_k}(X_j)_{i;kk}
-\sqrt{\lambda_i}(X_j)_{k;ik}.
\end{aligned}
\]

It follows simply by substituting Y=X_j+Z(z). The parenthesis is √Q times the `(k,i,bar k)` coefficient of ∂H normalized by the H metric:

\[
\frac{Y_{k;ik}}{\sqrt{\lambda_k}}
-\frac{Y_{i;kk}}{\sqrt{\lambda_i}}
=\sqrt Q\frac{\partial_kH_{i\bar k}-\partial_iH_{k\bar k}}
{h_k\sqrt{h_i}}.
\]

Squaring, summing over i≠k, and using that all λ's lie in (0,1) gives

\[
\sum_i(1-\lambda_i)|(D_j)_i|^2
\le C(|X_j|^2+T_0).
\]

Jensen applied to `v=Σψ_jt_jD_j` proves the S estimate. The constants do not involve a lower bound on any λ_i.

For the second bound, use the isometry

\[
|\mathcal Z(z)|^2=|z|_{\Lambda^{-1}}^2.
\]

The weighted variance of Z(t_jD_j), whose mean is Z(v), is at most its mean square distance to Y:

\[
\begin{aligned}
\sum_j\psi_j|\delta_j|_{\Lambda^{-1}}^2
&\le\sum_j\psi_j|\mathcal Z(t_jD_j)-Y|^2\\
&=\sum_j\psi_j|(t_j-1)Y-t_jX_j|^2\\
&\le C u^2|Y|^2+2M_X.
\end{aligned}
\]

Again the bound is uniform near rank one. This completes the proof of (6.6).

## 7. The cross-chart cancellation is uniform near rank one

Put `B_j=G_j/r_j−I`. Its i-th diagonal entry satisfies

\[
(B_j)_{ii}=\frac{\sum_{l\ne i}\lambda_l((G_j)_{ii}-(G_j)_{ll})}{r_j}
=O(\varepsilon(1-\lambda_i)).
\]

For the off-diagonal entries in the same column,

\[
\sum_{k\ne i}\lambda_k|(B_j)_{ki}|^2
\le C\varepsilon^2(1-\lambda_i).
\]

Including the diagonal entry gives the column estimate

\[
|\Lambda^{1/2}B_je_i|\le C\varepsilon\sqrt{1-\lambda_i}.
\]

Triangle inequality and finite-dimensional Cauchy–Schwarz imply

\[
|\Lambda^{1/2}B_jv|\le C_n\varepsilon S.
\]

This proof remains valid for complex off-diagonal entries. It does not replace Λ by a uniformly positive matrix and therefore does not lose a factor as λ_min→0.

Let `α_j=r_j f_j/f(Q)`. The logarithmic derivative of qf(q) is

\[
\frac{d\log(qf(q))}{d\log q}=1-\beta\frac q{4+q}.
\]

Since q_j/Q=1+O(ε), the mean value estimate gives

\[
|\alpha_j-1|\le C\varepsilon d.
\]

The coefficient difference decomposes as

\[
f_jG_j/f(Q)-I=\alpha_jB_j+(\alpha_j-1)I.
\]

Using `Σψ_jδ_j=0`, Hermitian symmetry of B_j, and the Λ-weighted dual pairing,

\[
\begin{aligned}
\left|\sum_j\psi_jf_j(v,\delta_j)_{G_j}\right|
&\le C\varepsilon f(Q)(S+d|v|)
\left(\sum_j\psi_j|\delta_j|_{\Lambda^{-1}}^2\right)^{1/2}\\
&\le C\varepsilon f(Q)(S+d|Y|)(\sqrt{M_X}+u|Y|).
\end{aligned}
\]

By (6.6), t≥1/2, u≤d, and d≤1 on this region, each product on the right is bounded by a fixed multiple of

\[
P+T_0=d|Y|^2+tM_X+T_0.
\]

For example, `u|Y|√T₀≤T₀/2+u²|Y|²/2`, and u²≤d. Thus

\[
\left|\sum_j\psi_jf_j(v,\delta_j)_{G_j}\right|
\le C\varepsilon f(Q)(P+T_0).
\]

This is the required cancellation. A crude comparison of each f_jG_j with the identity without the Λ-dependent column estimate would not justify this uniformly near rank one; the displayed proof supplies the missing precision.

## 8. Finishing (6.4), with constants independent of b

The first two squares of (6.3) already give `c f(Q)P`. The last section absorbs the P part of the averaged v,δ term for ε sufficiently small, leaving a loss `C f(Q)T₀`.

The averaged E,δ term is bounded, using (6.6) and `|δ|≤|δ|_{Λ^{-1}}`, by

\[
C f(Q)|E|(\sqrt{M_X}+u|Y|)
\le\eta f(Q)P+C_\eta f(Q)|E|^2.
\]

Because d+γ≤2, the last term has the required bound by `C_η f(Q)|E|²/(d+γ)`.

For E,v, its coefficient `((2−R)a−β)` is bounded by a dimensional constant. There are two cases.

**If a≥1/2**, the positive term in (6.5) satisfies

\[
a(\beta-a)\ge b/(4J)=\gamma/4.
\]

Together with `d|Y|²≥d|v|²`, this controls `(d+γ)|v|²`. Reserve fixed fractions of both positive terms and use Young:

\[
C|E||v|\le\eta(d+\gamma)|v|^2+C_\eta\frac{|E|^2}{d+\gamma}.
\]

**If a<1/2**, the exact trace relation and Jensen give

\[
|v|\le|L|+\sqrt{nM_X}
\le a|v|+|E|+\sqrt{nM_X}.
\]

Thus `|v|≤2|E|+2√(nM_X)` and

\[
C|E||v|\le\eta M_X+C_\eta|E|^2.
\]

Since t≥1/2, M_X is controlled by P, and the same denominator conversion applies.

Choose η as fixed small numbers and reserve fixed fractions of the positive squares. None of these choices depends on b. Combined with the small-trace and outer-region proofs, this establishes

\[
\sum_j\psi_jf_j\mathcal Q_j
\ge f(Q)\left[cP-C\mathbf1_\Omega
\left(Q|\partial H|_H^2+\frac{|E|^2}{d+b/J}\right)\right]
\]

with c,C independent of b. The distortion ε is chosen first and kept fixed.

## 9. Nonlinear coordinate changes and spatial coefficient errors

### 9.1 The form of the coordinate correction

For a holomorphic coordinate transition, the coefficient matrix transforms by a holomorphic factor on its holomorphic form index and an antiholomorphic factor on its antiholomorphic index. A ∂-derivative differentiates only the former. After freezing the transition Jacobian, the extra term has the form

\[
\Gamma_kH
\]

with Γ_k uniformly bounded on compact chart overlaps. It need not commute with H. The normalized correction is

\[
E_k^Y=H^{-1/2}\Gamma_kH^{1/2},
\quad |E^Y|^2\le C Q\operatorname{tr}H^{-1}.
\]

This follows directly by summing `|(Γ_k)_{ij}|² h_j/h_i`. Its matrix trace is tr Γ_k, hence bounded. Likewise

\[
\frac{|\operatorname{tr}(G_j\Gamma_kH)|}{q_j}\le C,
\]

because `|tr(BH)|≤||B||op tr H` for H≥0. Therefore the corrections to D_j, L, and v are bounded covectors. The induced Z correction has squared norm at most

\[
C\sum_i\lambda_i^{-1}=C Q\operatorname{tr}H^{-1}.
\]

The same bound holds for the correction to X_j.

### 9.2 The two positive squares

Applying Young to the Y and X squares gives an arbitrarily small multiple of `f(Q)NP` plus

\[
C f(Q)NQ\operatorname{tr}H^{-1}
=C Qf(Q)\operatorname{tr}A\le C\operatorname{tr}A.
\]

No inverse eigenvalue remains outside the already integrable mass tr A. Thus noncommuting frame errors are harmless at the required scale.

### 9.3 Scalar terms and coefficients

Spatial logarithmic derivatives of the determinant/metric coefficients are bounded. The spatial part of ∂log τ is bounded: subtract a common `log(4+Q)` in the partition-derivative terms and use comparable shifted traces. The actual and frozen chart traces have relative derivative differing by O(1), as above. The F_K logarithmic slope is bounded by one. It follows that all scalar errors have the bound

\[
C f(Q)N(1+|Y|).
\]

Young yields

\[
C f(Q)N|Y|\le\eta f(Q)Nd|Y|^2+C_\eta\frac{f(Q)}dN.
\]

Since f(Q)/d≤C, the remainder is controlled by ∫N. Again the constants are independent of b.

### 9.4 Partition derivatives

The term proportional to ∂ψ_j L requires retaining its weight:

\[
f_jN|\partial\psi_j||L|
\le\eta\psi_j f(Q)Nd|Y|^2
+C_\eta\frac{|\partial\psi_j|^2}{\psi_j}\frac{f(Q)}dN.
\]

For ψ_j equal to a square of a smooth real function, the quotient is bounded, with value zero assigned on the zero set.

For the other partition term in (4.1), (6.2) gives

\[
2f_j|(\partial\psi_j,p_j-\partial q_j)_A|
\le2f_j|\partial\psi_j|_A\sqrt{q_jN}|X_j|_{G_j}
\]

in the actual j-th chart. Young bounds this by

\[
\eta\psi_j f_jNb_j|X_j|_{G_j}^2
+C_\eta\frac{q_jf_j}{b_j}\frac{|\partial\psi_j|_A^2}{\psi_j}.
\]

The remainder is at most `C(|∂ψ_j|²/ψ_j) tr A`, since q_jf_j/b_j≤C. Returning to the reference frame adds only the errors already controlled above.

### 9.5 Fixed-cap integrability

The Y terms are integrable at fixed K by (3.9). For the possibly large Z(D_j) terms,

\[
f(Q)Nt|\mathcal Z(D_j)|^2=f(Q)tQ|D_j|_A^2.
\]

The actual derivative satisfies `D_j=(∂q_j)/q_j+O(1)`, so

\[
f(Q)Nt|\mathcal Z(D_j)|^2
\le C(4+Q)^{-2}|\partial q_j|_A^2+C\operatorname{tr}A.
\]

After multiplication by ψ_j, this is integrable by the fixed-cap conclusion of Section 5.1. Thus all the expansions and absorptions here involve finite quantities; there is no subtraction of two undefined infinite integrals. This integrability is a prerequisite inherited from the Section 4/5 audit.

## 10. The two final inequalities and absorption

Set

\[
\mathcal I=\int_X f(Q)NP\,dV.
\]

Combining (4.1), the proved estimate (6.4), and the error bounds above gives

\[
\mathcal I\le C+
C\int_\Omega f(Q)N
\left(Q|\partial H|_H^2+\frac{|E|^2}{d+b/J}\right)dV.
\]

The scalar-law identity gives

\[
m\partial T=RE+O(1).
\]

This includes the bounded derivatives of the background density and of the coordinate determinant. Because `Qf(Q)≤C` and `H≤QI`,

\[
f(Q)NI\le C NH^{-1}=CA.
\]

Thus the gradient part of E contributes at most

\[
C\frac Jb\int_\Omega|\partial T|_A^2\,dV.
\]

The bounded part contributes at most C∫N, since `f(Q)/(d+b/J)≤C`. This is precisely why one must retain the f(Q) numerator; bounding the reciprocal denominator alone by J/b would give a needless additive loss.

The torsion term is at most `C∫_ΩN|∂H|_H²`. Since J/b≥4, it is also at most the same integral times CJ/b. Therefore

\[
\mathcal I\le C_0+C_1\frac Jb
\int_\Omega(N|\partial H|_H^2+|\partial T|_A^2)\,dV.
\]

Invoking the separately assumed (5.1) proves

\[
\mathcal I\le C_0+\frac{C_2}{bJ}\mathcal G.
\]

The coupling constant C₂ is independent of b: it comes from the uniform principal inequality and the stated b-independent constant in (5.1). Any dependence of the additive bound C₀ on fixed data is irrelevant to this absorption.

For the converse, Jensen and `Z(t_jD_j)=t_j(Y−X_j)` give

\[
|\mathcal Z(v)|^2\le Ct^2(|Y|^2+M_X),
\qquad |v|_A^2=\frac NQ|\mathcal Z(v)|^2.
\]

The elementary comparisons

\[
\frac{t^2}{Q}\le CJf(Q)d,
\qquad \frac{t^2}{Q}\le CJf(Q)t
\]

follow from `Jd≥1`, t≤1, and f(Q)≍(4+Q)⁻¹. Hence

\[
|v|_A^2\le CJ f(Q)NP.
\]

Since `∂log τ=v+O(1)` and ∫tr A≤C,

\[
\mathcal G\le C_3+C_4J\mathcal I.
\]

C₄ is independent of b: neither the geometric comparison nor the preceding elementary weights use b. Substitution gives

\[
\mathcal I\le C_0+\frac{C_2C_3}{bJ}
+\frac{C_2C_4}{b}\mathcal I.
\]

Choose the atlas and its distortion first, then `b>max(2,2C₂C₄)`, and finally K large enough for J≥4b and the outer-region threshold. The last coefficient is below 1/2. Thus

\[
\mathcal I\le C,\qquad\mathcal G\le CJ.
\]

For Law I the derivative loss in (6.4) is absent, so the I bound follows directly before this feedback step.

## 11. Exact and numerical checks

### Complex random checks of (6.2) and frame changes

I tested 600 independent complex examples in dimensions n=3,4,6. The eigenvalues h_i ranged between 10⁻³ and 10³; V was a dense complex invertible matrix, G=VV*, and Y was an arbitrary dense complex tensor.

Maximum relative residuals were approximately:

| Identity | Maximum relative residual |
|---|---:|
| `||Z(u)||_G²=q_G||u||_A²/N` | 8.9×10⁻¹⁶ |
| Complex mixed contraction | 9.3×10⁻¹⁵ |
| Square completion in (6.2) | 6.2×10⁻¹⁵ |
| `tr X=L−D` | 2.6×10⁻¹⁶ |
| Transformed relative norm | 3.1×10⁻¹⁰ |
| `p′=V*p_G` | 1.5×10⁻¹⁵ |
| `∂q′=V*(q_GD_G)` | 6.2×10⁻¹⁶ |
| Complementary-density pairing transformation | 6.8×10⁻¹¹ |

The larger last-bit discrepancies in the relative norm and density pairing occurred in ill-conditioned matrix inversions. Both contraction inequalities held. The maximum p-contraction ratio was 0.9999942, so the test also sampled close to equality.

### Exact rational complex check

Use H=diag(1,4,9) and

\[
G=\begin{pmatrix}
1&i/10&(1+2i)/20\\
-i/10&11/10&-i/15\\
(1-2i)/20&i/15&9/10
\end{pmatrix}.
\]

This G is positive definite, for example by strict Hermitian diagonal dominance with positive diagonal. Take N=1, `u=(1+i,2−i,−1+2i)`, and, for indices k,i,j∈{1,2,3},

\[
Y_{k;ij}=\frac{k(i+1)-j+1}{7}
+\mathrm i\,\frac{k(j+1)-i+1}{11}.
\]

Symbolic computation gives q_G=27/2, `||Z(u)||_G²=411/8`, and exactly zero residuals in the complex mixed identity, square completion, and trace identity. Thus the checks genuinely include non-real off-diagonal coefficients.

### Rank-one coercivity diagnostic

For n=3, ε=0.03, three dense complex G_j, positive weights summing to one, J=1000, b/J=0.025, a_*=0.975, R=2, and Q=10⁶, I restricted the principal quadratic form to the linear subspace E=0 and ∂H=0. For

\[
\lambda=(1-2\delta,\delta,\delta),\qquad
\delta=10^{-2},10^{-4},\ldots,10^{-12},
\]

the least generalized eigenvalue of `Σψ_jf_jQ_j/[f(Q)P]` stayed between 0.989388 and 0.989484. This was a numerical search for the most dangerous rank-one cancellation, not a proof; the uniform inequalities in §§6–8 are the proof.

## Rewrite recommendation

Section 6 does not need a new principal inequality. It needs fuller proofs of the complex contraction formulas, the column estimate for `Λ^{1/2}(G/r−I)`, the weighted variance bound, and the exact error budget. With those expansions, it is a valid conditional theorem from (2.6), (3.9), (4.1), and (5.1). It should not be used to claim the full manuscript is proved until the independent derivations of those prerequisites have been closed.
