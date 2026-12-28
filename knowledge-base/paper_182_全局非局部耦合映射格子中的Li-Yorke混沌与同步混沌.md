# Paper 182：全局非局部耦合映射格子中的 Li–Yorke 混沌与同步混沌

## 一、题录

| 项目 | 内容 |
|---|---|
| **中文标题** | 全局非局部耦合映射格子中的 Li–Yorke 混沌与同步混沌 |
| **英文标题** | Li–Yorke chaos and synchronous chaos in a globally nonlocal coupled map lattice |
| **作者** | **Farhad Khellat（通讯）**、Akashe Ghaderi、Nastaran Vasegh；E-mail：f-khellat@sbu.ac.ir；Tel. +98 21 2990 2922 / Fax +98 21 22431652 |
| **单位** | a. 沙希德·贝赫什提大学 数学科学学院（Faculty of Mathematics Science, Shahid Beheshti University, Tehran, Iran）；b. 伊斯兰阿扎德大学 科学与研究分部 电气工程系（Department of Electrical Engineering, Science and Research Branch, Islamic Azad University, Tehran, Iran） |
| **期刊/DOI** | *Chaos, Solitons & Fractals* **44 (2011) 934–939**；DOI **10.1016/j.chaos.2011.07.015**；© 2011 Elsevier Ltd. |
| **文献类型** | 期刊论文（Research Paper）；收稿 2011-01-07、录用 2011-07-17、在线 2011-09-13 |
| **篇幅** | **6 个 PDF 页**（双栏 Elsevier 版式，544.252×742.677 pt，Acrobat Distiller 8.1.0, 2011-10-10）；5 节（1 引言 / 2 预备 / 3 Li–Yorke 混沌 / 4 同步行为 / 5 结论）；**3 定理、2 引理、2 定义**；**0 数值表格、5 幅图**（Fig.1–5）；参考文献 **17 条** |
| **基金/项目** | **无基金信息**；Acknowledgment 仅感谢审稿人"valuable comments and suggestions which greatly improved the paper" |
| **关键词** | CML（耦合映射格子）；Li–Yorke chaos；Synchronous chaos |
| **入库来源与日期** | 坚果云 01-文献库公开分享（hash=`DW3I3mwQ6Jf5DRj59KEGIAA`），文件 `2011-Eng-Khellat-全局非局部耦合映射格子中的Li-Yorke混沌与同步混沌.pdf`，**918,482 字节 / 6 页**，北京时间 mtime **2023-11-17 16:26**；**2026-12-29** 按 `updates/2026-12-28.md`「四、下一日顺延队列」唯一队首出队精读（当日坚果云零新上传，连续十一日）。经 `pubDIRLink` 重下载 918,482 字节（SHA-256 `393da1886d9898c7f2cd04999745739443681e978369d558d9ea705ee003e91d`）与目录 size 完全一致；PDF 元数据 Title=`Li–Yorke chaos and synchronous chaos in a globally nonlocal coupled map lattice`、Subject=*Chaos, Solitons and Fractals* 44 (2011) 934-939, doi:10.1016/j.chaos.2011.07.015、Author=Farhad Khellat，与题录逐项吻合 |
| **判重结论** | **通过**。英文/中文题名、DOI `10.1016/j.chaos.2011.07.015`、作者组合 Khellat / Ghaderi / Vasegh 均未出现在任何 `paper_*.md` 精读题录；仅在 **paper_008 第 273 行「7.3 技术演进脉络」** 以 `└── GNCML (Khellat, 2011) — 全局非局部耦合` 作为 CML 谱系演进节点提及一次、**paper_010 第 33 行** 背景以 "局部耦合改进：GNCML（全局非局部）" 提及一次，均为引用/背景而非精读题录（沿用 12-28 队列出队前的核验结论）；`paper_087`/`paper_179`/`paper_180`/`paper_181` 命中的 "Li–Yorke" 均为定理/定义层面的通用术语，非本文题录。池内含 `Khellat`/`Li-Yorke`/`全局非局部耦合` 的 relPath **唯一**（1 篇），`jg_pool.json` 全池比对无中英文译名重复对应已读条目 |
| **层级口径** | 本篇属**池内直读存量**，非新增下载推荐；系 paper_008（Ye Tao 等 JISA 2020）CML 技术演进脉络中 GNCML 节点的原始文献，也是 **paper_008 ref 谱系与 paper_010 背景共引的耦合映射格子理论源头**。与 12-28 精读的 paper_181「符号动力学拓扑共轭严格证明 Devaney + Li–Yorke + 本地/互耦合同步」构成"严格混沌性判定 + 同步"方法论闭环（本篇用 Marotto 定理而非拓扑共轭），理论向、非图像加密，契合用户偏好 |

---

## 二、研究动机与核心贡献

