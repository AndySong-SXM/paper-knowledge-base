# Paper 183：耦合映射格子中同步混沌的稳定性与开关间歇性

## 一、题录

| 项目 | 内容 |
|---|---|
| **中文标题** | 耦合映射格子中同步混沌的稳定性与开关间歇性 |
| **英文标题** | Stability of synchronous chaos and on-off intermittency in coupled map lattices |
| **作者** | **Mingzhou Ding（丁明州）**、**Weiming Yang（杨维明）**；E-mail：ding@walt.css.fau.edu、yang@walt.css.fau.edu |
| **单位** | Program in Complex Systems and Brain Sciences, Center for Complex Systems and Department of Mathematical Sciences, Florida Atlantic University, Boca Raton, Florida 33431（佛罗里达大西洋大学 复杂系统与脑科学计划 / 复杂系统中心 / 数学科学系） |
| **期刊/DOI** | *Physical Review E* **56 (4): 4009–4016**，1997 年 10 月；DOI **10.1103/PhysRevE.56.4009**（文内编号 `@S1063-651X(97)07210-3#`）；PACS **05.40.+j, 05.45.+b**；© 1997 The American Physical Society |
| **文献类型** | 期刊论文（Research Paper）；**收稿 1997-04-25** |
| **篇幅** | **8 个 PDF 页**（letter 612×792 pt，APS 老式双栏，Acrobat Distiller Daemon 2.1 for SunOS/Solaris，CreationDate 1997-09-27）；5 节（I 引言 / II 全局耦合稳定性与 on-off 间歇起始 / III on-off 间歇时间序列特征 / IV 最近邻耦合与同步混沌稳定性 / V 结论）；**式 (1)–(27)**；**0 数值表格、6 幅图**（Fig.1–6）；参考文献 **13 条** |
| **基金/项目** | **无基金信息**（APS 1997 版式不列致谢/基金栏） |
| **关键词** | coupled map lattice（CML）；synchronous chaos；blowout bifurcation；on-off intermittency；transversal Lyapunov exponent；nearest-neighbor coupling |
| **入库来源与日期** | 坚果云 01-文献库公开分享（hash=`DW3I3mwQ6Jf5DRj59KEGIAA`），文件 `1997-Eng-Ding-耦合映射格子中同步混沌的稳定性与开关间歇性.pdf`，**178,621 字节 / 8 页**，北京时间 mtime **2023-11-23 12:59**；**2026-12-30** 按 `updates/2026-12-29.md`「四、下一日顺延队列」唯一队首出队精读（当日坚果云零新上传，连续十二日）。经 `pubDIRLink` 重下载 178,621 字节（SHA-256 `8776755475a0f0bc108162d26730405cab944a4436ab2ec0bffb01f19c7b8c33`）与目录 size 完全一致；`pdfinfo` 元数据 Producer=`Acrobat Distiller Daemon 2.1 for SunOS/Solaris (SPARC)`、CreationDate=1997-09-27、Pages=8，与题录年份/版式吻合 |
| **判重结论** | **通过**。英文/中文题名、DOI `10.1103/PhysRevE.56.4009`、作者组合 Ding M / Yang W、"on-off intermittency"/"开关间歇性" 均未出现在任何 `paper_*.md` 精读题录；仅 **paper_182 第 147 行**「CML / 时空混沌谱系」把池内该文件标为**本文即 paper_182 的 ref[8]**（Ding M, Yang W, *Phys Rev E* 1997;56(4):4009-16）并列入下一日队首，属引用/队列而非精读题录；`paper_038` 命中 "4009" 系 DOI 尾数 `10.1109/JIOT.2025.3540097`、`paper_146` 命中系标题数字巧合，均非同篇。池内含 `Ding`/`间歇`/`4009`/`开关` 的 relPath 共 7 条，逐篇区分（Kaneko 1985 时空间歇性＝paper_049、Zhou 2019 Cournot 博弈、Ding 2022 LWE 博士论文、Ding 2024 分数阶异质神经元网络、Ding 2025 隐藏多翼忆阻 NN、Ding 2026 SRA 重建方法），`jg_pool.json` 全池比对无中英文译名重复对应已读条目 |
| **层级口径** | 本篇属**池内直读存量**，非新增下载推荐；系 **paper_182（Khellat 2011 GNCML）的 ref[8]**，也是 **paper_049（Kaneko 1985 CML 时空间歇性）**之后 CML 同步混沌稳定性分析的经典理论节点。与 paper_182 构成"同步混沌的严格判据 / 失稳后行为"直接上下游对读；理论向、非图像加密，契合用户偏好 |

---

## 二、研究动机与核心贡献

