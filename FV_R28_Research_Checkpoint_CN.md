# Fino–Vezzoni R28：研究检查点与完整论证依赖

**检查节点：2026 年 12 月 15 日。基准稿日期：2026 年 12 月 13 日。**

本文记录本轮数学审查所得的结论、证明要点、适用范围和常数依赖，可用于复核英文重写稿及第 3 节补充证明。它不是逐步思维过程记录，也不以数值实验代替证明。

**本轮结论：把各部分已经给出的证明合并后，R28 从截断变分不等式到最终 Kähler 结论的依赖链已经闭合，本轮未识别出剩余数学缺口。** 这是本次审查的数学判断，不表示已经获得外部同行评议、期刊接受或数学界共识。局部审查最初采用“假设上游结论”的表述，是为隔离依赖；汇总时相应上游结论已有证明，不能继续把这些已供给的输入列为未证假设。

## 1. 来源、版本和本次交付边界

原始文件入口为 [GitHub 上的 FV_R28_Proof_EN.tex](https://github.com/kkc25/fino-vezzoni-proposed-proof/blob/main/FV_R28_Proof_EN.tex)。本次基准由以下内容标识锁定；main 分支以后可能变化，复核时应以内容标识为准。

| 项目 | 本次基准 |
|---|---|
| 原稿标识 | English review manuscript, R28，December 13, 2026 |
| Git blob | d94e7020195de8a56be2492e0939a68f560855bc |
| SHA-256 | 3a34f79623aafaaef9bed866e62cf84c59ad83f398a3b5f17d13692595b13492 |
| 英文重写稿 | FV_R28_Rewritten_EN.tex |
| 第 3 节详细补充 | FV_R28_Section3_Supplement_EN.tex |

原稿快照已与上述 Git blob 逐字节对齐。重写稿和补充稿是拟议版本，本轮没有修改 GitHub 仓库、提交或发布。

作者信息按原稿保留：**Ke-kuk Chow¹˒²、Bo Xiao¹**。单位保持原文：¹ School of Mathematical Sciences, University of Chinese Academy of Sciences；² Academy of Mathematics and Systems Science, Chinese Academy of Sciences。重排章节、补足证明和修改引文格式均不改变署名及单位。

## 2. 数学目标与依赖链

设紧复流形 \(X\) 同时有 balanced 度量 \(\omega_{\mathrm b}\) 和 SKT 度量 \(\omega\)：
\[
d(\omega_{\mathrm b}^{n-1})=0,\qquad dd^c\omega=0,\qquad dd^c=i\partial\bar\partial.
\]
两者不要求相同或共形。维数一、二已有直接结论，主要论证处理 \(n\ge3\)。令 \(m=n-1\)、\(Q=\operatorname{tr}_{\omega}H\)、\(\Delta=\det_{\omega}H\)、\(\kappa(H)=Q+|H|_{\omega}\)，在仿射配对条件和 \(0\le H,\ \kappa(H)\le K\) 下构造截断解。记 \(J=\log K\)、\(A=NH^{-1}\)、\(mT=\log(N/\Delta)\)。

仿射条件的准确形式是
\[
\int_X(H-\omega)\wedge\Psi=0
\quad\text{对每个光滑实闭 }(n-1,n-1)\text{ 形式 }\Psi.
\]
它蕴含 \(dd^cH=0\)，但不直接蕴含 \(dH=0\)。局部平坦逆度量记为 \(G_j\)，平方分区记为 \(\psi_j\)，定义
\[
q_j=G_j:H,\quad
\tau=\exp\!\left(\sum_j\psi_j\log(4+q_j)\right)\asymp4+Q.
\]
其中的移位数四使系数在半正定边界仍有良好空间导数。两种标量律为

| 律 | \(N_1\) | \(N_2\) |
|---|---|---|
| Law I | \(0\) | \(r^{n-1}\Delta^{-(n-2)}\) |
| Law II | \(F_K(\tau)^2/\Delta\) | \(\Delta^{-(n-2)}\) |

\[
F_K(s)=s^{p_*}(1+s/K^{1/4})^{1/2-p_*},
\quad p_*=1-\mathfrak b/J,\quad \beta=1-J^{-1}.
\]
常数 \(\mathfrak b\) 与高斯混合核的另一参数不是同一个量。选择 \(J\ge4\mathfrak b\) 后，\(F_K\) 的对数斜率介于二分之一和 \(p_*\) 之间，这是单调性与第六节吸收共同使用的结构。

论证分工如下：
\[
\begin{gathered}
\text{第2节：存在、乘子、质量界}
\Longrightarrow \text{P1--P9}
\Longrightarrow(3.8)\Longrightarrow(3.9)\Longrightarrow(3.10),\\
\text{第4节加权不等式}\Longrightarrow\mathcal G<\infty
\Longrightarrow\text{第5节能量界}\Longrightarrow\text{第6节 }\mathcal G\le CJ,\\
\text{Law I：统一体积界}\quad+\quad
\text{Law II：闭正流及正的绝对连续顶次质量}
\Longrightarrow X\in\mathcal C\Longrightarrow X\text{ 为 Kähler}.
\end{gathered}
\]

balanced 条件给出 \(\int Q\,dV\le C\)，且这个常数与 Law I 的概率密度 \(r\) 无关。SKT 条件供应分部积分与精确配对。两种标量律分别完成体积控制和近似闭性，不能只保留其中一种。

第 2 节已单独复核：弱紧凸集上的有限交性质给出 Minty 型解；沿与严格可行的 \(\omega\) 相连的线段，用 Fatou 和单调收敛得到 \(H>0\) 几乎处处及 \(A,N\in L^1\)。严格单调性给出唯一性。在连续测试空间分离后得到
\[
\mathcal B=\Theta_A+\Pi_{\rm lo}-\Pi_{\rm up},\qquad d\mathcal B=0,
\]
以及原稿 (2.5)。正负极分解和支撑函数给出两个正乘子。由
\[
N\le\delta\operatorname{tr}A+C_\delta(1+Q)
\]
选定足够小的固定 \(\delta\)，再使用 balanced 第一矩，得到
\[
\int_X(Q+N+\operatorname{tr}A)dV+
\|\Pi_{\rm lo}\|+K\|\Pi_{\rm up}\|\le C. \tag{C1}
\]
分离步骤只把测度与连续测试形式配对，没有预先使用可能未定义的 \(H\wedge\mathcal B\)。

存在性并未假定解光滑。先对一致正定的竞争者在未知 \(H\) 中施加线性半空间条件，有限个条件若不可同时满足，分离得到非负权重；代入这些竞争者的凸组合，单调性立即产生矛盾。弱紧性随后给出共同解。再与 \(\omega\) 作凸组合，奇异点上的逆矩阵项趋于正无穷，而负部可积有界，因而奇异点集合必须为零测集。最后将算子从竞争者移回解，才得到原来的变分不等式。这个次序说明后续逆矩阵确实有几乎处处定义，而不是把可逆性当作额外正则性输入。

测度分离的严格可行点同样重要：它保证分离泛函中标量坐标的系数不为零，可以正规化。所得有号流的闭性来自它消灭仿射方向；上、下乘子则是剩余 Hermitian 极矩阵的正负部分。支撑函数的积分等式通过可测选取及连续截断逼近证明，不要求测度支集上的 \(H\) 有连续代表。

## 3. P1–P6：核、闭形式正则化和精确配对

| 编号 | 本轮状态 | 必须保留的准确含义 |
|---|---|---|
| P1 | 已证明 | \(\Box_0w_h=k_h-\delta_0\)，且 \(|\nabla w_h|\le Chk_h,\ |w_h|\le Ch^2k_h\) |
| P2 | 已证明 | 光滑闭形式在闭的 \(L^1\) 形式中强稠密；不声称奇异测度的全变差强逼近 |
| P3 | 已证明 | 分区产生的测度项先精确抵消，所得 \(\mathcal B_h\) 是闭的 \(L^1\) 形式；不必光滑或正 |
| P4 | 已证明 | \(\int H\wedge\mathcal B_h=\int\omega\wedge\mathcal B\)，所有实际配对均有定义 |
| P5 | 已证明 | 一阶矩阵作用确为 \(W\mapsto L_hW+WL_h^*\)，含正确转置、共轭和符号 |
| P6 | 已证明 | 固定 \(y\) 后的平均核满足 \(\left|\int L_h(x,y)dx\right|\le Ch^2\) |

原稿采用 \(dx=\bigwedge_j(i\,dz_j\wedge d\bar z_j)=2^n d\lambda_{2n}\)，径向体积常数必须与此一致。原点通量给出 P1 中 Dirac 项的负号，积分量级为 \(\|w_h\|_1=O(h^2)\)、\(\|\nabla w_h\|_1=O(h)\)。卷积在图册内部完成，辅助截断在所需邻域等于一；“局部闭流延零”并不自动成为全空间闭流。

对纯双次数的闭流，平坦交换关系给出
\[
dd^c\Lambda_0D=\Box_0D.
\]
逐图应用 \(D\mapsto D+dd^c[\theta\Lambda_0(w_h*D)]\)，可保持闭性和双次数，对闭 \(L^1\) 形式作强 \(L^1\) 光滑逼近。该具体构造与 Demailly 的平坦交换关系相容，参见 Chapter VI, §6.1, Lemma 6.3、Theorem 6.4，[原始 PDF](https://www-fourier.univ-grenoble-alpes.fr/~demailly/manuscripts/agbook.pdf)。

令
\[
\mathcal B_h=\mathcal B+
\sum_jdd^c[\theta_j\Lambda_{0,j}(w_h*\mathcal B)].
\]
展开后 \(-\sum_j\theta_j\mathcal B\) 抵消原测度，其余项均为 \(L^1\)。先将仿射约束扩展到闭 \(L^1\) 测试形式，再用 \(dd^c\omega=0\)，便有
\[
\int H\wedge\mathcal B_h
=\int\omega\wedge\mathcal B_h
=\int\omega\wedge\mathcal B. \tag{C2}
\]

P6 还具有明确公式。令 \(D'_{ik}=\partial_i\theta(x)\bar\partial_kw_h(x-y)\)、\(L_h=\overline{\operatorname{tr}D'}I-(D')^*\)，则
\[
\int L_h(x,y)dx
=w_h*\bigl[\operatorname{Hess}_{\mathbb C}\theta-(\Box_0\theta)I\bigr](y). \tag{C3}
\]
二阶量级来自 \(\|w_h\|_1=O(h^2)\)。它适用于在 \(y\) 冻结的矩阵；一般 \(H_x\) 必须另作差分吸收。

## 4. P7：不交换矩阵的完整核心估计

在同一点令 \(H,U>0\)，先设两者迹不超过 \(K\) 以简化常数；若上界是固定倍数的 \(K\)，只改变末尾统一常数。设
\[
Z=U-H,\quad H_t=H+tZ,\quad
Y_t=H_t^{-1/2}ZH_t^{-1/2},\quad
\mathcal M=(A(H)-A(U)):Z.
\]
由 (2.2) 配方和 \(P'\ge cH_t/\operatorname{tr}H_t\)，正映射 \(B\mapsto(\operatorname{tr}B)I-B\) 给出
\[
\mathcal M\ge c\int_0^1N(H_t)
\operatorname{tr}\bigl((I-P_t^0)Y_t^2\bigr)dt,\qquad
P_t^0=H_t/\operatorname{tr}H_t. \tag{C4}
\]
这里没有损失 \(1/J\)。只对相对增量 \(W=H^{-1/2}ZH^{-1/2}\) 对角化，记特征值为 \(w_i\)，并在此基中令 \(s_i=H_{ii}\)、\(p_i=s_i/Q\)、\(\ell=1+\max|w_i|\)、\(S_0=\sum_i(1-p_i)w_i^2\)。\(H\) 在此基中一般不对角。迹的循环性仍给出
\[
\operatorname{tr}((I-P_t^0)Y_t^2)
=\sum_i\frac{\sum_{j\ne i}s_j(1+tw_j)}{\sum_js_j(1+tw_j)}
\frac{w_i^2}{(1+tw_i)^2}.
\]
在 \(0\le t\le(2\ell)^{-1}\) 上，相对特征值位于 \([1/2,3/2]\)，两种律均有 \(N(H_t)\asymp N(H)\)，所以 \(\mathcal M\ge cN(H)S_0/\ell\)。

再令
\[
B_*=\frac{H^{-1}}{\operatorname{tr}H^{-1}},\qquad
b_0=\frac{|ZH^{-1}|^2}{\operatorname{tr}H^{-1}}
=\operatorname{tr}(B_*WHW).
\]
在 \(H\) 的本征基中，\((\sum_{j\ne i}h_j)(\sum_{j\ne i}h_j^{-1})\ge1\) 证明 \(B_*\le I-H/Q\)，从而
\[
b_0\le QS_0,\qquad b_0\le2K\max|w_i|.
\]
若 \(|w_k|=\max|w_i|\)，则
\[
\ell b_0=b_0+p_k|w_k|b_0+(1-p_k)|w_k|b_0\le5KS_0.
\]
因此
\[
|ZA(H)|^2=N(H)\operatorname{tr}A(H)b_0
\le CK\operatorname{tr}A(H)\mathcal M. \tag{C5}
\]
交换端点得到另一端估计。转回固定坐标图只改变几何常数。这证明 P7，包括接近秩一和两端不交换的情形。

下乘子所需的另一个估计更直接。若 \(0\le H\le C_0KI\)、\(W\ge0\)、\(\operatorname{tr}W=1\)，则
\[
|HW|^2=\operatorname{tr}(H^2W^2)
\le C_0K\operatorname{tr}(HW^2)
\le C_0K\operatorname{tr}(HW). \tag{C6}
\]
所用的是 \(H^2\le C_0KH\)、\(W^2\le W\) 及正矩阵的迹序关系，并未假设 \(HW\) 为 Hermitian，更未假设 \(HW=WH\)。

这两条不交换估计的作用不同：C5 用单调性缺陷控制两个点之间的变化，C6 用下约束的非负配对控制下乘子的一阶项。它们都只通过对正矩阵取迹来使用 Loewner 序。把普通乘积 \(HW\) 直接视作正矩阵，或者把每个空间点分别对角化后忽略基的变化，都不是上述证明允许的操作。相对增量本征基中的 \(s_i\) 仅是 \(H\) 的对角元，而不是擅自指定的共同特征值。

## 5. P8–P9：冻结方式、平均和误差总账

P7、P8 中只冻结空间变量，\(N\) 对矩阵的依赖仍保留。固定坐标矩阵 \(U\) 后，两个密度都正比于 \(U^{-1}\)；背景因子、移位迹及 \(F_K\) 的空间对数导数一致有界，故
\[
\widehat A_x(U)=(1+O(h))\widehat A_y(U),\qquad |x-y|\le h. \tag{C7}
\]
即使 \(U\) 的最小特征值趋零，常数仍不变，因为空间微分没有微分 \(\det U\) 或 \(U^{-1}\)。

写 \(U=H_x,V=H_y,Z=U-V\)。密度主项减去 \(n\int N\) 后，以 \(O(h^2\int N)\) 的误差化为 \(\iint k\theta_x\widehat A_y(V):Z\)。交换 \(x,y\) 并平均，精确得到
\[
\begin{aligned}
&\tfrac14(\theta_x+\theta_y)\mathcal M_y\\
&+\tfrac14(\theta_x-\theta_y)(\widehat A_y(V)+\widehat A_y(U)):Z\\
&+\tfrac12\theta_y(\widehat A_y(U)-\widehat A_x(U)):Z.
\end{aligned} \tag{C8}
\]
平方分区满足 \(|\nabla\theta|\le C\sqrt\theta\) 和 \(|\theta_x-\theta_y|\le Ch\sqrt{\theta_x+\theta_y}\)。结合 C5、C7 和 Young，后两项由任意小的主缺陷份额加 \(C_\delta Kh^2(\operatorname{tr}\widehat A_x+\operatorname{tr}\widehat A_y)\) 控制。一阶密度项先减去 \(V\)，冻结部分利用 \(V\widehat A_y(V)=\widehat N_yI\) 和 C3；剩余部分再用 C5。

对于下乘子，C6 给出
\[
|H_x:(L_hW_y+W_yL_h^*)|
\le\delta\theta_xk(H_x:W_y)+C_\delta Kh^2k.
\]
对于上乘子，支撑亏损满足
\[
\mathfrak g(x,y)=K\rho_x(W_y)-W_y:H_x\ge0,\qquad
|H_x-KU_x(W_y)|^2\le CK\mathfrak g(x,y).
\]
支撑极大元在空间中一致 Lipschitz，支撑函数有一致二次 Taylor 余项；秩亏的 \(W_y\) 也包括在内。减去在 \(y\) 冻结的 \(KU_y(W_y)\)，有
\[
|H_x-KU_y(W_y)|\le C\sqrt{K\mathfrak g(x,y)}+CKh.
\]
冻结部分先对 \(x\) 积分再使用 P6，余项由上缺陷吸收。完全不需要在奇异乘子支集上指定 \(H_y\)。

支撑函数估计可以直接复核。对 \(W\ge0,\ W\ne0\)，以唯一正数 \(\rho\) 解 \(|(W-\rho I)_+|=\rho\)，令
\[
U(W)=\frac{(W-\rho I)_+}{\kappa((W-\rho I)_+)}.
\]
谱正负部分的正交性给出精确法向分解，继而得到
\[
\rho(W)-W:V\ge c|W|\bigl(1-\kappa(V)+|U(W)-V|^2\bigr).
\]
两次交换测试极大元，便有
\[
(|W|+|W'|)|U(W)-U(W')|\le C|W-W'|.
\]
因此即使极大元的秩发生变化，也不需要对谱正部进行未经证明的逐项二阶微分。坐标度量通过光滑合同变换进入；归一化 \(\operatorname{tr}W=1\) 保证变换后矩阵范数离零一致有界。上述 Lipschitz 界和支撑函数的差商夹逼已经足以给出空间二次余项。

| 误差来源 | 剩余上界，尚未使用 C1 |
|---|---|
| 密度对角项的 \(k_h*\theta-\theta\) | \(Ch^2\int N\) |
| 密度平均、空间冻结、一阶差分 | \(C_\delta Kh^2\int\operatorname{tr}A\)，另有可吸收的缺陷份额 |
| 冻结的密度一阶项 | \(Ch^2\int N\) |
| 下乘子一阶项 | \(C_\delta Kh^2\|\Pi_{\rm lo}\|\)，另有可吸收的下主项 |
| 上支撑函数平均及冻结项 | \(CKh^2\|\Pi_{\rm up}\|\) |
| 上乘子一阶余项 | \(C_\delta Kh^2\|\Pi_{\rm up}\|\)，另有可吸收的上缺陷 |
| 分区二阶导数项 | \(CKh^2\|\mathcal B\|_{\rm TV}\) |

由 C1，\(\|\mathcal B\|_{\rm TV}\le C\)，上乘子各误差甚至为 \(O(h^2)\)。固定选小的 \(\delta\)，使用 C2，便严格得到 P9：
\[
s_K+c(I_{\mathcal M}+I_{\rm lo}+I_{\rm up})\le CKh^2. \tag{C9}
\]
右边是统一的 \(CKh^2\)，不是未指定的 \(C_Kh^2\)。固定 \(K\) 后令 \(h\downarrow0\) 也给出 \(s_K=0\)。P7、P8、P9 在本轮均已证明。

这里 \(I_{\mathcal M},I_{\rm lo},I_{\rm up}\) 分别是 P9 中的单调性缺陷、下约束配对和上支撑缺陷的非负双积分。所有吸收参数都在 \(K,h\) 之前选定，不随帽或半径缩小。特别要保留这样的证明顺序：冻结部分利用有符号平均抵消，余项才取绝对值；若先对整个一阶表达式取绝对值，所需抵消就已丢失。

## 6. 两个无效捷径的具体反例

**第一，P6 的平均抵消不能单独控制任意 \(H_x\)。** 在原点附近取实截断 \(\theta(x)=a+c x_1\)，在远处光滑截断；可令它保持正并写成光滑函数的平方。充分小的 \(h\) 下，C3 给出 \(\int L_h(x,0)dx=0\)。取 \(W=e_2e_2^*\) 和
\[
H_x=\tfrac K2\mathbf1_{\{x_1>0\}}e_2e_2^*.
\]
它满足 \(H_x\ge0,\ \kappa(H_x)\le K\)。代入 P5，配对积分是非零常数乘
\[
K\int_{x_1>0}\partial_{x_1}w_h(x)dx
=-K\int_{x_1=0}w_h\,dS=-c_0Kh,\qquad c_0>0.
\]
最后一步来自 \(w_h(x)=h^{2-2n}w_1(x/h)\)。仅凭 P6 和有界性，一阶项确实只能保证 \(O(Kh)\)。这是针对错误推断的反例，不是满足变分不等式、闭流及全部其他条件的反例；P9 的缺陷吸收恰好补足了缺少的一阶量。

这里 \(dS\) 取与 \(dx\) 相应的超平面测度；换用普通实欧氏面积只改变正的常数。该反例中的跳跃场与核半径无关，所以确实排除了统一的二阶估计，而不只是展示某个依赖 \(h\) 的特殊测试。

**第二，\(L^\infty(dx)\) 等价类不能直接乘 Dirac 测度。** \(u_0=0\) 与 \(u_1=\mathbf1_{\{0\}}\) 代表同一 \(L^\infty(dx)\) 元素，但按所选逐点代表，\(\int u_0d\delta_0=0\)、\(\int u_1d\delta_0=1\)。矩阵版本可把 \(I\) 在原点改成 \(I+P\)。不能写下未说明代表的 \(H\Pi\)，再借弱收敛定义它。C2 先使测试流成为 \(L^1\)，乘子估计则保留两个独立变量或光滑卷积，正是为避开这一障碍。

## 7. 有向缺陷：必须使用正确的 \(D(y,x)\)

现在才把标量系数连同矩阵依赖一起冻结：
\[
\Phi_x(V)=\sum_\ell\frac{c_{\ell,x}}{\mu_\ell}(\det V)^{-\mu_\ell},\quad
D(x,y)=\Phi_x(H_y)-\Phi_x(H_x)-D\Phi_x(H_x)[H_y-H_x].
\]
这与 P7 中“只冻结空间”不同。其 Hessian 为
\[
\sum_\ell c_{\ell,x}W_\ell(H_t)
\bigl(|Y_t|^2+\mu_\ell|\operatorname{tr}Y_t|^2\bigr).
\]
保留实际单调性中的 \(1/J\)，并在固定 \(K\) 下比较段上系数与两端系数，得到
\[
D(x,y)+D(y,x)\le C_K\mathcal M_y.
\]
这里允许 \(C_K\)，不能改称统一常数。闭性局部化需要反向缺陷：
\[
D(y,x)\ge\lambda_{\min}(H_x)\operatorname{tr}\widehat A_y
-(n+1)\widehat N_y. \tag{C10}
\]
固定的正矩阵 \(H_x\) 必须在第二变量。当截断改变密度、且 \(\operatorname{tr}H_y^{-1}\) 足够大时，负项被第一项吸收：
\[
|\widehat A_y-\widehat A_y^{(l)}|\le C_{K,x}D(y,x).
\]
改用 \(D(x,y)\) 不会产生这一所需的强制项。

## 8. (3.8)–(3.10) 的准确结论

从 \(k_{2r}\ge cr^{-2n}\) 在 \(B_r\) 上的下界和 P9，先得到球内双积分界，再按 \(2^j\sqrt t\) 分壳，利用指数衰减得到 (3.8)：有向缺陷为 \(C_Kt\)，两个乘子积分保持 \(CKt\)。非对角尾项由 \(A,N\in L^1\)、有界 \(H\) 和有限乘子质量控制。

将下乘子分成绝对连续与奇异部分，仅对绝对连续部分用 Fatou，得到 \(\int H:M\,dx=0\)。由 \(H>0\) 几乎处处知 \(M=0\)，故 \(\Pi_{\rm lo}\) 奇异。这里没有对奇异部分取 \(H\) 的点值。

两方向缺陷之和控制 \(|H_y-H_x|^2\) 及 \(|\sqrt{W_{\ell,y}}-\sqrt{W_{\ell,x}}|^2\)。高斯差商界给出
\[
H,\sqrt{W_\ell}\in W^{1,2}_{\rm loc},\qquad
\int\widehat N|Y|^2dx<\infty. \tag{C11}
\]
这是固定帽 \(K\) 的结论，不断言 Sobolev 范数对 \(K\) 一致有界。冻结缺陷的二阶展开、实高斯协方差 \(I/2\) 和 Fatou 给出加权能量，实—复导数转换的系数一致。

对严格可行的 Lebesgue 点 \(x\)，令 \(I_h(x)\) 为原稿中归一化的局部缺陷和乘子质量。由 \(\int I_h\le C_Kh^2\)，
\[
\sum_j2^jI_{2^{-j}}(x)<\infty\quad\text{几乎处处},\qquad
I_h(x)/h\to0\quad\text{沿二进尺度}.
\]
正的最小特征值控制下乘子，正的帽间隙 \(K-\kappa_x(H_x)\) 控制上乘子，C10 控制密度截断误差。对闭流卷积并微分，误差为 \(C_{K,x}I_h(x)/h\)。先排除所有整数指标截断导数的非 Lebesgue 点集，以及每个截断的 Sobolev 链式法则例外集；这些集合的可数并仍为零测集。其后才选择 \(l=l(x)\)，得到
\[
d\Theta_A(x)=0,\qquad
d\widehat H\wedge\widehat H^{n-2}/(n-2)!=0. \tag{C12}
\]
C12 是**几乎处处严格可行点上、经光滑谱截断定义的局部弱导数恒等式**。它不是 \(\Theta_A\) 的全局分布闭性，也不自动给出每个此类点附近某个开集上的闭性。后文所用的正是这个范围。

这些限制并不削弱后续所需结论。第 5 节的标量截断使测试形式及其一阶导数全部支撑在严格可行区域，并由第二个谱截断把系数限制到紧的正定锥内；因此可以逐点使用 C12 后积分。截断外的不可逆边界或帽接触集没有被偷偷纳入闭性断言。全局闭正流要到第 7 节通过另一个序列 \(S_K\) 的质量紧性和 \(dS_K\to0\) 才产生。

## 9. 第 4 节：加权极限与负平方联合处理

第 4 节由 (3.8)、C11 和闭的有号流证明统一的 (4.1)。困难在一个负平方：不能对正负项各自随意取极限。核 \(P_t,L_t\) 满足 \(\dot P_t=\Box_0L_t\)，并使二次恒等式的首项系数恰为一，保留仅有 \(f/J\) 大小的正裕量。

强标量配对 (4.9) 的关键不是普通的 \(\nabla(L_t*q)\to\nabla q\)，而是对 \(w=\sqrt{W_\ell}\) 证明
\[
w\nabla(L_t*q)\longrightarrow w\nabla q\quad\text{强收敛于 }L^2.
\]
交换子恒等式把它归结为 \(wq,w\in W^{1,2}\) 的差商及 \(q\) 的有界性，再由对称化得到正确符号的配对极限。

对剩余误差引入
\[
e_x(y)=\sqrt{\widehat N_x}\min\{1,|H_x^{-1/2}H_yH_x^{-1/2}-I|\}.
\]
关于 \(y\) 的弱梯度有共同控制 \(g_*(y)=C_K\widehat N_y|Y_y|^2\in L^1\)，与参数 \(x\) 无关。先在 \(y\) 中光滑化，沿线积分，使用 \(H\) 自身的 Lebesgue 点性质，再用 Fubini，才可处理端点 \(y=x\)。不能只凭“几乎所有直线上的绝对连续性”消除参数依赖的对角坏集。

平移连续性给出误差族的一致可积性。固定 \(K\)，选取满足缺陷泛函导数条件的 \(t_\nu\downarrow0\)，再取差商子列。Fatou 给出
\[
\liminf D_{t_\nu}^{a}/t_\nu\ge\mathcal E.
\]
缺陷前的负号把它变成所需上极限界；正部一致可积允许反向 Fatou。下乘子的对应联合表达式非正。由此得到 (4.1)，包括正平方的可积性。中间的 \(C_K\) 只服务于固定帽收敛；最终统一上界来自乘子保持的 \(CKt\) 界和 C1。

## 10. 第 5、6 节：有序去截断和统一吸收

由 (4.1) 的正平方及 C11，先得到 \(\mathcal G=\int|\partial\log\tau|_A^2<\infty\)，没有循环使用第 5 节待证的能量界。令
\[
\Lambda_M=(1+e^{T-M})^{-1},\quad
\Phi_M=e^T\Lambda_M,\quad
\zeta_l=\zeta_l(\log\operatorname{tr}A).
\]
固定 \(K,M,l\) 后，测试形式 \(\eta^2\zeta_l^2\Phi_MP_{\widehat H}\) 具有紧的正谱范围，属于 \(W^{1,2}\)，一次弱分部积分合法。C12 给出原始性，外代数验证 (5.3) 的符号、阶乘和系数，特别是
\[
-i\alpha\wedge\bar\alpha\wedge\widehat H^{n-3}/(n-3)!
=|\alpha|_{\widehat H}^2\widehat H^n/n!.
\]

次序必须是：**固定 \(K,M\)，先 \(l\to\infty\)，其后才 \(M\to\infty\)**。前一步误差满足
\[
\frac{C_{K,M}}{l}\int\widehat N(1+|Y|^2)dx\to0.
\]
含 \(M\) 的常数消失后，单调收敛给出
\[
\int\eta^2\left(\mathcal D+\tfrac m2|\partial T|_A^2\right)dV
\le2m\int|\partial\eta|_A^2dV.
\]
对固定 \(\chi_0\)，(5.1) 可取保守常数 \((8m+9)\|\chi_0'\|_\infty^2\)，独立于 \(\mathfrak b,K,M,l\)。

第 6 节的平方恒等式已对一般复 \(G,Y\) 验证：
\[
|\mathcal Z(u)|_G^2=q_G|u|_A^2/N,\qquad
\langle\mathcal Z(u),Y\rangle_G=u^*Ap_G/N.
\]
变换 \(z=\bar Vw,\ G=VV^*\) 的共轭次序正确，矩阵指标由酉矩阵共轭，不需要 \(G,H\) 交换。跨图抵消需要秩敏感估计
\[
|\Lambda^{1/2}(G_j/r_j-I)v|
\le C\varepsilon\left(\sum_i(1-\lambda_i)|v_i|^2\right)^{1/2},
\qquad r_j=q_j/Q.
\]
逐列估计及 (6.6) 的加权方差证明它在趋于秩一时仍一致。非线性坐标变换产生 \(\Gamma_kH\)，相对平方误差至多 \(CQ\operatorname{tr}H^{-1}\)；乘以 \(f(Q)N\) 后，由 \(Qf(Q)\le C\) 化为 \(C\operatorname{tr}A\)。

最后得到
\[
\mathcal I\le C_0+\frac{C_2}{\mathfrak bJ}\mathcal G,\qquad
\mathcal G\le C_3+C_4J\mathcal I. \tag{C13}
\]
\(C_2,C_4\) 独立于 \(\mathfrak b\)。先固定小畸变及图册，再选 \(\mathfrak b>\max(2,2C_2C_4)\)，最后取充分大的 \(K\)，便有 \(\mathcal I\le C,\ \mathcal G\le CJ\)。此时尚未使用含 \(e^{-\mathfrak b/5}\) 的下界；该下界只在 \(\mathfrak b\) 固定后的全局构造中使用。

## 11. 常数和极限次序总表

| 步骤 | 允许的依赖 | 不可升级或交换的事项 |
|---|---|---|
| (2.6) 质量界 | 几何数据；Law I 可依赖固定 \(r\) | \(K\|\Pi_{\rm up}\|\) 中的 \(K\) 不能丢失 |
| P7、P8 | 固定图册、几何、固定 \(r\) | 不依赖条件数或 \(K\) |
| P9 | 统一 \(CKh^2\) | 不能以任意 \(C_Kh^2\) 代替 |
| \(D\) 与 \(\mathcal M\) 比较 | \(C_K\) | 不宣称对 \(K\) 一致 |
| (3.8) | \(D\)：\(C_Kt\)；乘子：\(CKt\) | 两种常数角色不同 |
| (3.9) | 固定帽的局部常数 | 不推出统一 Sobolev 范数 |
| (3.10) | \(C_{K,x}\)，依赖最小特征值与帽间隙 | 不延伸到接触集，不宣称全局闭性 |
| (4.9)–(4.15) | 固定 \(K\) 的收敛常数 | 联合负平方与缺陷后再取极限 |
| (4.1) 最终上界 | 独立于 \(K\) | 固定帽过程不能污染最终常数 |
| (5.3) 测试及误差 | \(C_{K,M,l}\)、\(C_{K,M}/l\) | 固定 \(K,M\) 先去 \(l\)，再去 \(M\) |
| (5.1)、C13 耦合系数 | (5.1)、\(C_2,C_4\) 独立于 \(\mathfrak b\) | 先图册、再 \(\mathfrak b\)、最后 \(K\) |
| Law I 概率密度 | 每个固定 \(r\) 可有自己的 \(K\) 子列 | 先得各自不等式，再做密度混合 |
| Law II 线性下界 | 可依赖已固定的 \(\mathfrak b\) | 不得提前用于选择 C13 的耦合常数 |

## 12. 全局闭合：两种律与两项几何判据

Law I 有 \(\Delta=re^{-T}\)、\(N=re^{(n-2)T}\)。质量界给出 \(T\) 分布的紧性；对紧支撑光滑 \(u\)，截断后的 \(u(T)\) 的 \(L^1\) 导数趋零。连通紧流形上的 Poincaré 不等式迫使极限分布为有限点 \(t_0\) 的 Dirac 质量。令 \(V_r=e^{-t_0}\)，则
\[
\Delta\to V_rr,\qquad N\to rV_r^{-(n-2)}.
\]
由 \(\operatorname{tr}A\ge c_rN^{1+1/[n(n-2)]}\)，第二个收敛是强 \(L^1\) 收敛。变分不等式和算术—几何平均给出任意固定有界竞争者 \(U\ge0\) 的
\[
\int r^{1-1/n}(\det_\omega U)^{1/n}dV\le V_r^{1/n},\qquad
V_r^{1/n}\int r^{1/n}dV\le C_0.
\]
取固定正概率密度 \(r_*\)，令 \(r=(r_*+\rho)/2\)。以光滑正 \(\rho\) 逼近归一化的 \(\det U\)，消去密度依赖，得到
\[
\int\det_\omega U\,dV\le C_X,\qquad
C_X\text{ 与 }\|U\|_\infty\text{ 无关}. \tag{C14}
\]
每个密度先固定，再取自己的 \(K\) 子列即可；不要求对所有 \(r\) 的局部估计统一。C14 应用于 \(\omega+dd^cu\)，给出 bounded mass property；应用于 \((\omega+H_K)/2\)，展开混合行列式，给出 \(\int\sigma_2(H_K)\le C\)。

Law II 在正体积集合 \(E_K=\{Q\le L_0,\Delta^{-1}\le L_0\}\) 上有统一正的下特征值界和有界的 \(T\)。选择 \(\eta=\chi_1(\log\tau/J)\)、紧支撑 \(\phi(T)\)，令 \(S_K=\eta\phi(T)H_K\)。在导数贡献区，固定后的标量律满足 \(N\ge c(1+Q)\)，外幂范数比较使用
\[
\frac{Q^2h_2}{N}\le C\sigma_2(H_K).
\]
结合 (5.1)、(6.1)，得到 \(\|dS_K\|_1\le CJ^{-1/2}\to0\)。同时 \(S_K\ge c\mathbf1_{E_K}\omega\)。取共同子列，\(\mathbf1_{E_K}\rightharpoonup^*g_0\)、\(S_K\rightharpoonup S\)，则
\[
dS=0,\quad S\ge0,\quad S_{\rm ac}\ge cg_0\omega,\quad
\int g_0dV>0.
\]
因此 \(\int(S_{\rm ac})^n>0\)。这是先传递**线性下界**，再取极限密度的行列式；没有声称行列式随弱收敛连续。

还须把该量与非多重极乘积联系。局部写 \(S=dd^cu\)，径向正则化 \(u_\epsilon\downarrow u\)，固定 \(j\) 取 \(u_j=\max(u,-j)\)。先以光滑非负测试函数使用 Bedford–Taylor 单调连续性及 Fatou，得到测度不等式
\[
(dd^cu_j)^n\ge\mathbf1_{\{u>-j\}}(S_{\rm ac})^n.
\]
**在该不等式成立之后**才限制到超水平集，使用 plurifine 局部性并令 \(j\to\infty\)，得到
\[
\langle S^n\rangle\ge(S_{\rm ac})^n,\qquad
\int_X\langle S^n\rangle>0. \tag{C15}
\]
不能把超水平集指示函数直接当作弱收敛测试函数。C14 已先给出 bounded mass，故调用 BGL 的有限非多重极乘积也不循环。

此时 [Boucksom–Guedj–Lu，Corollary 3.23](https://link.springer.com/article/10.1007/s42543-025-00105-2) 的两项条件均已核对：bounded mass，以及闭正 \((1,1)\)-流的正顶次非多重极质量。该推论给出 \(X\in\mathcal C\)，不另要求此流光滑、处处严格正或 nef。随后 [Chiose，Theorem 0.2](https://www.imar.ro/~cjoita/MC-SCV/Chiose-closedobstruction.pdf) 应用于原给定的光滑 SKT 度量，得到 \(X\) 为 Kähler。

BGL 采用 \(dd^c=2i\partial\bar\partial\)，与本稿差一个因子二。通过势函数 \(u\leftrightarrow u/2\) 匹配，流本身、正性、有限性及 vanishing 条件不变。

## 13. 引文与论文样式核对

样式参考 [Liu–Xiao–Yang–Zhou, *Multiplier Submodule Sheaves and a problem of Lempert*, arXiv:2111.13452v2](https://arxiv.org/abs/2111.13452v2)，修订日期为 2024 年 5 月 14 日，共 56 页。该版本实际采用数字引文，如 [1]、[2]，不是 [Yau89] 一类字母标签。它是写作和排版参考，不承担本稿的数学证明。

AMS 文档类与参考文献标签是不同设置：amsart 本身不决定标签类型；`amsplain` 生成数字标签，`amsalpha` 生成作者—年份型字母标签。内部 BibTeX 键可以保持原样。重写稿改用 amsplain，不应为模仿参考论文而继续强制保留原稿的 amsalpha。

两项书目信息已由第一手来源核实：

1. Boucksom–Guedj–Lu, *Volumes of Bott–Chern Classes*，Springer 页面明确列出线上发表日期 **2025 年 6 月 16 日**。关键定位为 Definitions 1.16–1.17、Theorem 2.2、Corollary 3.23。[出版页](https://link.springer.com/article/10.1007/s42543-025-00105-2)。
2. L. M. Bregman, *The relaxation method of finding the common point of convex sets and its application to the solution of problems in convex programming*，*USSR Computational Mathematics and Mathematical Physics* **7(3)** (1967), 200–217，DOI **10.1016/0041-5553(67)90040-7**。卷号是 7，期号是 3。[Elsevier 原始条目](https://www.sciencedirect.com/science/article/pii/0041555367900407)。

最终几何应用应明确写作 **BGL Corollary 3.23** 与 **Chiose Theorem 0.2**。文献提供的是已经核对条件的外部定理；P9、有向缺陷、截断及统一吸收仍由本稿自身证明，不能用文献名称代替。

## 14. 进一步独立复核清单——不是本轮已发现的证明缺口

以下事项适合由未参与本轮整理的读者重新检查。列出它们是为提高独立检验效率，不表示相应步骤仍未证明。

- **复矩阵与归一化：** 按指标独立验证 P5、C5、(6.2) 的共轭次序，以及 \(dx=2^nd\lambda\)、高斯协方差、原始形式阶乘。复矩阵实验只作诊断，真正依据是所附代数证明。
- **局部化与代表：** 沿嵌套坐标图追踪卷积支撑，确认乘子配对均使用光滑卷积或独立双变量；重读 C10 及选择 \(l(x)\) 之前排除可数坏集的次序。
- **统一性：** 对照常数表，防止把固定帽的 \(C_K\) 混入 P9、(4.1)，或在选定 \(\mathfrak b\) 前使用含 \(e^{-\mathfrak b/5}\) 的下界。
- **极限方向：** 重核第 4 节联合表达式的负号、一致可积性及反向 Fatou；第 5 节先 \(l\) 后 \(M\)；Law I 先固定密度；非多重极部分先取得测度不等式再限制集合。
- **全局接口：** 从 C14、C15 独立核对 BGL 两项条件，再核对 Chiose 使用的是原给定 SKT 度量，而不是未经证明光滑的极限流。
- **稿件一致性：** 将最终英文主稿、补充稿、BibTeX 与本检查点逐项交叉校对，检查编号、假设、作者单位和源版本标识是否同步。

这些接口在本轮审查中都有相应证明，尚未发现需要新增数学假设的环节。进一步审阅应针对这条完整论证，而不是把已经排除的捷径重新当作证明，或把外部认可状态混同为数学步骤的成立与否。