**动机链**：① 格点动力系统（lattice dynamical systems）因时间/空间自由度相互作用，是研究时空复杂性的标准模型；流体与等离子体中的孤子传播、行波、湍流等现象都能在格点模型中复现，且仍保留复杂自然现象的部分特征 [1,2]；② 最广泛研究的一类空间扩展系统是**耦合映射格子（CML）**——空间与时间均离散、状态变量连续，由局部动力学单元 + 给定耦合方式构成；建模一般包含一组方程（耦合或非耦合）、有限个变量、全局或局部耦合方案，而**非局部耦合（nonlocal couplings）与多种实际情形相关**；③ CML 是具备时空混沌最本质特征的简单模型，在分岔与混沌领域被广泛研究，但**数值方法是主要工具 [3–5]，且"计算机仿真中有限精度会提供一些假象（artifacts）"[5]，因此数学上严格验证混沌总是更可取**；④ 全局耦合映射格子（GCML）是元素与所有其他元素相互作用的离散时间动力系统 [5,6]；作者指出**各类非局部模型与全局模型之间存在空白（gap）**，需一个桥接模型；⑤ 同步行为方面已有大量 CML/GCML 工作（N 维映射格子同步混沌稳定性 [7–9]、两个 logistic 映射耦合系统的结构稳定同步混沌 [10]），但缺少对非局部全局耦合模型的严格验证。

**核心贡献（四项）**：
1. 提出**全局非局部耦合映射格子（GNCML）**——用"均匀全耦合 + 排除自身"的耦合结构填补非局部模型与全局模型之间的空白（作者结论自述 "a bridge between nonlocal and global one"）；
2. 基于 **Marotto 定理**（snap-back repeller）给出 GNCML 存在 **Li–Yorke 混沌的严格证明**（定理 2），并给出解析充分条件 $|(2-\mu)(1-\epsilon-\epsilon/L)|>1,\ \mu\in(a,4]$；
3. 给出**同步行为的严格证明**（定理 3），条件 $\mu|1-\epsilon-\epsilon/L|<1$，并指出同步速率受格点数影响；
4. 用仿真给出**比解析充分条件更宽的混沌区与同步区**（Fig.5 参数平面五类区域），并展示时空混沌、同步混沌（时间混沌）以及不动点、2-cycle、$2^2$-cycle 等同步行为。

---

## 三、系统方程与模型构造

### 3.1 GNCML 模型（2.3 节，式 2）

$$x^j_{k+1}=(1-\epsilon)f(x^j_k)+\frac{\epsilon}{L}\sum_{\substack{i=1\\ i\ne j}}^{L+1} f(x^i_k),\qquad f(x)=\mu x(1-x) \tag{2}$$

- $x^j_k$ 为第 $j$ 个格点（site）在时刻 $k$ 的状态变量，$j=1,\dots,L+1$（**$L+1$ 为格点数**），$k=0,1,2,\dots$；
- $\epsilon\in(0,1)$ 为**耦合强度**，$\mu\in(0,4]$ 为 **logistic 映射参数**；作者称 "Every equation in GNCML is convex"；
- **退化/等价关系**：$L=1$（两格点）即文献 [10] 研究过的单向耦合 logistic 格子；$L=2^m$ 且加周期边界条件 $x^j_k=x^{j+L+1}_k\ (\forall k=1,2,\dots;\ j\in\mathbb Z)$ 时，可视为 [16] 的**非局部耦合映射格子**；
- 记号：$[a,a,\dots,a]^T\in\mathbb R^{L+1}$ 记作 $a\mathbf 1$，其中 $\mathbf 1=[1,1,\dots,1]^T\in\mathbb R^{L+1}$。

### 3.2 预备工具（2.1–2.2 节）

- **定义 1（$\delta$-scrambled set / Li–Yorke 混沌）**：度量空间 $(X,d)$ 上映射 $f$，集合 $S$（至少两点）满足 $\forall x\ne y\in S$：$\liminf_{n\to\infty} d(f^n(x),f^n(y))=0$ 且 $\limsup_{n\to\infty} d(f^n(x),f^n(y))>0\ (\ge\delta)$；存在不可数 scrambled set 即称 $f$ 在 Li–Yorke 意义下混沌。
- **定义 2**：(i) **扩张不动点 / 排斥子**（expanding fixed point / repeller）：$f(x^*)=x^*$ 且 $d(f(x),f(y))\ge\lambda d(x,y),\ \lambda>1,\ \forall x,y\in\bar B_r(x^*)$；(ii) **snap-back repeller**：$x^*$ 为扩张不动点，且存在 $x_0\in B_r(x^*)$、$x_0\ne x^*$、某正整数 $m\ge2$ 使 $f^m(x_0)=x^*$。
- **引理 1（循环矩阵特征值）**：循环矩阵 $C$ 的第 $j$ 个特征值 $\beta_j=c_1+c_2 t+\cdots+c_N t^{N-1}$，其中 $t=e^{\frac{2\pi j}{N} i}$，$i=\sqrt{-1}$，$j=1,2,\dots,N$。
- **引理 2**：$\det A=\prod_{j=1}^{N}\beta_j$。
- **定理 1（Marotto 定理）**：$n$ 维离散系统 $x_{k+1}=F(x_k)$（式 1），$F:\mathbb R^n\to\mathbb R^n$ 有不动点 $x^*=F(x^*)$；若 (1) $F$ 在 $x^*$ 邻域连续可微且 $DF(x^*)$ **全部特征值模大于 1**（⇒ 存在 $r>0$ 与范数使 $F$ 在 $\bar B_r(x^*)$ 扩张，$\|DF(x)\|>1$）；(2) $x^*$ 是 $F$ 的 **snap-back repeller**（$F^m(x_0)=x^*$、$x_0\in B_r(x^*)$、$F$ 在 $x_0,\dots,x_{m-1}$ 邻域连续可微且 $\det[DF(x_{j-1})]\ne0$）；则系统 (1) 在 Li–Yorke 意义下混沌。Euclidean 范数：矩阵 $\|A\|=\sqrt{\sum_{i=1}^{m}\sum_{j=1}^{n}|a_{ij}|^2}$。定义与定理源自 [11]（Shi & Chen, *Sci China Ser A* 2005）与 [14]（Marotto 1978），[13] 即 Li & Yorke "Period three implies chaos"（＝**paper_087**）。