**动机链**：① 耦合映射格子 [1] 作为耦合振子与偏微分方程的离散类比，是研究时空动力系统直觉与概念的标准模型 [1,9]；② 设某参数区间内系统存在**唯一同步混沌吸引子**（每一格点混沌演化且彼此同步），当参数越过某分岔点后同步混沌失稳、被异步混沌取代；③ 在相当一般条件下，紧接分岔之后动力学呈现 **on-off 间歇性** [3–7]——长时间近似同步（层流相，laminar phase）被某些格点偏离同步态的短促爆发（burst）打断，参数越远离分岔点爆发越频繁，最终进入完全发展的非均匀混沌；④ 按 Ott 与 Sommerer [2] 的术语，该分岔是**时空意义上的非滞回 blowout 分岔**（nonhysteretic blowout bifurcation）：对称性来自各格点相同单元导致的空间平移不变性，"非滞回"因相空间中不存在与同步混沌吸引子共存的其它吸引子；若存在多吸引子则为滞回 blowout 并出现 riddled basins [8]；⑤ 已有同步周期轨道稳定性分析 [10] 与 on-off 间歇时间序列的普适标度理论 [3–7]，但缺少**从局部映射 Lyapunov 指数直接算出同步混沌失稳临界耦合强度**的显式条件，以及**网络规模如何限制同步混沌可观测性**的定量判据。

**核心贡献（结论自述三条 + 方法论延伸）**：
1. 对**全局耦合**的 $N$ 维映射格子，导出计算同步混沌态失稳并分岔为异步混沌的**显式参数条件**：横向 Lyapunov 指数谱 $\lambda_i^\perp=h_i+\ln(1-\epsilon)$，临界耦合 $\epsilon_c=1-e^{-\lambda_1}$（一维）与 $\epsilon_c=1-e^{-h_1}$（$N>1$）；
2. 证明/论证分岔后 on-off 间歇时间序列具有**普适特征**：层流相分布 $P(T)\sim T^{-3/2}e^{-T/T_s}$、$T_s\sim(\epsilon_c-\epsilon)^{-2}$、功率谱三段标度、平均爆发幅度与 $\epsilon_c-\epsilon$ 线性，并给出其数学起源（带参量驱动的线性方程）；
3. 对**最近邻耦合**，证明同步混沌的稳定性是**系统尺寸 $L$ 的函数**，大系统无法观测到同步混沌；导出局部映射最大 LE 与最大可观测格点数 $L_m=\mathrm{int}\!\left[2\pi/\cos^{-1}(e^{-\lambda_1})\right]$ 的关系（surjective logistic 情形 $L_m=6$）；
4. 方法论上，把**循环矩阵谱闭式**作为统一工具贯穿全局耦合与最近邻耦合两种拓扑，并给出 $N>1$ 情形横向投影的等价线性化式 (22)，使一维映射的 on-off 普适理论可直接迁移到高维局部映射。

---

## 三、系统方程与模型构造

### 3.1 全局（平均场）耦合模型（式 1–2，II 节）

$$x_{n+1}(i)=(1-\epsilon)f\big(x_n(i)\big)+\frac{\epsilon}{L}\sum_{j=1}^{L}f\big(x_n(j)\big) \tag{1}$$

$$x_{n+1}=f(x_n) \tag{2}$$

- $\mathbf x$ 为 **$N$ 维列向量**；$n$ 为时间步；$i,j=1,\dots,L$ 为格点编号；$f$ 为 $N$ 维非线性映射函数；$\epsilon$ 为耦合强度，**$0\le\epsilon\le1$**（式 1 说明；引言表述为 $0<\epsilon<1$）；$L$ 为耦合单元总数；
- 局部映射式 (2) 假定**本身是混沌的**；由式 (1)(2) 可见 $x_n(i)=x_n(j)\equiv x_n$ 是解，即**完全同步混沌态可能存在**；可观测的充要条件是对应 $N$ 维同步流形是吸引/稳定的；
- **与 paper_182 的关键结构差异**：式 (1) 的求和**包含自身格点**，故耦合矩阵对角元为 $1-(L-1)\epsilon/L$、非对角 $\epsilon/L$；paper_182 的 GNCML 式 (2) 求和**排除自身**（$L+1$ 个格点、$\epsilon/L\sum_{i\ne j}$），对角为 $1-\epsilon$、非对角 $\epsilon/L$。两者循环矩阵谱因此不同（见 §4.1 与 §8）。

### 3.2 同步流形与循环矩阵 Jacobi（式 3–9，N=1）

一维情形重写式 (3)(4)；同步吸引子位于 $L$ 维相空间对角线，$\mathbf z=[x(1),\dots,x(L)]^T$。沿同步轨道微分得切向量演化 $\delta\mathbf z_{n+1}=\mathbf J_n\delta\mathbf z_n$（式 6），其中

$$\mathbf J_n=f'(x_n)\,\mathbf J,\qquad
\mathbf J=\begin{pmatrix}
1-(L-1)\epsilon/L & \epsilon/L & \cdots & \epsilon/L\\
\epsilon/L & 1-(L-1)\epsilon/L & \cdots & \epsilon/L\\
\vdots & \vdots & \ddots & \vdots\\
\epsilon/L & \epsilon/L & \cdots & 1-(L-1)\epsilon/L
\end{pmatrix}_{L\times L} \tag{7}$$