### 3.3 向量化与 Jacobi 结构（3 节式 3–5）

- $x_k=[x^1_k,\dots,x^{L+1}_k]$，式 (2) 写成 $(L+1)$ 维映射 $x_{k+1}=F(x_k)$（式 3）；$F$ 在 $\bar B_r(x^*)$ 连续可微。
- 取 $x^*=p_\mu\mathbf 1\in\mathbb R^{L+1}$，$\mu>1$，$p_\mu=1-\frac{1}{\mu}$，为 GNCML(3) 的不动点。
- $F$ 在 $x_k$ 的 Jacobi 矩阵（式 4）：对角元 $(1-\epsilon)f'(x^j_k)$、非对角元 $\frac{\epsilon}{L}f'(x^i_k)$；$f'(x)=\mu(1-2x)$，$f'(p_\mu)=2-\mu$ ⇒ $DF(x^*)=(2-\mu)C$，其中 $C$ 为循环矩阵（式 5）：对角 $(1-\epsilon)$、非对角 $\epsilon/L$。
- 引理 1 给出 $C$ 特征值 $\beta_j=1-\epsilon+\frac{\epsilon}{L}\sum_{l=1}^{L}t^l$，$t=e^{\frac{2\pi j}{L+1}i}$；化简得 $\beta_j=1-\epsilon-\frac{\epsilon}{L}\ (j=1,2,\dots,L)$，$\beta_{L+1}=1$。故 $DF(x^*)$ 特征值模 $|\lambda_j|=|2-\mu|\ |1-\epsilon-\frac{\epsilon}{L}|\ (j\ne L+1)$，$|\lambda_{L+1}|=|2-\mu|$。
- 若 $\mu>3$ 且 $|2-\mu|\ |1-\epsilon-\frac{\epsilon}{L}|>1$，则全部特征值模大于 1，$x^*$ 为扩张不动点；Fig.5 以 `//`（红）在 $(\epsilon,\mu)$ 平面（$L=49$）画出此区域。
- $\|DF(x)\|=\sqrt{\mu^2\left[(1-\epsilon)^2+L\left(\frac{\epsilon}{L}\right)^2\right]\sum_{j=1}^{L+1}(1-2x^j_k)^2}=\sqrt{\mu^2\left[(1-\epsilon)^2+\frac{\epsilon^2}{L}\right]\sum_j(1-2x^j_k)^2}$。

---

## 四、核心方法

### 4.1 定理 2（Li–Yorke 混沌严格证明，3 节）

> **定理 2**：GNCML (2) 在 Li–Yorke 意义下混沌，只要 $|(2-\mu)(1-\epsilon-\frac{\epsilon}{L})|>1,\ \mu\in(a,4]$，其中
> $a=\frac{1}{3}\left[2(c+4)+\sqrt{c^2+8c+4}\right]$，$c=\left((L+1)\left[(1-\epsilon)^2+\frac{\epsilon^2}{L}\right]\right)^{-1/2}<4-2\sqrt{3}$（式 6）。
> 证明思路沿用 [17]（Li P/Li Z/Halang/Chen, *CSF* 2007, 33:335-41）定理 2 的部分想法。

**证明链（逐步核读）**：
1. 令最大开扩张球 $B_r(x^*)$ 的界记为 $\rho\mathbf 1$，$\rho$ 满足 $d\mu|1-2\rho|>1$，$d^2=(L+1)\left[(1-\epsilon)^2+\frac{\epsilon^2}{L}\right]$ ⇒ $\rho<\frac{1}{2}\left(1-\frac{c}{\mu}\right)=\rho_1$ 或 $\rho>\frac{1}{2}\left(1+\frac{c}{\mu}\right)=\rho_2$，其中 $c=\frac{1}{d}$；由 $\epsilon\in(0,1)$ 得 $\frac{1}{\sqrt{L+1}}<c\le1$；对 $\mu\in(3,4]$ 有 $0<\rho_1<\rho_2<p_\mu<1$，取 $\rho=\rho_2$；由 $p_\mu-\rho<1-p_\mu$ 取 $r=p_\mu-\rho=\frac{1}{2}-\frac{1}{\mu}\left(1+\frac{c}{2}\right)>0$，满足定理 1 条件 (1)。
2. 若 $x=x\mathbf 1\in B_r(x^*)$，则 $|x-p_\mu|<r$，即 $r_1<x<r_2$，其中 $r_1=\rho$、$r_2=2p_\mu-\rho$。
3. 令 $y=y\mathbf 1$ 为 $F(x)=x^*$ 的解：$\mu y(1-y)=p_\mu$ 给出两解 $p_\mu$ 与 $\frac{1}{\mu}$；取 $y=\frac{1}{\mu}$，因 $y<r_1$ 故 $y\notin B_r(x^*)$；由 (4) 得 $DF(y)=\mu(1-2y)C$，引理 2 给出 $\det[DF(y)]=(\mu-2)^{L+1}\left(1-\epsilon-\frac{\epsilon}{L}\right)^{L}\ne0$。
4. 令 $z=z\mathbf 1$ 为 $F(x)=y$ 的解：$\mu z(1-z)=y$ 给出 $z_{1,2}=\frac{1}{2}\left(1\pm\frac{\sqrt{\mu^2-4}}{\mu}\right)$；取 $z=z_2=\frac{1}{2}\left(1+\frac{\sqrt{\mu^2-4}}{\mu}\right)$（Fig.1 说明取根理由），则 $z-r_1=z-\rho=\frac{1}{2\mu}\left(\sqrt{\mu^2-4}-c\right)>0$（$\mu>3,\ c\in(0,1]$）；而 $z-r_2=\frac{\sqrt{\mu^2-4}+4+c}{2\mu}<0$ 要求 $c<4-2\sqrt3$，此时 $\mu\in(a,4]$ 且 $3<a<4$ 由式 (6) 给出。
5. 于是 $F(z)=y$、$z\in B_r(x^*)$，且 $\det[DF(z)]=\left(\mu(1-2z)\right)^{L+1}\left(1-\epsilon-\frac{\epsilon}{L}\right)^L=(-1)^{L+1}\left(\sqrt{\mu^2-4}\right)^{L+1}\left(1-\epsilon-\frac{\epsilon}{L}\right)^L\ne0$。
6. 取 $x_0=z,\ x_1=y$；在 $|(2-\mu)(1-\epsilon-\frac{\epsilon}{L})|>1$、$\mu\in(a,4]$、$\frac{1}{\sqrt{L+1}}<c<4-2\sqrt3$ 下，$F(x_{i-1})=x_i$、$\det DF(x_{i-1})\ne0\ (i=1,2)$，满足定理 1 条件 (2) ⇒ **Li–Yorke 混沌**。

### 4.2 定理 3（同步行为严格证明，4 节）

> **定理 3**：当 $\mu\left|1-\epsilon-\frac{\epsilon}{L}\right|<1,\ \mu\in(0,4]$ 时，GNCML (2) 中任意两个状态变量 $x^i_k$ 与 $x^j_k\ (i\ne j;\ i,j=1,\dots,L+1)$ 当 $k\to\infty$ 时彼此同步。

**证明链**：令 $S=\sum_{j=1}^{L+1}f(x^j_k)$，把 (2) 改写为 $x^i_{k+1}=(1-\epsilon)f(x^i_k)+\frac{\epsilon}{L}\left(S-f(x^i_k)\right)$（式 7）；令误差 $e^k_{ij}=x^i_k-x^j_k$，则 $e^{k+1}_{ij}=\left(1-\epsilon-\frac{\epsilon}{L}\right)\left[f(x^i_k)-f(x^j_k)\right]$（式 8），代入 logistic 得 $e^{k+1}_{ij}=\mu\left(1-\epsilon-\frac{\epsilon}{L}\right)e^k_{ij}\left[1-(x^i_k+x^j_k)\right]$（式 9）；令 $c^k_{ij}=\mu\left(1-\epsilon-\frac{\epsilon}{L}\right)\left[1-(x^i_k+x^j_k)\right]$，得线性时变离散系统 $e^{k+1}_{ij}=c^k_{ij}e^k_{ij}$（式 10）；因 $\left|1-(x^i_k+x^j_k)\right|\le1$，当 $\mu\left|1-\epsilon-\frac{\epsilon}{L}\right|<1$ 时 (10) 渐近稳定，$e^k_{ij}\to0$ ⇒ 同步。

### 4.3 参数平面分区呈现（Fig.5）

在 $(\epsilon,\mu)$ 平面（50 格点即 $L=49$，$\epsilon\in[0,1],\ \mu\in[2.8,4]$）叠加五类区域：`//`（红）＝$|(2-\mu)(1-\epsilon-\frac{\epsilon}{L})|>1$；灰＝$\mu\in(a,4]$（$a$ 见式 6）；两者交集的**阴影灰＝定理 2 充分条件**（存在不变集使系统 Li–Yorke 混沌）；虚线以上＝由**最大 Lyapunov 指数正性**确定的更宽混沌区；`\\`（绿）＝$\mu|1-\epsilon-\frac{\epsilon}{L}|<1$（定理 3 条件）；绿区起始至实线（蓝）曲线＝仿真得到的更宽同步区；实线（蓝）曲线以上、虚线以下＝**同步混沌（时间混沌）**。