- $\mathbf J$ 为**循环矩阵**，与移位矩阵 $\mathbf S$（式 8，次对角 1、左下角 1）可交换：$\mathbf J\mathbf S=\mathbf S\mathbf J$，故共享特征向量 $\mathbf E_m=\big(\exp(2\pi i\frac{m-1}{L}),\exp(4\pi i\frac{m-1}{L}),\dots,\exp(2L\pi i\frac{m-1}{L})\big)^T$，$m=1,\dots,L$（式 9）；
- $m=1$ 给 $\mathbf E_1=(1,1,\dots,1)^T=\mathbf v_1$ 沿对角方向、特征值 **1**；其余为 **$(L-1)$ 重退化特征值 $(1-\epsilon)$**，其对称矩阵性质保证特征向量张成与对角正交的 $(L-1)$ 维子空间 [12]；
- 由 Lyapunov 指数定义 [11]，$\lambda_1=\lim_{n\to\infty}\frac1n\ln\big|\prod_{m=1}^n f'(x_m)\big|$，即**与局部一维映射的 LE 相同**（由混沌假设 $\lambda_1>0$）；$\lambda_2=\cdots=\lambda_L=\lambda_1+\ln(1-\epsilon)$ 称**横向 Lyapunov 指数**，决定同步混沌的线性稳定性，**与格点数 $L$ 无关**（与最近邻情形形成对比）。

### 3.3 $N>1$ 维局部映射推广（式 11–20）

局部 $N$ 维映射 $\mathbf x_{n+1}=f(\mathbf x_n)$ 有 $N$ 个 LE $h_1\ge h_2\ge\cdots\ge h_N$，$\mathbf A_n=D_{\mathbf x}f(\mathbf x_n)$ 为 Jacobi（式 12–13）；$\mathbf z=[\mathbf x^T(1),\dots,\mathbf x^T(L)]^T$ 为 $(L\times N)$ 维向量，$\mathbf J_n$ 为 $(L\times N)\times(L\times N)$ 块循环矩阵（式 15），块结构由 $[1-(L-1)\epsilon/L]\mathbf A_n$ 与 $(\epsilon/L)\mathbf A_n$ 构成。取 $\mathbf v_i^{\parallel}=[\mathbf e_i^T,\dots,\mathbf e_i^T]^T$ 得流形内 LE $\lambda_i^\parallel=h_i$（式 16–17）；取 $\mathbf v_i^{\rm vertical}=[a_1\mathbf e_i^T,\dots,a_L\mathbf e_i^T]^T$（$[a_1,\dots,a_L]$ 为与 $[1,\dots,1]$ 正交的单位向量）得**横向 LE**

$$\lambda_i^{\rm vertical}=h_i+\ln(1-\epsilon),\qquad \lambda_1^{\rm vertical}=h_1+\ln(1-\epsilon) \tag{16–18 前}$$

**数值例（Hénon 局部映射）**：$x_{n+1}=y_n+1-a x_n^2,\ y_{n+1}=b x_n$（式 19–20），$a=1.4,\ b=0.3$ 时最大 LE $h_1=0.4207$；$L=100$ 全局耦合，式 (18) 给 $\epsilon_c=0.3434$。同步流形距离度量

$$d_n=\frac1L\sum_{i=1}^{L}\big|x_n(i)-\bar x_n\big|,\qquad \bar x_n\ \text{为空间平均} \tag{III 节前}$$

$\epsilon>\epsilon_c$ 时 $d_n$ 长期恒为 0（任意初值），$\epsilon<\epsilon_c$ 呈 on-off 间歇。

### 3.4 最近邻耦合模型（式 25–26，IV 节）

$$x_{n+1}(i)=(1-\epsilon)f\big(x_n(i)\big)+\frac{\epsilon}{2}\big[f\big(x_n(i-1)\big)+f\big(x_n(i+1)\big)\big] \tag{25}$$

- 一维局部映射、**周期边界条件** $x_n(0)=x_n(L)$；$N>1$ 可类似讨论；
- $\mathbf K_n=f'(x_n)\mathbf K$，$\mathbf K$ 同为**循环矩阵**（对角 $1-\epsilon$、相邻 $\epsilon/2$、首尾 $\epsilon/2$），$\mathbf K\mathbf S=\mathbf S\mathbf K$，特征向量仍为式 (26) 的 $\mathbf E_m$；特征值为 $1-\epsilon+\epsilon\cos(2\pi(m-1)/L)$。

---

## 四、核心方法

### 4.1 稳定条件、blowout 分岔与临界耦合（式 10、18）

- $\epsilon$ 较大使 $0<\lambda_1<-\ln(1-\epsilon)$ 时全部横向 LE 为负，同步混沌稳定且是唯一可观测行为；耦合减弱至 $\lambda_1>-\ln(1-\epsilon)$ 时横向 LE 全正，系统经 **blowout 分岔**产生异步态；
- 一维局部映射临界耦合（式 10）：$\boxed{\epsilon_c=1-e^{-\lambda_1}}$；$N>1$（式 18）：$\boxed{\epsilon_c=1-e^{-h_1}}$。**局部映射越混沌（$\lambda_1$/$h_1$ 越大），$\epsilon_c$ 越大**；
- $\epsilon$ 略小于 $\epsilon_c$ 时：同步流形仍是 $\epsilon>\epsilon_c$ 侧的唯一吸引子 ⇒ 远离流形的点仍被吸引回来，与"流形已失稳"共同造成距离变量的 on-off 间歇。