---

## 五、动力学与实验指标（逐项）

> **全文 0 数值表格**；5 幅图（Fig.1–5）与关键公式、定理陈述、图注经 `pdftoppm` 170dpi 渲染 PDF p2–p5 图像核读（Elsevier 双栏 `pdftotext -layout` 得 477 行，但 Greek 字母 $\epsilon/\mu$、上下标、求和限严重错位，$\epsilon$ 多被提取为空、$\mu$ 被误作 `l`，式 (6) 与定理 2/3 条件依图像核读重建）。以下为全文可考的精确参数与条件，曲线/色码读数标注近似、不作精确表格值使用。

| 指标 | 精确值与出处 | 说明 |
|---|---|---|
| **混沌解析条件（定理 2）** | $\|(2-\mu)(1-\epsilon-\epsilon/L)\|>1$；$\mu\in(a,4]$；$a=\frac13[2(c+4)+\sqrt{c^2+8c+4}]$；$c=((L+1)[(1-\epsilon)^2+\epsilon^2/L])^{-1/2}$；$\frac{1}{\sqrt{L+1}}<c<4-2\sqrt3\approx0.535898$；$3<a<4$ | 充分条件，非充要；$a$ 随 $c$ 增大，边界 $c\to4-2\sqrt3$ 时 **$a\to4.0$**（核算），$\mu\in(a,4]$ 收缩为空 |
| **同步解析条件（定理 3）** | $\mu\|1-\epsilon-\epsilon/L\|<1$，$\mu\in(0,4]$ | 充分条件；同步速率受格点数影响 |
| **Jacobi 谱（闭式）** | $\beta_{L+1}=1$；$\beta_j=1-\epsilon-\epsilon/L\ (j=1..L)$；$DF(x^*)=(2-\mu)C$；$\|\lambda_{L+1}\|=\|2-\mu\|$，$\|\lambda_j\|=\|2-\mu\|\|1-\epsilon-\epsilon/L\|$；$\|DF(x)\|=\sqrt{\mu^2[(1-\epsilon)^2+\epsilon^2/L]\sum_j(1-2x^j_k)^2}$ | 循环矩阵解析谱，**无数值 LE 表** |
| **行列式（闭式）** | $\det[DF(y)]=(\mu-2)^{L+1}(1-\epsilon-\epsilon/L)^L$；$\det[DF(z)]=(-1)^{L+1}(\sqrt{\mu^2-4})^{L+1}(1-\epsilon-\epsilon/L)^L$ | 用于 Marotto 条件 (2) 的非奇异性 |
| **snap-back 构造点（闭式）** | $p_\mu=1-1/\mu$；$y=1/\mu$；$z=\frac12(1+\sqrt{\mu^2-4}/\mu)$；$\rho_2=\frac12(1+c/\mu)$；$r=\frac12-\frac1\mu(1+\frac c2)$；$r_1=\rho,\ r_2=2p_\mu-\rho$ | Fig.1 图示证明中各值选取 |
| **Fig.2 时空混沌** | $\epsilon=0.1,\ \mu=3.9,\ L=49$（50 sites），$k=0,1,\dots,100$，$x^i_k\in[0,1]$ | 空间-时间密度图灰度色码 0–0.9；作者称满足定理 2 假设（核算见 §九） |
| **Fig.3 时间（同步）混沌** | $\epsilon=0.4,\ \mu=3.8,\ L=49,\ k=0,\dots,100$ | 图注 "Temporal chaos"，正文称 "a synchronous chaos … with only temporal chaos"；系统亦为 Li–Yorke 混沌 |
| **Fig.4 同步分岔** | $\epsilon=0.7$，第 15 与第 40 格点，$x$ 随 $\mu\in[2.7,3.5]$ 分岔图 | 展示同步的不动点、2-cycle、$2^2$-cycle；两格点图完全一致（同步） |
| **Fig.5 参数平面** | $L=49$（50 sites），$\epsilon\in[0,1]$，$\mu\in[2.8,4]$ | 五类区域（见 §4.3）；混沌更宽区由最大 Lyapunov 指数正性定、同步更宽区由仿真定 |
| **同步速率的格点数例** | $\epsilon=0.1,\ \mu=3.75$：$L=5$ 有同步行为，$L=100$ 或更多则无 | 作者定性陈述；核算见 §九，与定理 3 充分条件量级脱节 |
| **渐近行为定性** | $\epsilon\to0^+$ 时空混沌；$\epsilon\to1^-$ 同步行为（特别是混沌） | 正文定性结论，无临界值/收敛速率数值 |
| **LE / $D_{KY}$ / 关联维** | **缺**（仅 Fig.5 用"最大 Lyapunov 指数正性"画虚线边界，无任何 LE 数值、无 $D_{KY}$、无关联维、无谱表） | 纯解析 + 定性仿真论文 |
| **NPE / PE / SE / $C_0$ 复杂度** | **全缺** | 未做复杂度度量 |
| **NIST / TestU01 / DIEHARD** | **全缺** | 无 PRNG/随机性评测 |
| **NPCR / UACI / 信息熵 / 密钥空间** | **全缺**（不适用） | 无加密应用 |
| **鲁棒性 / 耗时 / 硬件 / 平台 / 统计显著性** | **全缺** | 无噪声/参数扫描统计、无运行时间、无电路/FPGA/DSP、无显著性检验 |