### 4.2 on-off 间歇的数学起源与普适标度（式 21–24，III 节）

- $N=1$：取与对角正交的单位向量 $\mathbf v$，$d_n=|\mathbf v^T\delta\mathbf z_n|$ 度量轨迹与同步流形距离，演化（式 21）

$$d_{n+1}=\big|(1-\epsilon)f'(x_n)\big|d_n=\eta_n d_n,\qquad \eta_n=(1-\epsilon)f'(x_n)$$

$d=0$ 是式 (21) 的不动点（同步流形不变性）；$\langle\ln|\eta_n|\rangle<0$ 时该不动点稳定 [6,7]，等价于 $\lambda_1+\ln(1-\epsilon)<0$，与 LE 判据一致。**正是这条带参量驱动的线性方程**使既有 on-off 间歇普适理论 [3–7] 可直接适用；
- $N>1$：式 (22) $d_{n+1}=|(1-\epsilon)y_n|\hat d_n=\eta_n\hat d_n$，其中 $y_n$ 为 $\mathbf A_n$ 拉伸量、$\hat{\mathbf v}$ 与 $N$ 维同步流形正交；式 (21)(22) 同构 ⇒ 高维局部映射的间歇序列应共享一维映射的普适性质；
- **普适标度**（[7,13] 随机游走类比）：层流相长度 $T$ 分布（式 23）$P(T)\sim T^{-3/2}e^{-T/T_s}$，交叉时间（式 24）$T_s\sim(\epsilon_c-\epsilon)^{-2}$，其中 $\tau=0.01$ 为判定 on/off 的阈值（$d>\tau$ 视为 on、$d<\tau$ 为 off，$\tau$ 需小到式 (21)/(22) 线性近似成立）；[13] 指出典型混沌映射 $\eta_n$ 自相关指数衰减 ⇒ 应用 [7] 理论时取普通布朗运动指数 $H=1/2$；
- 功率谱三区（[4] 预测）：低频 $S(f)$ 为常数、中频 $S(f)\sim(1/f)^{1/2}$、高频 $S(f)\sim(1/f)^2$；平均爆发幅度与 $\epsilon_c-\epsilon$ 线性（[5] 理论）。

### 4.3 最近邻耦合的尺度效应（式 27，IV 节）

LE 谱（降序）：$\lambda_1=\lim_{n\to\infty}\frac1n\ln\big|\prod_{m=1}^n f'(X_m(i))\big|$；$\lambda_2=\lambda_1+\ln[1-\epsilon+\epsilon\cos(2\pi/L)]$；$\lambda_L=\lambda_1+\ln(1-2\epsilon)$（$L$ 偶）或 $\lambda_1+\ln[1-\epsilon-\epsilon\cos(2\pi/L)]$（$L$ 奇）。与全局耦合不同，**LE 是 $L$ 的函数**：$L$ 大时最大横向 LE $\lambda_2\approx\lambda_1>0$，加上 $\epsilon\le1$ 的自然限制 ⇒ **大最近邻耦合系统不存在稳定同步混沌吸引子**。固定 $\lambda_1$，令 $\epsilon=1$、$\lambda_2=0$ 得最大可观测格点数（式 27）

$$\boxed{L_m=\mathrm{int}\!\left[\frac{2\pi}{\cos^{-1}\big(e^{-\lambda_1}\big)}\right]}$$

$\mathrm{int}(\cdot)$ 为向下取整。surjective logistic $f(x)=1-2x^2$ 时 $\lambda_1=\ln 2$ ⇒ **$L_m=6$**，即超过 6 个最近邻耦合 surjective logistic 映射即无法观测稳定同步混沌。

---

## 五、动力学与实验指标（逐项）

> **全文 0 张数值表格**，所有定量值散见正文/图注，以下逐项精确列出并注明缺失项；6 幅图（Fig.1–6）经 `pdftoppm` 170dpi 渲染 p1–p8 图像核读。