---

## 六、不足（逐条，指出评测缺口）

1. **零数值表格、全部结论靠曲线/色码定性**：5 幅图无一处给出可复现的数值表；LE 仅以"最大 Lyapunov 指数正性"画虚线边界却无 LE 数值/谱/$D_{KY}$/关联维；同步误差 $e^k_{ij}\to0$ 无收敛速率、无整定时间、无阈值；分岔图仅 2 个格点、100 步内。
2. **定理 2 与定理 3 的解析条件互斥，同步混沌缺严格存在性支撑**：对 $\mu>3$ 记 $A=1-\epsilon-\epsilon/L$，定理 2 需 $|A|>1/(\mu-2)$，定理 3 需 $|A|<1/\mu$；因 $\mu>\mu-2$ 恒有 $1/(\mu-2)>1/\mu$，**两区间无交集**（核算 $\mu=3.9$：$|A|>0.5263$ 且 $|A|<0.2564$ 为空）。故 Fig.5 中"实线蓝曲线以上、虚线以下＝同步混沌"这一核心现象只能由仿真给出，两个解析定理都不覆盖；作者未讨论该 gap。
3. **充分条件保守且与仿真口径脱节**：Fig.3 参数 $\epsilon=0.4,\mu=3.8$ 下 $\mu|A|=2.2490>1$ 不满足定理 3、但 $|(2-\mu)A|=1.0653>1$ 勉强满足定理 2（且 $\mu\in(a,4]$、$c$ 条件均满足，核算 $a=3.6350,\ c=0.2346$）；§4 末格点数例 $\epsilon=0.1,\mu=3.75$ 下 $L=5$ 与 $L=100$ 的 $\mu|A|$ 分别为 3.3000 / 3.3713，均远大于 1，定理 3 条件全程不成立，"L=5 同步、L≥100 不同步"纯属仿真观察；作者自陈仿真给出"更宽区域"却未量化充分条件的保守度。
4. **"Every equation in GNCML is convex" 断言无论证**；$L=1$ 退化 [10]、$L=2^m$ 加周期边界等价 [16] 非局部 CML 均为定性类比，未给耦合半径/边界条件的定量对照；$c$ 的三重约束（$c<4-2\sqrt3$、$c\le1$、$1/\sqrt{L+1}<c$）与 $\epsilon,L$ 耦合，未给 $(\epsilon,L)$ 可行域显式表达，也未讨论 $a\to4$ 时 $\mu$ 区间退化为空的边界情形。
5. **模型面窄**：局部动力学仅 logistic 映射，无其它局部映射/高维局部系统；耦合拓扑仅"均匀全耦合减自身"一种；无噪声、时滞、时变耦合、非齐次耦合强度；未与 GCML/CML/OCML/MCML/MDCML 做复杂度、同步时间、混沌域宽度的定量横向对比（参考文献 [5,6,10,16] 仅作定性引述）。
6. **仿真设置单薄且未自检有限精度**：固定 $L=49$、$k\le100$、色码 0–0.9，随机初值/初值敏感性/遍历性统计、收敛判据、多次平均全无；**引言明确批评"数值方法因有限精度提供假象 [5]"，但自身仿真未做任何精度/步长/初值扰动自评**，与知识库退化主线（paper_170/175/177/178）形成方法论反差。
7. **符号复用与排版错乱**：$c$ 同时表示式 (6) 常数、引理 1 循环矩阵元素 $c_l$、式 (10) 系数 $c^k_{ij}$；$a$ 同时表示 $\mu$ 区间下界与向量分量记号；$\mu$ 在 `pdftotext` 中与 $l/i$ 混淆；Fig.3 图注 "Temporal chaos" 与正文 "synchronous chaos" 命名不一致；定理 2 条件在 p937 正文排版与式 (6) 的 $a$ 表达式在文本提取中均错位（本次已图像核读重建）。
8. **参考文献偏旧、无应用闭环**：17 条参考文献多为 1975–2009 年（最新为同期 [15] Gardini 等 *CSF* 2011, 44:433-49），无基金支持信息；无加密/保密通信/PRNG/硬件实现/时间序列预测等任何应用验证，与知识库近两年应用型论文形成"纯理论解析 vs 工程闭环"对照。

---

## 七、可借鉴之处

1. **Marotto 定理（snap-back repeller）作为高维离散系统 Li–Yorke 混沌的严格判定框架**：比"正 LE / 0-1 检验 / 分岔图"等数值判据严格，可迁移到知识库大量离散忆阻映射/耦合 HNN/时空混沌格点的混沌性证明（如 paper_157/160/162/163/166/168 的"LE 正即混沌"论证）。
2. **循环矩阵特征值闭式（引理 1/2）→ Jacobi 谱与行列式解析化**：把 $L+1$ 维耦合系统的 $DF(x^*)$ 化为 $(2-\mu)C$，直接给出 $|\lambda_j|$ 与 $\det DF$ 闭式，避免数值求谱；对"均匀全耦合"型网络（GCML/CML、全连接 HNN、同步控制误差系统）可复用。
3. **"解析充分条件 + 仿真更宽区域 + 参数平面分区图"三层呈现套路**（Fig.5 五类区域叠加：解析红/灰、LLE 虚线、仿真蓝曲线、绿同步区）：适合做混沌/同步共存域、退化/抗退化边界、同步—时空混沌转变的可视化模板，与 paper_174/178 的区域式论证同构。
4. **误差线性化式 (10) 导出同步充分条件**的简洁路线（$e^{k+1}=c^k e^k$，用 $|1-(x_i+x_j)|\le1$ 放缩），与知识库 LKF / 有限时间 / 固定时间 / 预设时间同步族（paper_164/172/174）及本地脉冲同步（paper_180/181）构成"渐近 vs 有限/固定/预设时间 vs 脉冲"的方法论对照。
5. **GNCML 作为 CML→GCML 非局部/全局桥接模型的构造**（式 2 均匀全耦合 + 排除自身），正填补 paper_008/010 技术演进脉络中 `GNCML (Khellat, 2011)` 节点的原始文献空白；其 $L=1$ 退化 [10]、$L=2^m$ 等价 [16] 的关系可用于统一梳理池内 CML 谱系文件。
6. **"同步速率受格点数影响"的尺度效应提示**：网络规模 $L$ 通过 $\epsilon/L$ 项进入 $A=1-\epsilon-\epsilon/L$，为大规模耦合网络的同步域设计提供解析入口（虽然本文未做定量）。

---

## 八、与知识库已有论文的关联（落到具体编号）

- **paper_008**（多重动态耦合映射格子时空混沌图像加密，Ye Tao 等 JISA 2020）：其「7.3 技术演进脉络」把 `GNCML (Khellat, 2011) — 全局非局部耦合` 列为 CML→OCML→GNCML→MCML→MDCML 谱系节点，**本文即该节点原始文献**；**paper_010**（非邻接动态耦合映射格子多人脸图像加密）背景列 "局部耦合改进：GNCML（全局非局部）"，同为该节点引述。
- **paper_087**（周期三意味着混沌，Li & Yorke 1975）：**本文 ref[13]**，定义 1 的 $\delta$-scrambled set 与定理 1（Marotto）一维判据的理论源头；本文 ref[11] Shi & Chen 2005 "Discrete chaos in Banach spaces" 给出定义 1/2 的一般化。
- **严格混沌性判定主线**：**paper_181**（AMC 2021 混合模型，定理 1/2 符号动力学拓扑共轭证 $(\bar X_p,\bar f_{d_p})\simeq(\Sigma(S),\sigma)$ ⇒ Devaney + Li–Yorke）、**paper_180**（郑俊博士论文，定理 3.1/3.2/3.3 用拓扑共轭证 Devaney + Li–Yorke）、**paper_178**（2005 PWLCM 退化奠基，onto 性质与闭式解析）与本篇用 Marotto 定理证 Li–Yorke 构成"严格证明"方法论对位；**paper_179**（王传福博士论文，周期三定理同结构一维多项式）同属"解析周期/混沌结构定理"族。
- **同步 / 保密通信控制族**：paper_164（脉冲 CNN 全局指数同步）、**paper_172**（执行器非线性有限/固定时间同步，同为定理 1–4 结构）、**paper_174**（网格多涡卷 Chua 预设时间同步，同样"定理 + 参数平面/误差曲线 + 缺 LE/密码学数值表"）、paper_165（抗退化扰动+图像加密）、**paper_181**（本地脉冲同步定理 3/4）——本篇定理 3 的 $e^{k+1}=c^k e^k$ 是渐近同步的最简解析形式，对照其 LKF/自适应/脉冲控制。
- **CML / 时空混沌谱系**：**paper_049**（Kaneko 1985 耦合映射格子时空间歇性，CML 奠基，本文引言 [1,2,5] 谱系）、paper_011（离散忆阻器耦合正弦图格）、paper_023（CML-PWLCM 图像加密）、**paper_024**（新型全混沌 CML 隐私图像加密）、paper_037（SAMCML 多医学图像 DNA 加密）、paper_147/153/156（时空模式/元胞自动机）；池内 `1997-Eng-Ding-耦合映射格子中同步混沌的稳定性与开关间歇性.pdf`＝**本文 ref[8]**（Ding M, Yang W, *Phys Rev E* 1997;56(4):4009-16），"同步混沌稳定性 + on-off 间歇性"与本篇定理 3 / 同步混沌直接上下游。
- **有限精度 / 数值可靠性主线**：paper_170（预报误差 Lyapunov 估计崩塌）、paper_175（功能图诊断 + QCG）、paper_177（PCLA 连通子图）、paper_178（2005 奠基）——本文引言"数值方法因有限精度提供假象，数学严格验证更可取 [5]"是这一主线的方法论宣言，但本篇自身未做精度自评（见 §六.6）。
- **本文参考文献中的可延伸节点**：ref[17] Li P/Li Z/Halang/Chen *CSF* 2007, 33:335-41 "Li–Yorke chaos in a spatiotemporal chaotic system"（定理 2 证明思路来源）；ref[10] He Guo-yi/He Guo-wei *CSF* 2005, 23:909-13（$L=1$ 退化模型）；ref[15] Gardini 等 *CSF* 2011, 44:433-49（同期同刊 snap-back repeller 专论）；ref[6] Herrera/Martin *CSF* 2009, 42:901-10（同步态与行波解析）；ref[7] Viana 等 *PRE* 2003, 68:067204（数值轨迹有效性，对位 paper_170）。