| 指标 | 本文数值/结论 | 说明 |
|---|---|---|
| **Lyapunov 指数（解析/给定）** | 局部映射：$\lambda_1=0.5490$（$f(x)=1-ax^2,\ a=1.9$）、$h_1=0.4207$（Hénon $a=1.4,b=0.3$）、$\lambda_1=\ln2=0.693147$（surjective logistic $1-2x^2$）；横向 LE 闭式 $\lambda_i^\perp=h_i+\ln(1-\epsilon)$；最近邻 $\lambda_2=\lambda_1+\ln[1-\epsilon+\epsilon\cos(2\pi/L)]$ | **无 LE 数值表/谱扫描**；仅 3 个局部映射 LE 数值 + 解析闭式 |
| **临界耦合强度** | $\epsilon_c=0.4225$（logistic $a=1.9$，$L=100$，式 10）、$\epsilon_c=0.3434$（Hénon，$L=100$，式 18） | 均经独立复算：$1-e^{-0.5490}=0.422473$、$1-e^{-0.4207}=0.343413$，与论文四位小数一致 |
| **数值例参数** | $L=100$；Fig.1 $\epsilon=0.43\,(>\epsilon_c),\ 0.41$（略小）、$0.385$（远离）；Fig.2 $\epsilon=0.34$（**图注**）／$0.338$（**正文 III 节前**，矛盾见 §九）；Fig.3 $\epsilon_1=0.415$（+）、$\epsilon_2=0.4075$（△）；Fig.5 $a=1.9,\ \epsilon=0.41$；$\tau=0.01$；统计 **1 000 000 个不同层流相** | Fig.2 纵轴 $d\in[0,0.8]$、横轴 $n\in[0,10000]$ |
| **层流相分布/标度** | $P(T)\sim T^{-3/2}e^{-T/T_s}$；$T_s\sim(\epsilon_c-\epsilon)^{-2}$；Fig.3(a)(b) 双对数直方图中斜率 $-3/2$ 直线仅"guide the eye"；Fig.4 $\log_{10}T_s$ vs $\log_{10}(\epsilon_c-\epsilon)$ 约从 $(-2.4,4.0)$ 到 $(-1.8,2.85)$，实测斜率 $\approx-1.92$（理论 $-2$） | $H=1/2$ 布朗运动指数 [13] |
| **功率谱** | 中频 $S(f)\sim(1/f)^{1/2}$、高频 $S(f)\sim(1/f)^2$，Fig.5 两条参考直线斜率 $-1/2$ 与 $-2$；**低频常数区未观测到**（作者归因于所需时间序列过长） | Fig.5 $\log_{10}S(f)$ vs $\log_{10}f$ |
| **平均爆发幅度** | 与 $\epsilon_c-\epsilon$ 线性（[5] 理论），Fig.6 横轴 $0.02$–$0.06$、纵轴 $\langle A\rangle\approx0.028$–$0.078$ | 100 个全局耦合 logistic 映射 |
| **最大可观测格点数** | $L_m=6$（$\lambda_1=\ln2$，$\epsilon=1$，$\lambda_2=0$）；等价临界核算 $L=6$ 时 $\lambda_2=0$、$L=7$ 时 $\lambda_2=+0.220724>0$ | 最近邻耦合、周期边界 |
| **NPE / PE / SE / $C_0$ / 谱熵 / 模糊熵** | **全部缺失**（1997 年理论论文，无复杂度指标） | — |
| **NIST / TestU01 / PRNG** | **全部缺失**（无随机序列生成内容） | — |
| **NPCR / UACI / 信息熵 / 相关性** | **全部缺失**（非加密论文） | — |
| **密钥空间 / 密钥敏感度** | **全部缺失** | — |
| **鲁棒性 / 抗噪声 / 抗攻击** | **缺失**；仅阈值 $\tau$ 选择与"低频功率谱需极长时间序列"的方法论讨论 | — |
| **耗时 / 复杂度 / 硬件 / FPGA / DSP** | **全部缺失**；唯一"规模"信息是统计用 $10^6$ 个层流相与 $n\le10^4$ 时间步 | — |
| **统计显著性 / 误差棒 / 多次独立试验** | **缺失**；Fig.3/4/5/6 均为单次数值实验的散点/折线，无置信区间 | — |
| **鲁棒性定量对比 / 横向方法对比** | **缺失**；理论对照限于 [4,5,7,13] 的解析预测，无其它 CML 模型或同步判据的定量比较 | — |

---

## 六、不足（逐条，指出评测缺口）

1. **0 张数值表格、无 LE 数值谱/分岔图/参数平面分区图**：全部结论靠 6 幅定性时间序列/双对数图支撑，$\lambda_1=0.5490$ 与 $h_1=0.4207$ 未说明计算步数、初值、算法（Benettin/QR 或未给），不可直接复算；对比 paper_182 的 Fig.5 参数平面五类区域，本篇缺少可视化的同步—异步边界。
2. **Fig.2 参数标注自相矛盾**：图注写 $\epsilon=0.34$ 略小于 $\epsilon_c=0.3434$，正文 III 节前写 "for $\epsilon=0.338$ which is slightly less than $\epsilon_c$"；两者差 $0.002$，对横向 LE 分别为 $+0.005185$ 与 $+0.008210$（都只略正），间歇强度显著不同，却未说明以何者为准。
3. **$\lambda_L$ 谱排序/记号疑点**：循环矩阵 $\mathbf K$ 的精确谱最小值为 $1-\epsilon-\epsilon\cos(\pi/L)$（$L$ 奇），文中却写 $\lambda_L=\lambda_1+\ln[1-\epsilon-\epsilon\cos(2\pi/L)]$；如 $L=7,\epsilon=1$ 时文中参数 $-0.623490$、精确谱最小 $-0.900969$。此外 $\epsilon>0.5$ 且 $L$ 偶时 $1-2\epsilon<0$、奇时参数亦可为负，而式 (13)/(16) 的 LE 定义含绝对值 $|\cdot|$，此处 $\ln$ 未取绝对值，疑为疏漏（不影响以 $\lambda_2$ 为主导的稳定性结论与式 (27)）。
4. **稳定条件依赖"同步混沌是唯一吸引子"假设**：非滞回 blowout 的论证以"$\epsilon>\epsilon_c$ 侧无共存吸引子"为前提，但全文未做吸引子共存/盆结构（riddled basin）检验；引言自己指出滞回情形会出现 riddled basins [8]，却未给出判定或排除方法。
5. **局部映射限定过窄**：数值验证仅 $f(x)=1-ax^2$（logistic 型）与 Hénon 两类，全局耦合的求和含自身（与 paper_182 排除自身的 GNCML 不同），未覆盖非均匀耦合、时变耦合、噪声、异质格点；$N>1$ 的理论仅靠式 (22) 的投影等价性"预期"普适性，无高维（$N\ge3$）数值验证。
6. **on-off 标度仅验证到定性层面**：$-3/2$、$-2$、$-1/2$ 三条参考线均标 "plotted to guide the eye only"，未做拟合系数/决定系数/置信区间；Fig.4 实测斜率约 $-1.92$（图上读点误差范围内）；低频 $S(f)$ 常数区**未观察到**，作者仅以"需要长得不可接受的时间序列"解释；$T_s$ 的绝对数值、$(\epsilon_c-\epsilon)^{-2}$ 的比例系数均未给。
7. **$\tau$ 阈值敏感性未评估**：$\tau=0.01$ 由"使线性近似成立"定性选定，未扫描 $\tau$ 对 $P(T)$、$T_s$、爆发幅度的影响；层流相定义与 on/off 判定存在主观自由度。
8. **最近邻结论的边界条件苛刻**：$L_m$ 由 $\epsilon=1$（耦合上界）与 $\lambda_2=0$（临界）导出，$L_m=6$ 是 $\ln2$ 映射下 $\mathrm{int}[6.000000]$ 的**恰临界**结果；未讨论 $L_m$ 随 $\lambda_1$、$\epsilon<1$ 的完整相图，也未做有限精度/数值误差对"$\lambda_2\approx0$"判定的影响（对位 paper_170/175/177/178 的有限精度主线）。
9. **无任何工程/应用闭环**：无保密通信、无 PRNG、无图像加密、无硬件；$L_m=6$ 的"大规模系统无法同步"结论也未与任何实际网络规模/拓扑数据对照；13 条参考文献偏老（1984–1996），无基金、无致谢。

---

## 七、可借鉴之处

1. **循环矩阵谱闭式统一处理耦合拓扑**：全局耦合 $\mathbf J$ 的特征值 $\{1,\ (1-\epsilon)^{(L-1)}\}$、最近邻 $\mathbf K$ 的 $\{1-\epsilon+\epsilon\cos(2\pi(m-1)/L)\}$，直接把 $L$ 维（或 $L\times N$ 维）同步误差系统的 LE 谱化为局部映射 LE 加一个对数项；可迁移到知识库全连接 HNN、CML 图像加密格点、同步控制误差系统的稳定性判据（paper_008/024/037/164/172/174）。
2. **"横向 LE + blowout 分岔 + on-off 间歇"三层分析框架**：把"同步态是否稳定"（横向 LE 符号）、"失稳临界点"（$\epsilon_c$ 闭式）、"失稳后动力学长什么样"（层流相分布/功率谱/爆发幅度）串成完整链条，恰好补上 paper_182 只给"渐近同步充分条件"与"混沌充分条件"却未刻画失稳过渡的缺口。
3. **$\epsilon_c=1-e^{-\lambda_1}$ 的设计型公式**：由局部映射最大 LE 直接反推所需最小耦合强度，可用于混沌同步/保密通信系统的耦合参数整定（对位 paper_164/172/180/181 的同步控制器设计），且明确"越混沌越难同步"的定量权衡。
4. **系统尺寸判据 $L_m=\mathrm{int}[2\pi/\cos^{-1}(e^{-\lambda_1})]$**：把"网络规模限制同步可观测性"写成可计算的解析式，是知识库同步族（有限/固定/预设时间同步、脉冲同步）缺少的尺度视角；亦可与 paper_182 定理 3 "同步速率受格点数影响" 的定性断言互补。
5. **带参量驱动线性方程 $d_{n+1}=\eta_n d_n$ 导出普适标度**：$\langle\ln|\eta_n|\rangle<0$ 等价于横向 LE 判据，随机游走类比给 $P(T)\sim T^{-3/2}e^{-T/T_s}$ 与 $T_s\sim(\epsilon_c-\epsilon)^{-2}$；这套"从乘性随机过程到幂律+指数截断"的推导，可作为知识库间歇性/爆发事件统计（如 paper_170 的预报误差崩塌起点、paper_049 时空间歇性）的分析模板。
6. **$N>1$ 横向投影等价化技巧**（式 22）：用随机 $N$ 维单位向量 $\hat{\mathbf e}$ 与正交于对角的 $[a_1,\dots,a_L]$ 构造 $\hat{\mathbf v}$，把块循环矩阵的横向拉伸压缩为标量 $y_n$，从而把一维普适理论移植到高维局部映射——对高维忆阻/HNN 耦合网络的同步稳定性分析有直接方法价值。