---

## 九、精读与核读备注（含可复现性核算）

- **获取与核读链路**：坚果云 `pubDIRLink` 直链下载 918,482 字节（SHA-256 `393da188…`）与目录 size 一致；`pdftotext -layout` 得 477 行 / 44,769 字符，因 Elsevier 双栏 + Greek 字母/上下标/求和限错位，$\epsilon$ 常被提取为空、$\mu$ 误作 `l`、$\sqrt{}$ 与分式散落；**0 张数值表格**，定理 1–3、式 (2)–(10)、式 (6) 的 $a/c$ 定义、Fig.1–5 与图注经 `pdftoppm` 170dpi 渲染 p2–p5 图像核读重建，p6 核读参考文献与致谢。
- **核算 ①（Fig.2 满足定理 2）**：$\epsilon=0.1,\mu=3.9,L=49$ ⇒ $A=1-\epsilon-\epsilon/L=0.897959$，$|(2-\mu)A|=1.706122>1$；$c=1/\sqrt{50[(0.9)^2+0.1^2/49]}=0.157115\in(1/\sqrt{50}=0.141421,\ 4-2\sqrt3=0.535898)$；$a=\frac13[2(c+4)+\sqrt{c^2+8c+4}]=3.537468$，$\mu=3.9\in(a,4]$ ⇒ **定理 2 四条件全部满足**，与作者"parameters satisfying the assumptions of Theorem 2"一致。
- **核算 ②（Fig.3 满足定理 2、不满足定理 3）**：$\epsilon=0.4,\mu=3.8,L=49$ ⇒ $A=0.591837$，$|(2-\mu)A|=1.065306>1$、$\mu|A|=2.248980>1$；$c=0.234641,\ a=3.634963$，$\mu\in(a,4]$ 与 $c$ 约束均满足 ⇒ 系统 Li–Yorke 混沌（与正文 "also chaotic in the sense of Li–Yorke with only temporal chaos" 一致），而**定理 3 同步条件不成立**，其"同步混沌"由仿真给出。
- **核算 ③（Fig.4 满足定理 3、不满足定理 2）**：取图上 $\mu=3.4$，$\epsilon=0.7,L=49$ ⇒ $A=0.285714$，$\mu|A|=0.971429<1$（定理 3 成立），$|(2-\mu)A|=0.4<1$、$\mu=3.4<a=3.894427$（定理 2 不成立）⇒ 与"同步的不动点/2-cycle/$2^2$-cycle"图注一致。
- **核算 ④（定理 2/3 解析条件互斥）**：$\mu\in(3,4]$ 时定理 2 主条件需 $|A|>1/(\mu-2)$，定理 3 需 $|A|<1/\mu$；因 $\mu>\mu-2>0$ ⇒ $1/(\mu-2)>1/\mu$，区间为空（$\mu=3.9$：$|A|>0.526316$ 且 $|A|<0.256410$）。**即"同步混沌（时间混沌）"区域不在任一解析定理的保证范围内**，Fig.5 蓝曲线/虚线之间纯由仿真界定；此为本次精读发现的理论—仿真 gap。
- **核算 ⑤（$a$ 的边界闭式）**：代入 $c=4-2\sqrt3=0.535898$，$\sqrt{c^2+8c+4}=4\sqrt3-4$（精确），$2(c+4)=16-4\sqrt3$ ⇒ $a=\frac13(16-4\sqrt3+4\sqrt3-4)=4.0$；即 $c$ 上界恰使 $\mu\in(a,4]$ 收缩为空，与 $3<a<4$ 自洽，但作者未讨论该临界退化。
- **核算 ⑥（§4 末格点数例与定理 3 脱节）**：$\epsilon=0.1,\mu=3.75$ 下 $L=5$ ⇒ $A=0.88,\ \mu|A|=3.30,\ c=0.453050,\ a=3.901418$（$\mu\notin(a,4]$）；$L=100$ ⇒ $A=0.899,\ \mu|A|=3.37125,\ c=0.110553,\ a=3.477981$（$\mu\in(a,4]$）。两者 $\mu|A|\approx3.3\gg1$，**定理 3 充分条件均不成立**；"L=5 有同步、L≥100 无同步"是仿真观察，且 $L$ 增大使 $|A|$ 略增、同步变难，与定理 3 对 $L$ 的弱依赖方向一致但量级完全脱节，佐证充分条件保守。