---

## 八、与知识库已有论文的关联（落到具体编号）

- **paper_182**（Khellat/Ghaderi/Vasegh *CSF* 44:934-939, 2011，GNCML + Marotto 定理证 Li–Yorke 混沌 + 渐近同步）：**本篇即其 ref[8]**，也是 12-29 日志按主题闭环提的队首。两篇构成最直接的上下游：① 模型上，本篇式 (1) 全局平均场求和含自身（$\mathbf J$ 特征值 $(1-\epsilon)$），paper_182 式 (2) 排除自身（$A=1-\epsilon-\epsilon/L$、$L+1$ 格点）；② 判据上，本篇用**横向 LE 谱**给同步混沌稳定域与 blowout 临界 $\epsilon_c$，paper_182 用**误差线性化**给渐近同步充分条件 $\mu|A|<1$；③ 缺口互补——12-29 精读发现 paper_182 定理 2/3 解析条件互斥、"同步混沌（时间混沌）"仅由仿真界定，本篇恰好提供该区域失稳边界与失稳后 on-off 间歇的严格/半严格刻画；④ 两者引言都强调"严格数学验证优于数值仿真"（paper_182 引 [5] 有限精度假象），与有限精度主线呼应。
- **paper_049**（Kaneko 1985 耦合映射格子时空间歇性，CML 奠基）：CML/间歇性谱系源头，本文引言 [1]（Kaneko *CHAOS* 2, 279 (1992)）与 [9] 同谱系；本篇把 Kaneko 的"时空间歇性"推进为"同步混沌失稳的 on-off 间歇性"并给出临界条件。
- **paper_008 / paper_010**（CML 图像加密谱系，含 GNCML 演进脉络节点）：其技术演进脉络把 GNCML 与耦合拓扑改进列为节点，本篇的循环矩阵谱方法可解释该谱系中"全耦合 vs 非局部耦合"的同步能力差异；paper_024/037/147/153/156 的时空混沌格点加密属同一 CML 应用族。
- **同步 / 保密通信控制族**：paper_164（脉冲 CNN 全局指数同步）、**paper_172**（执行器非线性有限/固定时间同步）、**paper_174**（网格多涡卷 Chua 预设时间同步）、**paper_180**（郑俊博士论文，本地脉冲同步定理 5.1 上界 0.1494）、**paper_181**（AMC 2021，定理 3 脉冲间隔上界 0.1494）——本篇 $\epsilon_c=1-e^{-\lambda_1}$ 是"渐近同步的最简解析参数条件"，与上述 LKF/自适应/脉冲/有限时间控制构成"耦合强度 vs 控制器增益"的对照；本篇 $L_m$ 尺度效应是这些论文普遍缺失的维度。
- **严格混沌性判定主线**：paper_181（符号动力学拓扑共轭证 Devaney + Li–Yorke）、paper_180（广义符号动力学定理 4.1–4.5）、paper_178（2005 PWLCM 退化奠基，onto 闭式）、paper_179（周期三定理同结构一维多项式）、paper_087（Li & Yorke 1975）——本篇不证明混沌存在性（假定局部映射已混沌），而是**以 LE 为输入做同步稳定性分析**，属方法论互补而非竞争。
- **有限精度 / 数值可靠性主线**：paper_170（预报误差 Lyapunov 估计崩塌）、paper_175（功能图诊断 + QCG）、paper_177（PCLA 连通子图）、paper_178（2005 定量指标）——本篇 $\lambda_1=0.5490$、$h_1=0.4207$ 未给计算口径、$\tau$ 未做敏感性、Fig.3–6 无误差棒，正落在该主线反复指出的"数值结论缺口径/显著性"缺口；反过来，本篇"$\lambda_1$ 越大约需越强耦合"的解析关系可作为 paper_170/175 退化诊断的下游判据。
- **本文参考文献中的可延伸节点**：ref[2] Ott & Sommerer *Phys. Lett. A* 188, 39 (1994)（blowout 分岔术语来源）；ref[3] Pikovsky 1984 / Fujisaka & Yamada 1985 / Platt 等 1993–94（on-off 间歇早期工作）；ref[4] Fujisaka 等 *Prog. Theor. Phys.* 76, 1198 (1986)（功率谱三段标度）；ref[5] Yu/Ott/Chen *PRL* 65, 2935 (1990)（平均爆发幅度线性律）；ref[7] M. Ding & W. Yang *PRE* 52, 207 (1995)（本文作者前作，随机游走类比）；ref[9] M. Ding & L.T. Wille *PRE* 48, 1605 (1993)、W. Yang/E.J. Ding/M. Ding *PRL* 76, 1808 (1996)；ref[10] Amritkar 等 *PRA* 44, R3407 (1991)（CML 同步周期轨道稳定性）；ref[8] riddled basins 文献群（Ott/Sommerer/Alexander/Yorke 等 1993–95）。

---

## 九、精读与核读备注（含可复现性核算）

- **获取与核读链路**：坚果云 `pubDIRLink` 直链下载 178,621 字节（SHA-256 `87767554…`）与目录 size 一致；`pdftotext -layout` 得 577 行，APS 1997 老式 dvips/Distiller 双栏下符号严重错位（$\epsilon$ 提取为 `e`、减号为 `2`、`=` 为 `5`、`(` 为 `~`、求和限与分式散落），故式 (1)–(27)、$\mathbf J$/$\mathbf K$ 矩阵、Fig.1–6 图注与全部散见数值经 `pdftoppm` **170dpi 渲染 p1–p8 图像核读重建**（渲染时有 `No display font for 'Symbol'/'ArialUnicode'` 警告，但公式/图线清晰可读）。**0 张数值表格**，§五所有数值均出自正文或图注核读。
- **核算 ①（式 10 全局耦合临界）**：$\lambda_1=0.5490\Rightarrow\epsilon_c=1-e^{-0.5490}=0.422473$（论文 0.4225）；Fig.1 三值横向 LE：$\epsilon=0.43\to-0.013119$（同步）、$0.41\to+0.021367$（间歇）、$0.385\to+0.062867$（异步），与图注定性完全一致。
- **核算 ②（式 18 Hénon 临界）**：$h_1=0.4207\Rightarrow\epsilon_c=1-e^{-0.4207}=0.343413$（论文 0.3434）；$\epsilon=0.34$ 与 $0.338$ 的横向 LE 分别 $+0.005185$ 与 $+0.008210$，均"略小于 $\epsilon_c$"但爆发强度差约 1.6 倍 ⇒ **Fig.2 图注/正文参数矛盾的实质影响**。
- **核算 ③（式 7 循环矩阵谱）**：$\mathbf J$ 对角 $1-(L-1)\epsilon/L$、非对角 $\epsilon/L$ ⇒ $\mathbf J\mathbf v_1=\mathbf v_1$（特征值 1），对 $\sum a_i=0$ 有 $(\mathbf J\mathbf a)_i=(1-\epsilon)a_i$ ⇒ $(L-1)$ 重 $(1-\epsilon)$；$L=100,\epsilon=0.43/0.41$ 时 $\mathbf J$ 谱为 $\{1,\ 0.57^{(99)}\}/\{1,\ 0.59^{(99)}\}$，横向 LE 与 $\lambda_1+\ln(1-\epsilon)$ 自洽。
- **核算 ④（式 21 与 LE 判据等价）**：$\langle\ln|\eta_n|\rangle=\lambda_1+\ln(1-\epsilon)$，令其为 0 得 $\epsilon_c=1-e^{-\lambda_1}=0.422473$，与式 (10) 完全一致 ⇒ III 节"数学起源"论证内部自洽。
- **核算 ⑤（式 27 与 $L_m=6$）**：$\lambda_1=\ln2\Rightarrow e^{-\lambda_1}=0.5,\ \cos^{-1}(0.5)=\pi/3$，解析 $L_m=2\pi/(\pi/3)=\mathbf 6$（**浮点计算给 $5.999999999999999$，直接 `int()` 会误得 5，须按解析值取整**）；等价验证：$\epsilon=1$ 时 $L=5\to\lambda_2=-0.481212$（稳定）、$L=6\to\lambda_2=0$（恰临界）、$L=7\to+0.220724$、$L=8\to+0.346574$（不稳定），与"超过 6 个即无稳定同步混沌"一致。
- **核算 ⑥（$\lambda_L$ 谱排序疑点）**：$\mathbf K$ 精确特征值为 $1-\epsilon+\epsilon\cos(2\pi(m-1)/L)$；$L$ 奇时最小值出现在 $m-1=(L-1)/2$，角度 $\pi-\pi/L$，$\cos(\pi-\pi/L)=-\cos(\pi/L)$ ⇒ 最小参数 $1-\epsilon-\epsilon\cos(\pi/L)$，而非文中的 $1-\epsilon-\epsilon\cos(2\pi/L)$。$L=7,\epsilon=1$：文中 $-0.623490$ vs 精确 $-0.900969$；$L=9$：$-0.766044$ vs $-0.939693$。且 $\epsilon>0.5$ 时两式参数皆为负、$\ln$ 未取绝对值（与式 (13)/(16) 的 $|\cdot|$ 定义不一致）。**该疑点不影响 $\lambda_2$ 主导的稳定性结论、式 (27) 与 $L_m=6$**，已标注入 §六.3。
- **核算 ⑦（Fig.4 标度）**：图上端点 $(-2.40,\,4.00)\to(-1.80,\,2.85)$ 给斜率 $-1.917$，与 $T_s\sim(\epsilon_c-\epsilon)^{-2}$ 的理论 $-2$ 在图上读点误差内一致；$\epsilon_1=0.415$、$\epsilon_2=0.4075$ 距 $\epsilon_c=0.4225$ 分别 $0.0075$ 与 $0.0150$（恰 2 倍），按 $(\epsilon_c-\epsilon)^{-2}$ 应有 $T_s$ 比 $0.25$，与 Fig.3(a) 中三角形（$\epsilon_2$）更早出现指数截断一致。
