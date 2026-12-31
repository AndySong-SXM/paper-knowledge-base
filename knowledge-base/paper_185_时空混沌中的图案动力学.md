# Paper 185：时空混沌中的图案动力学——图案选择、缺陷扩散与图案竞争间歇性

## 一、题录

| 项 | 内容 |
| --- | --- |
| **英文标题** | PATTERN DYNAMICS IN SPATIOTEMPORAL CHAOS — *Pattern Selection, Diffusion of Defect and Pattern Competition Intermittency* |
| **中文标题** | 时空混沌中的图案动力学——图案选择、缺陷扩散与图案竞争间歇性 |
| **作者** | **Kunihiko KANEKO（金子邦彦）** 单一作者 |
| **单位** | 东京大学教养学部物理研究所（Institute of Physics, College of Arts and Sciences, University of Tokyo, Komaba, Meguro-ku, Tokyo 153, Japan，脚注标注 *Permanent address*）；美国伊利诺伊大学厄巴纳-香槟分校复杂系统研究中心（Center for Complex Systems Research, UIUC, Champaign, IL 61820, USA，写作时访问地） |
| **期刊** | *Physica D: Nonlinear Phenomena* **34 (1–2): 1–41**，1989 年 1 月，North-Holland / Elsevier Science Publishers B.V., Amsterdam |
| **DOI / PII** | **10.1016/0167-2789(89)90227-3**（PII: 0167-2789(89)90227-3；Crossref 核验 score 74.0，vol 34 / issue 1-2 / page 1-41 / 1989-01，author=Kaneko） |
| **时间线** | 收稿 **1987-12-30**，修订稿 **1988-08-20**，A.C. Newell 通讯推荐；文末 *Note added in proof* 指向 *Physica D* 待刊的 "Spatiotemporal Chaos in One- and Two-Dimensional Coupled Map Lattices" |
| **篇幅结构** | **41 页**（PII 扫描 TIF / PageGenie PDFGenerator 版，576×792 pt）、7 章（§1 引言、§2 相的可视化、§3 傅里叶空间表征、§4 bit/pattern 空间表征、§5 zigzag 图案选择与缺陷混沌扩散、§6 图案竞争间歇性、§7 总结与讨论）+ 目录、**式 (1)–(26)**、**Table I / II / III 共 3 张表**（均为符号/定性特征表，**0 数值表格**）、**Fig.1–36 共 36 幅图**、参考文献 **75 条**、致谢 1 段 |
| **基金与算力** | 统计数学研究所共同研究程序（Institute of Statistical Mathematics Cooperative Research Program）部分资助；名古屋大学等离子体物理研究所提供 **FACOM M-380 与 VP-200**；日本文部省（Ministry of Education）资助赴伊利诺伊访问；无项目编号；无硬件/平台耗时表（仅致谢提及机型） |
| **入库来源与日期** | 坚果云 01-文献库公开分享（hash=`DW3I3mwQ6Jf5DRj59KEGIAA`），文件 `1989-Eng-Kaneko-时空混沌中的图案动力学.pdf`，**4,733,857 字节 / 41 页**，北京时间 mtime **2023-11-17 16:24**；**2027-01-01** 按 `updates/2026-12-31.md`「四、下一日顺延队列」唯一队首出队精读（当日坚果云零新上传，连续十四日）。经 `pubDIRLink` 重下载 4,733,857 字节（SHA-256 `71c3e81d037eaed4ba275a11b2b57126fb23c039e077e03b72953d604bc4693c`）与目录 size 完全一致；`pdfinfo` Title=`PII: 0167-2789(89)90227-3`、Creator=`634661002.TIF`、Producer=`PageGenie PDFGenerator`、CreationDate=2002-05-28，与 Physica D 1989 老卷 TIF 扫描版吻合 |
| **判重结论** | **通过**。英文/中文题名、"Pattern Dynamics / 图案动力学 / 时空混沌中的图案"、DOI `10.1016/0167-2789(89)90227-3`、1989 作者组合均未出现在任何 `paper_*.md` 精读题录；`"1989"` 全库命中多为 CML 谱系节点引用（**paper_008 第 271 行、paper_010 第 32/279 行、paper_011 第 269 行、paper_024 第 274 行、paper_037 第 212 行把 "Kaneko (1989)" 标为 CML 模型经典/首创**）、Norton 1989 四元数 Julia 集（paper_026）、Devaney 1989 定义（paper_087）、Matthews 1989 混沌密码（paper_176）、Wheeler 1989（paper_178）等数字/谱系巧合，均为引用或背景而非精读题录；**唯一实质关联是 paper_184 第 30/180 行**把本文明确列为 "§5 符号约化 / 图案熵 / 相变 / CA 约化纲领的后续兑现"与池内观察项。`jg_pool.json` 全池 relPath 比对：含 `Kaneko`/`图案`/`1989` 共 6 条逐篇区分（本文 4,733,857B；`1984-Eng-Kaneko` 554,249B＝paper_184 已读；`1985-Eng-Kaneko-时空间歇性` 848,752B＝paper_049 已读；`1987-Book-Kaneko` 95,784,553B 专著；`1985-Eng-Kapral` 2,102,206B；`1989-Eng-LeCun-反向传播在手写邮政编码识别中的应用.pdf` 5,661,991B＝LeNet 经典，非同篇），无中英文译名重复对应已读条目 |
| **层级口径** | 本篇属**池内直读存量**，非新增下载推荐；系 **paper_184（1984 Kaneko 奠基期现象学）§5 五条纲领的直接兑现**，也是**库内 6 篇 CML 图像加密论文共同标注的 "Kaneko (1989)" 经典框架来源**，CML 谱系 1984 奠基 → 1985 时空间歇性（paper_049）→ **1989 图案动力学（本篇）** → 1997 同步稳定性（paper_183）→ 2011 严格判据（paper_182）的关键中段节点；理论向、非图像加密，契合用户偏好 |

## 二、研究动机与核心贡献

**动机链**：① 复杂动力学刻画是当代非线性科学最具挑战的问题之一，低维混沌已为湍流 onset 与少自由度复杂动力学提供线索，但**大多数复杂动力学（流体、光学、固体、化学、生物与技术中的耦合系统）不由少数自由度支配**，需要含时间与空间的模型 [1]；② 已有 PDE、格点微分方程、元胞自动机 [2] 与耦合映射格子 [3–5] 等模型，本文选 CML，理由四条（§1）：(i) 可借用动力系统理论概念并有望把"空间"纳入，也能用信息论/熵/Lyapunov 分析；(ii) 浮点处理器上最快、最适合并行机的模拟工具（Oono-Puri [10] 对 kinetic Ising / TDGL 的验证）；(iii) 含连续参数，可研究图案随参数变化并快速检查**全局相图**；(iv) 可类比格点自旋系统统计力学四十年成果（Wilson 格点规范理论 [6] 的重整化群），引入**临界现象、相变、序参量**等概念，预期未来出现 "lattice chaos theory"。③ 已有 CML 结果发表，本文聚焦**时空混沌中的图案动力学**。

**核心贡献（五项，§7 自述为 "synergetic approach"：动力系统理论 + 分岔理论 + 临界现象 + 时间序列分析 + 图案形成理论）**：
1. **建立一整套图案动力学量化器体系**（Table I，§3–§4）：空间功率谱 $S(k)$ 与时空功率谱（动态形式因子）$P(k,\omega)$、图案分布函数 $Q(j)$、静态图案熵 $S_p$、图案跃迁矩阵 $T(j\to k)$、图案动力学熵 $S_d$、图案寿命分布 $W_k(n)$、Lyapunov 谱 $\lambda(i)$、KS 熵密度 $h$、缺陷扩散系数 $D$，并引入 **window analysis**（窗口部分求和）把模式分为 relevant / irrelevant（借用重整化群术语 [23]）。
2. **给出 CML 全局相图与相变序列**（Fig.1，§2）：冻结随机图案 → 图案选择（抑制混沌）→ 缺陷布朗运动 / 缺陷湍流（弱耦合）或图案竞争间歇性（中等耦合）→ 完全发展湍流；相图由 $a=1.5,1.51,\dots,1.99$ 与 $\epsilon=0.02,0.04,\dots,0.4$ 的随机初值模拟得到。
3. **发现"选择抑制混沌"与"缺陷混沌扩散"**：图案选择通过 domain 的混沌运动实现，混沌被选择**抑制**；zigzag 图案中被局域缺陷分隔的两个反相域，缺陷随时间混沌变化、空间随机行走，其扩散与混沌运动直接关联（§5.3 用 $\log D$ 与 $\log(\text{KS 熵})$ 增长率一致验证）。
4. **发现选择性 flicker-like 噪声与 Pareto-Zipf 寿命分布**：$P(k_1,\omega)\propto\omega^{-\alpha}$ 仅在选定波数模式出现（$\epsilon=0.1$ 为 $k=1/2$；$\epsilon=0.3$ 为 $k\approx1/6$–$1/3$），对应 $W_1(n)=n^{-\psi}$；提出理论关系 $\psi+\alpha=3$（式 24）。
5. **把图案塌缩解释为高维动力系统的 crisis**：引入序参量 $1-Q(1)$ 与临界指数 $\beta,\beta',\delta$，指出 $\beta$ 随系统尺寸 $N$ 从 2→100 由 1.6 降到 1.0 是"从动力系统理论走向统计力学相变问题"的路径；并给出 Landau 与 Ruelle–Takens 湍流图像的"综合"（完全发展态可近似为短记忆噪声驱动的 Markov 过程）。

## 三、系统方程与模型构造

### 3.1 主模型：扩散型耦合映射格子（§1 式 (1)(2)）

$$x_{n+1}(i)=(1-\epsilon)f(x_n(i))+\frac{\epsilon}{2}\left[f(x_n(i+1))+f(x_n(i-1))\right],\qquad (1)$$

- $n$ 为离散时间、$i=1,2,\dots,N$（系统尺寸）为格点，**周期边界**；$\epsilon$ 为耦合强度；局部映射主要取 **logistic 映射** $f(x)=1-ax^2$（式 2），$a$ 为分岔参数；作者声明现象可在宽类映射与其它耦合型中重现。
- 单映射特征参数（§1）：倍周期累积 $a=1.40155\dots$、2 带→1 带 band 合并 $a=1.542\dots$；§2.1 指出冻结随机相正落在**双带区**，由 band splitting 保证 domain separation。
- 模型可视为两步交替：(1) 非线性变换 $x\to f(x)$；(2) 权重 $(1-\epsilon),\epsilon/2,\epsilon/2$ 的最近邻空间平均（§7.5.3，用于构造长程耦合版本）。

### 3.2 符号化与不稳定不动点（§4.1 式 (7)(8)）

取 $K=2$ 最简数字化：$\sigma_n(i)=0$ 若 $x_n(i)<x^*$，$\sigma_n(i)=1$ 若 $x_n(i)>x^*$，分隔面取 logistic 映射**不稳定不动点**

$$x^*=f(x^*)=\frac{\sqrt{1+4a}-1}{2a},\qquad (8)$$

由此把快照图案化为 0/1 符号序列（Fig.9），domain 定义为同符号连续段长度 $j$。zigzag 图案判据（§5.1 式 15）：$(x_n(i+1)-x_n(i))(x_n(i)-x_n(i-1))<0$ 或等价 $(x_n(i+1)-x^*)(x_n(i)-x^*)<0$。

### 3.3 单缺陷初值与单向耦合扩展（式 (16)(26)）

- 单缺陷初值（§5.3 式 16）：$x_n(i)=x^*+c(-1)^i+\mathrm{rnd}(b)$，$\mathrm{rnd}(b)$ 为 $(-b,b)$ 均匀随机数，$N$ 取**奇数（255）**以保证恒有单个缺陷；缺陷位置 $I_n$ 由式 (15) 判定。
- 单向耦合（open flow）模型（§7.5.2 式 26）：$x_n(i)=(1-\epsilon)f(x_n(i))+\epsilon f(x_n(i-1))$，用于类比开放流体流动（Fig.36）。
- 长程耦合（§7.5.3）：把空间平均过程重复 $D$ 次 ⇒ 空间范围 $D$、耦合强度指数衰减，可选出更长波长图案。

## 四、核心方法

### 4.1 傅里叶空间表征（§3）

- 空间功率谱（式 3）：$S(k)=\langle\langle|s_n(k)|^2\rangle\rangle=\langle\langle|(1/N)\sum_{j=1}^N x_n(j)e^{2\pi ikj}|^2\rangle\rangle$（$\langle\langle\cdots\rangle\rangle$ 为长时间平均），快照谱 $s_n(k)$（式 4）；$s(0,n),s(1/2,n)$ 可视为自旋系统的**铁磁/反铁磁序参量**。
- 时空功率谱 / 动态形式因子（式 5）：$P(k,\omega)=\langle|(1/N)\sum_j x_n(j)e^{2\pi i(kj-\omega n)}|^2\rangle$；扩散问题通常有 $\omega\to k^2$ 的标度对应，本文指出存在例外（$k=0$ Lorentzian、$k=k_p$ flicker-like）。
- **Window analysis**（§3.3 式 6）：只对窗口 $M<N$ 内格点求和，谱强度随 $M$ 按 $M^{b(k)}$ 变化，$M>M_c$ 后饱和；$b(k)>0$ 的模式称 relevant，其余 irrelevant。

### 4.2 bit / pattern 空间表征（§4）

- **图案分布函数** $Q(j)$：时空采样得到格点属于长度 $j$ 的 domain 的概率（§4.1）；完整 zigzag 时 $Q(1)=1$、其余 0；两种尺寸选择时 $Q(p_1),Q(p_2)\ne0$。
- **静态图案熵**（式 9）：$S_p=-\sum_j Q(j)\log Q(j)$。
- **图案跃迁矩阵**（式 10）：$T(m\to k)$，取格点在 8 个时间步前后所属 domain 尺寸（作者称结果对该选择不敏感）。
- **图案动力学熵**（式 11）：$S_d=-\sum_i Q(i)T(i\to j)\log T(i\to j)$，源自作者 CA 吸引子研究 [24]；恒有 $S_p\ge S_d$，冻结图案 $S_p>0,S_d=0$，无记忆 Markov 跃迁 $T(i\to j)=p(j)$ 时 $S_p=S_d$。
- **寿命分布**（式 12）：$W_p(n)=\Pr[\text{尺寸 }p\text{ 的 domain 寿命}=n]$，一般 $W_p(n)\propto\exp(-n/t_{lf})$，$t_{lf}$ 为平均寿命。
- **时空信息**（式 13/14）：$S(L,T)=-\sum P(\cdot)\log P(\cdot)$，大 $L,T$ 拟合 $S(L,T)=hLT+cL+rT+f$，$h$ 为 KS 熵密度、$c/r$ 为空间/时间信息流。

### 4.3 弱耦合 $\epsilon=0.1$ 的 zigzag 相变序列（§5.1）

随非线性 $a$ 增大依次为：(i) **冻结图案**（domain 尺寸仅 1 与 2；zigzag 区时间周期 2，尺寸 2 的 domain 边界运动混沌）；(ii) **缺陷扩散**（zigzag 时间准周期调制，缺陷仍局域但可移动，可改变尺寸）；(iii) **混沌介质中的缺陷扩散**（zigzag 时间混沌调制但图案本身稳定，缺陷局域、混沌变化、空间移动，平均尺寸随 $a$ 增大）；(iv) **缺陷湍流**（zigzag 区自发成对产生缺陷，湍流由缺陷相互作用构成）；(v) **完全发展混沌**。**相变点**：$a=1.74$（(i)→(ii)）、$a=1.83$（(ii)→(iii)）、$a=a_c=1.88$（(iii)→(iv)）。(ii)(iii) 中缺陷成对湮灭，$N$ 偶时最终 settling 到完全 zigzag（$Q(1)=1$），$N$ 奇时留一个缺陷游走。

### 4.4 中等耦合 $\epsilon=0.3$ 的图案竞争间歇性（§6）

相变序列：冻结图案 → 图案选择 → **图案竞争间歇性** → 完全发展湍流。间歇相特征是**多于一个稳定图案共存**且图案间间歇跃迁，域间相位失配产生 bursts 在时空中移动并破坏图案；与缺陷湍流两点差异：① 选定图案多于一个；② burst 结构远大于缺陷。§6.3 给出 $a=1.72$–$1.76$ 时 $k=0$ 与 $k=1/2$ 为 Lorentzian、$k\approx1/6$–$1/3$ 出现 flicker-like $P(k,\omega)\propto\omega^{-\alpha}$，$\alpha\approx1.5$（$a=1.73$），且 $\alpha$ 对 $k$ 依赖很小。

### 4.5 三类量化器汇总表（Table I / II / III，图像核读）

**Table I**（记号表，p3 图像核读；文本层 OCR 符号严重错位，以下以图像为准）：

| 记号 | 含义 | 记号 | 含义 |
| --- | --- | --- | --- |
| $Q(k)$ | 图案分布函数 | $\lambda(i)$ | Lyapunov 谱 |
| $S_p$ | (静态) 图案熵 | $h$ | KS 熵密度 |
| $S_d$ | 图案动力学熵 | $a$ | logistic 映射 $1-ax^2$ 的分岔参数 |
| $W_k(n)$ | 图案寿命分布 | $\epsilon$ | 耦合强度 |
| $t_{lf}$ | 图案(平均)寿命 | $N$ | 系统尺寸 |
| $T(j\to k)$ | 图案跃迁矩阵 | $a_c$ | 图案塌缩 onset 值 |
| $S(k)$ | 空间功率谱 | $\alpha$ | $P(k_1,\omega)\propto\omega^{-\alpha}$；选择性 flicker-like 噪声 |
| $P(k,\omega)$ | 时空功率谱(动态形式因子) | $\beta$ | $(1-Q(p_1))\propto(a-a_c)^\beta$；图案塌缩 onset |
| $D$ | 缺陷扩散系数 | $\beta'$ | $S_p\propto(a-a_c)^{\beta'}$；图案塌缩 onset |
|  |  | $\delta$ | $S_d\propto(a-a_c)^\delta$；图案塌缩 onset |
|  |  | $\psi$ | $W_{p_1}(n)\propto n^{-\psi}$；Pareto–Zipf 律 |

脚注：$k_1$ 与 $p_1$ 分别为被选图案的波长与 domain 尺寸。

**Table II**（弱耦合 $\epsilon=0.1$，5 相；p10 图像核读，文本层 $S_p/S_d$ 指数列 OCR 全错）：

| 相 | $Q(k)$ | $S_p$ | $S_d$ | 空间功率谱 | 显著特征 |
| --- | --- | --- | --- | --- | --- |
| 冻结随机图案 | 多个 $k$ 有 $Q(k)\ne0$ | large | 0 | 多峰 | 多吸引子 |
| 图案选择 | $Q(1),Q(2)\ne0$，其余 0 | small | 0 | 少数显著峰 | 混沌抑制 |
| 缺陷布朗运动 | $t\to\infty$ 时 $Q(k)=\delta_{k,1}$；单个缺陷 $Q(k)\propto\exp(-\mathrm{const}\times k)$ | $t\to\infty\to0$ | $t\to\infty\to0$ | $t\to\infty$ 时 $k=1/2$ 峰增长 | 混沌触发的缺陷扩散 |
| 缺陷湍流 | $(1-Q(1))\propto(a-a_c)^\beta$ | $S_p\propto(a-a_c)^{\beta'}$ | $S_d\propto(a-a_c)^\delta$ | $k=1/2$ 峰 + $k\approx0$ 宽带噪声 | 选择性 flicker-like 噪声 |
| 完全发展湍流 | $Q(k)\propto\exp(-\mathrm{const}\times k)$ | large | large，$S_d\approx S_p$ | 自 $k=0$ 平滑衰减 | 随机图案 |

**Table III**（中等耦合 $\epsilon=0.3$，4 相；p10 图像核读）：

| 相 | $Q(k)$ | $S_p$ | $S_d$ | 空间功率谱 | 显著特征 |
| --- | --- | --- | --- | --- | --- |
| 冻结随机图案 | 多个 $k$ 有 $Q(k)\ne0$ | large | 0 | 多峰 | 多吸引子 |
| 图案选择 | $Q(p_1),Q(p_2)\ne0$，其余 0 | small | 0 | 少数显著峰 | 混沌抑制 |
| 图案竞争间歇性 | $(1-(Q(p_1)+Q(p_2)))\propto(a-a_c)^\beta$ | $S_p\propto(a-a_c)^{\beta'}$ | $S_d\propto(a-a_c)^\delta$ | 少峰 + $k=0$ 宽带噪声 | 选择性 flicker-like 噪声 |
| 完全发展湍流 | $Q(k)\propto\exp(-\mathrm{const}\times k)$ | large | large，$S_d\approx S_p$ | 自 $k=0$ 平滑衰减 | 随机图案 |

§3.1 补充：$\epsilon=0.1$ 时 $k=1/2$ 峰在 $1.75<a<1.88$ 显著；$\epsilon=0.3$ 时 $k_{p1}=2/11$ 与 $k_{p2}=1/6$ 峰更尖；完全发展谱近似 $\exp(-\mathrm{const}\times k^2)$（高斯型，源于扩散核）。

## 五、动力学与实验指标（逐项）

### 5.1 精确数值（正文、式、图注、Table I–III；表格与指数符号经 `pdftoppm` 170dpi p3/p8/p9/p10/p22/p27/p28/p29/p32 图像核读）

**模型与相变**：$f(x)=1-ax^2$；$a_\infty=1.40155\dots$、band 合并 $a=1.542\dots$；$x^*=(\sqrt{1+4a}-1)/(2a)$；相图网格 $a=1.5,1.51,\dots,1.99$ × $\epsilon=0.02,0.04,\dots,0.4$；$\epsilon=0.1$ 相变点 $1.74/1.83/a_c=1.88$；$N=2$ 耦合映射 crisis 的 $a'\approx1.92$（略大于 $a_c$，随 $N$ 增大临界值由 $a'$ 降到 $a_c$）；$\epsilon\approx0.13$ 时 zigzag 结构保持到 $a=2$ 且全局混沌被完全抑制（§2.6/§3.1）；$\epsilon=0.3$ 时选择 $a>1.55$、尺寸 3 域选择 $1.66<a<1.76$、间歇 $1.72\le a\le1.76$。

**临界指数（Table I / 式 19–24）**：
- $\beta\approx1.0$（$N=100$，式 19 $1-Q(1)\approx(a-a_c)^\beta$）；$\beta$ 随 $N$ 由 2→100 从 1.6 降到 1.0（$\beta=1.45$ for $N=8$、$1.25$ for $N=16$），onset 判定不准给 $\beta$ 约 **0.1 的误差棒**；$N=2$ 的 $\beta$ 由鞍点不稳定性决定，$N\to\infty$ 的 $\beta$ 是统计力学量（相空间路径 $O(N)$ 维）。
- $\beta'$（式 20 $S_p\propto(a-a_c)^{\beta'}$）在数值误差内与 $\beta$ 一致；$\delta$（式 21 $S_d\propto(a-a_c)^\delta$）$\approx\beta$，但作者自陈因含动力学方面"相等并不显然，只能说数值接近"。
- $\psi=1.6$（$a=1.9$，式 22 $W_1(n)=n^{-\psi}$，Fig.28）；$\epsilon=0.3$ 间歇相 $\psi\approx1.75$（$W(n)\propto n^{-\psi}$，Fig.35 尺寸 2/3 两域指数在误差内相同）。
- $\alpha$（$P(k,\omega)\propto\omega^{-\alpha}$）：$a\approx a_c=1.88$ onset 处接近 2；$a=1.90$ 全局 $\alpha\approx1.7$（Fig.19/20 与窗口分析首值）；$\epsilon=0.3$、$a=1.73$ 时 $\alpha\approx1.5$；$a>1.91$ 谱在 $\omega<1/32$ 出现平台、指数由 $1/32<\omega<1/4$ 估计、$a>a'$ 后无法估计。
- **式 (24) $\psi+\alpha=3$**（由 $P(k,\omega)\sim W_j(\omega)/(\omega^2+1/t^2)$ 式 23 与 $k=1/(2j)$ 推出）；**数值 $\psi+\alpha\approx3.3$**（§5.6 与 §6.4 各一次）；偏差归因于 $W_l(n)$ 是局域量而 $\alpha$ 由全局 $P(k,\omega)$ 决定，用小窗口得到 $\alpha\approx1.4$ 后关系恢复。
- **窗口指数 $b(k)$**（$a=1.9$）：$b(1/2)\approx0.3$（唯一为正，relevant mode），$b(0)=-0.25$、$b(1/8)=-0.3$、$b(2/8)=-0.2$；$M_c\approx64$；$\alpha$ 随窗口 $M=256(=N)/128/64\approx1.7$、$M=16\approx1.5$、$M=8\approx1.45$、$M=2\approx1.4$（$a=1.90$）。

**Lyapunov 谱 / KS 熵 / 扩散**：
- 谱由全局映射的 Jacobi 矩阵乘积计算（Fig.11/31 用 2000–5000 时间步），$h$ 为正 $\lambda(i)$ 之和（式 25）；冻结相呈阶梯结构（分离 domain 的简并 [9]）；$\epsilon=0.1$ 区域 (ii) 无缺陷时前 $\sim N/3$ 个指数接近 0，有缺陷时出现与缺陷数成正比的正指数；区域 (iii) 无缺陷已约有 $N/2$ 个正指数；$\epsilon=0.3$ 时 $h$ 在 $a\approx1.56$ 快速下降（图案选择抑制混沌）。
- 缺陷扩散（式 17）：$\langle(I_n-I_0)^2\rangle=2Dn$，32 个单缺陷初值样本系综平均，周期边界修正；准周期区缺陷数衰减初期 $\propto n^{-b}$（$b<1/2$）、久后趋 $n^{-1/2}$，混沌区良好符合 $n^{-1/2}$；$\log D$ 与 $\log(\text{KS 熵})$ 在 (ii)(iii) 两区均随 $a$ 线性增长但斜率明显不同，混沌 zigzag 区两增长率在数值精度内一致 ⇒ 扩散由缺陷混沌运动触发；缺陷最大 LE 在参数区内变化很小；准周期区 $D$ 的下降远快于 KS 熵（zigzag 相长程关联抑制扩散）；瞬态长度随 $\sqrt{N}$ 指数增长，$\epsilon=0.1,N=40$ 时约 $3\times10^4$ 步（Fig.16，100 初值平均）。
- 缺陷湍流（§5.4）：$a>a_c$ 由局域 crisis 机制成对产生缺陷、布朗运动、碰撞，可致对湮灭/产生或复杂瞬态图案，类似耦合 circle map 格子的 "soliton turbulence" [15,5] 与 CA [24,27]。

**图谱数值条件**（全部由图注核读，非正文推测）：
- Fig.4 $\epsilon=0.1,N=100$，每 8/64 步绘 0–200，$(x_n(i)>x^*)$ 打黑；Fig.5 $\epsilon=0.3$，(a) $a=1.68$ (b) $1.72$ (c) $1.80$ (d) $1.88$，每 32/64 步 0–200；Fig.6 $a=1.5,\epsilon=0.3,N=25$，1000 步瞬态后 50 步叠加、10 组随机初值；Fig.7 $\epsilon=0.1$；Fig.8 $\epsilon=0.3$，$a=1.55,1.6,1.65,1.7,1.75,1.8,1.85,1.95$；Fig.10 $\epsilon=0.1$、zigzag+随机初值、$1000<n<2000$、(a)–(e) $N=100$ 无缺陷 / (f)(g) $N=101$ 单缺陷、(a) $a=1.74$ (b) $1.76$ (c) $1.80$ (d) $1.84$ (e) $1.92$ (f) $1.76$ (g) $1.84$。
- Fig.11 $\epsilon=0.1$、zigzag 初值、Jacobi 2000–5000、(a)–(c) $N=100$ 无缺陷 / (d)–(f) $N=101$ 单缺陷、(a)(d) $a=1.76$ (b)(e) $1.8$ (c)(f) $1.84$；Fig.12 $a=1.78,\epsilon=0.1,N=255$，每 256 步；Fig.13 $N=16384,\epsilon=0.1$，每 256 步；Fig.14 $N=255,\epsilon=0.1$，32 样本，每 128 步；Fig.15 $\epsilon=0.1$，$D(\circ)$/KS 熵 $(\triangle)$/缺陷最大 LE $(\times)$，量级 $10^{-3}$–$10^{-1}$；Fig.16 $\epsilon=0.1,N=40$，100 随机初值。
- Fig.18 $a=1.89,\epsilon=0.1,N=256,M=N$，$x_{2n}(i)$ 的 $512\times2$ 步、10000 步瞬态、50 随机初值，$k=0,2/8,3/8,4/8$；Fig.19 $a>1.91$ 平台 $\omega<1/32$；Fig.20 $N=256,a=1.90$；Fig.21 低频强度 $G$ 由 $\sum_{\omega=1/1024}$ 估计；Fig.22 $\epsilon=0.1,1.5<a<2.0,N=128$，30000 步 / 10000 瞬态；Fig.23 $a=1.86,\epsilon=0.1,N=33$，$10^6$ 迭代 / $10^4$ 瞬态、单缺陷；Fig.24 $N=100,\epsilon=0.1$，100000 步 / 50000 瞬态；Fig.25 $a=1.98,N=128,\epsilon=0.1$，30000 步 / 50000 瞬态；Fig.26 $\epsilon=0.1,N=128$，30000 步 / 10000 瞬态；Fig.27 $N=100,\epsilon=0.1$，100000 步 / 50000 瞬态；Fig.28 $N=100,\epsilon=0.1$，100000 步 / 50000 瞬态，(a) $1.89$ (b) $1.895$ (c) $1.9$。
- Fig.29 $\epsilon=0.3$，$1000<n<2000$，(a) $1.60$ (b) $1.68$ (c) $1.72$；Fig.30 $\epsilon=0.3,a=1.72,N=40$，每 64 步 0–200；Fig.31 $\epsilon=0.3,N=100$，Jacobi 2000–5000，(a) $1.56$ (b) $1.64$ (c) $1.70$ (d) $1.72$ (e) $1.76$ (f) $1.80$；Fig.32 $\epsilon=0.3,N=100$；Fig.33 $\epsilon=0.3,N=128,1.5<a<2.0$，3000 步 / 5000 瞬态；Fig.34 $\epsilon=0.3,N=128$，30000 步 / 10000 瞬态；Fig.35 $N=100,a=1.76,\epsilon=0.3$，100000 步 / 50000 瞬态，$k=2,3$ 双对数 / $k=4$ 半对数；Fig.36 单向耦合式 (26)，$\epsilon=0.1,a=1.82,N=100$，每 32 步 0–200。

### 5.2 逐项指标清单（按任务要求列明缺失）

| 指标 | 本文情况 |
| --- | --- |
| **LE / Lyapunov 谱** | **有（曲线，无数值表）**：Fig.11/31 全谱曲线（纵轴约 $-2.5$–$0.5$）、Fig.15 缺陷最大 LE 散点（约 0.1 量级）；$h$ 为 KS 熵密度（Fig.32 曲线）；**无逐个 $\lambda_i$ 数值、无拟合优度** |
| **NPE / PE / SE / $C_0$ 复杂度** | **缺失**；仅有 $S_p,S_d,S(L,T)$ 等**信息熵类**量化器（曲线），与排列熵/谱熵/$\mathrm{C}_0$ 不同族 |
| **NIST / TestU01** | **缺失**（理论文献，非 PRNG） |
| **NPCR / UACI / 密文信息熵** | **缺失**（非图像加密） |
| **密钥空间** | **缺失** |
| **鲁棒性 / 抗噪 / 抗攻击** | **缺失**；仅 §7.6 定性讨论与实验对照（Bénard 对流、液晶电场对流、Taylor–Couette、Faraday、化学湍流 [56–75]） |
| **耗时 / 平台 / 复杂度** | **缺失**；仅致谢 FACOM M-380 / VP-200，及 §1 定性称 CML 适合浮点与并行机 |
| **统计显著性 / 误差棒** | **仅 1 处**：$\beta$ 约 0.1 的误差棒（§5.6）；其余指数/谱均为曲线目测拟合，无拟合优度、置信区间 |
| **参数区间相图** | **有**：Fig.1 全局相图（$a$ × $\epsilon$ 网格），但为定性分区、无精确边界数值表 |
| **定量对比表** | **缺失**：Table I 为记号表、II/III 为定性特征表，**0 数值表格** |
| **有限精度 / 数值可靠性自评** | **缺失**（与 paper_182 明确警示"有限精度假象"形成对照） |
| **硬件实现** | **缺失** |
| **NIST 类应用闭环 / PRNG / 加密** | **缺失**；§7.6 仅"实验建议"（希望观测相变序列、选择性 flicker 噪声、缺陷运动是否混沌） |

### 5.3 图与表清单

**36 幅图**（Fig.1–36），全部为**定性图案/曲线/散点**：Fig.1 相图；Fig.2/3 空间幅度图；Fig.4/5/30/36 时空图；Fig.6 十幅 space-amplitude 拼图；Fig.7/8 空间功率谱；Fig.9 编码示意；Fig.10/29 空间返回图；Fig.11/31 Lyapunov 谱；Fig.12 缺陷位置轨迹；Fig.13 缺陷数；Fig.14 均方位移；Fig.15 扩散系数/KS 熵/最大 LE；Fig.16 瞬态长度；Fig.17 $N=2$ 吸引子；Fig.18 时空功率谱双对数；Fig.19/20 低频指数 $\alpha$；Fig.21 低频强度 $G$；Fig.22/23/25/33 图案分布 $Q(k)$；Fig.24 $1-Q(1)$ 临界行为；Fig.26/34 静/动力学熵；Fig.27 $S_d$ 临界行为；Fig.28/35 寿命分布；Fig.32 KS 熵密度。**3 张表**均为符号/定性特征表，**0 数值表格**（§5.2/§5.3 的所有数值来自正文、式、图注与 170dpi 图像核读，图上读数标注近似、不作精确表格值使用）。

## 六、不足（逐条，指出评测缺口）

1. **0 数值表格**：41 页长文的三张表全是记号与定性特征，所有指数 $\alpha,\beta,\beta',\delta,\psi,b(k)$ 均为曲线目测/粗略拟合，作者 §5.6 用 "fitted roughly by"、§7.1 自陈 "rough calculation of some critical exponents"，无拟合优度、无置信区间、无逐点数值。
2. **临界现象理论框架缺位**：§7.1 明确承认"既无标度论证也无重整化群方法"，$\beta,\beta',\delta$ 数值相等 $\approx1.0$ 只是"数值上接近"，$\delta\approx\beta$ 的相等性"并不显然"； universality class 仅为期望（§7.6 "we believe"），未与 Ising/DP 等类做定量判别。
3. **式 (24) $\psi+\alpha=3$ 与数值 3.3 的偏差仅定性解释**（局域量 vs 全局量），用小窗口 $\alpha\approx1.4$ "恢复"关系属事后调参；且 $\S6.4$ 的 $\psi\approx1.75+\alpha\approx1.5=3.25$ 仍是 3.3 量级，无系统尺寸/窗口的收敛性检验。
4. **$\beta$ 随 $N$ 由 1.6 降到 1.0 的"从动力系统到统计力学"论断证据薄弱**：仅 $N=2,8,16,100$ 四个点、onset 判定误差棒约 0.1、无 $N\to\infty$ 外推，"相空间路径 $O(N)$ 维 ⇒ 统计力学量"为定性叙事。
5. **有限精度/数值可靠性无自评**：与 paper_182 明确警示"计算机仿真中有限精度会提供一些假象"形成鲜明反差；本文大量结论（阶梯 Lyapunov 谱、长瞬态、Pareto 尾、$n^{-1/2}$ 衰减）依赖 $10^4$–$10^6$ 次迭代，未讨论浮点周期化/舍入对长尾统计的影响（对位 paper_170/178 有限精度主线）。
6. **确定性 vs 随机性论证不严格**：§5.3 自问"是否是真正的布朗运动，因为系统完全确定性"，只用 $\langle(I_n-I_0)^2\rangle=2Dn$ 与 $n^{-1/2}$ 缺陷数衰减佐证，无高阶矩/非高斯性/扩散系数的收敛检验；"$\log D$ 与 $\log$ KS 熵增长率一致"仅在"数值精度内"。
7. **模型面窄**：局部动力学主要 logistic 映射、一维最近邻扩散耦合、周期边界；§7.5 把长程耦合、单向耦合、二维、更高尺度图案全部列为"可能的扩展"且多数"尚未详细研究/未确认定量细节"；选中的波长最多 4–5（§7.5.3 自陈 "far from a continuous system represented by PDEs"）。
8. **实验关联为普适性期许而非验证**：§7.6 自陈"与实验的直接关系不可能"，仅列举 Bénard 对流、液晶电场对流 [65–67]、Josephson 结阵列、Taylor–Couette、Faraday、化学湍流、开放流等定性相似；Ciliberto–Bigazzi [74] 环形 Bénard 对流实验被称 "striking resemblance" 但无定量指标比对。
9. **量化器之间关系未建立**：§7.4 明确把"各量化器之间的关系、指数之间的关系"列为未来工作；§4.4 时空信息 $S(L,T)=hLT+cL+rT+f$ 引用 [26] "in preparation"，本文未给出 $h,c,r,f$ 数值。
10. **记号与版式问题**：Table I 中 $\beta,\beta',\delta,\psi,\alpha$ 五个希腊字母在 TIF/OCR 文本层几乎全部错位（$\psi$ 作 `I/`、$\alpha$ 作 `a`、`n^{-\psi}$ OCR 作 `n-¢`/`n-*`，式 21 的 $S_d\propto(a-a_c)^\delta$ 文本层丢指数），式 (5) 文本层乱码；§7.5.2 小节号 OCR 作 "7.J.2"；Ref.[47] 年份 "23 (1931) 343" 应为 **1971**（Ruelle–Takens *Commun. Math. Phys.* 20 (1971) 167; 23 (1971) 343），Ref.[33] "Prog. Theor. Phys. 79 (1984) 96" 卷号/年份可疑（PTP 79 卷为 1988）。
11. **无应用闭环**：75 条参考文献中大量为物理/统计力学/CA 理论，无 PRNG/NIST/加密/硬件/时间序列预测等工程评测，与库内应用论文族不可直接比较。

## 七、可借鉴之处

1. **CML 图案动力学量化器工具箱**：$Q(j),S_p,T(j\to k),S_d,W_k(n),S(k),P(k,\omega),\lambda(i),h,D$ 九个量 + window analysis，可直接迁移到库内 CML 图像加密论文（paper_008/010/011/024/037）作为"时空混沌复杂度"的**理论型评测补充**，替代/补足只报 NIST/NPCR/UACI 的现状。
2. **"符号化 → 序参量 → 临界指数"三段框架**：以不稳定不动点 $x^*$ 作分隔面把连续场约化为 0/1 符号序列，再用 $1-Q(1)$ 作 disorder 序参量、$(a-a_c)^\beta$ 作临界律，是把动力系统 crisis 与统计力学相变打通的可复用范式（对位 paper_183 的 $\epsilon_c=1-e^{-\lambda_1}$、paper_184 的 $t_p\propto(D-D_c)^{-0.75}$）。
3. **选择性 flicker-like 噪声 + Pareto–Zipf 寿命分布**：$\psi+\alpha=3$ 的解析关系（式 23/24）与"窗口变小使 $\alpha$ 减小而恢复关系"的局域/全局量讨论，对库内时间序列/复杂度/0-1 检验方法论族（对位 paper_170）有直接方法论价值。
4. **缺陷布朗运动的设计型验证**：用单缺陷初值（式 16，$N$ 奇数保缺陷）+ $\langle(I_n-I_0)^2\rangle=2Dn$ + 有/无缺陷 Lyapunov 谱之差估 KS 熵，把"混沌 ⇒ 扩散"做成可核查的定量链条；瞬态长度随 $\sqrt{N}$ 指数增长对大系统数值实验的时长设计有参考意义。
5. **诚实标注 preliminary / future work 的写法**：§7 把标度论证、重整化群、量化器关系、瞬态湍流理论、长程/二维/更高尺度扩展逐条列为未来，§7.6 明说"与实验直接关系不可能"，与 paper_184 §5 纲领式写法一脉相承。
6. **synergetic 综述型结构**：41 页把"相的可视化 → 两类表征空间 → 两个专题（缺陷湍流 / 图案竞争间歇）→ 临界现象综合"组织成可复用的长文骨架；Table II/III 用同一组量化器对照两种耦合强度，便于横向迁移。

## 八、与知识库已有论文的关联（落到具体编号）

- **paper_184（最直接，本篇＝其 §5 五条纲领的兑现）**：paper_184 §5 提出符号动力学约化（$y(i)=x(i+1)-x(i)$ 赋 0/1、类比 Wolfram CA [25]）、**pattern entropy**、空间关联函数与"相变"、平移对称性破缺、coupled circle map 五条议题，本篇逐条兑现：$\sigma_n(i)\in\{0,1\}$（式 7）→ $Q(j),S_p,S_d,T(j\to k)$（§4）、$P(k,\omega)$ 与 window analysis（§3）、$\beta/\beta'/\delta/\psi/\alpha$ 临界指数与 §7.1 临界现象（§7.1）、zigzag 图案选择（§5）、耦合 circle map 格子的 soliton turbulence（§5.4 ref[15,5]）。paper_184 第 30/180 行已明确把本篇列为"纲领后续兑现 / 池内观察项"，本篇兑现该交叉阅读闭环。两者相变标度亦可对照：paper_184 $t_p\propto(D-D_c)^{-0.75(\pm0.05)}$ vs 本篇 $\beta\approx1.0$、$\psi+\alpha\approx3.3$。
- **paper_049（Kaneko 1985 CML 时空间歇性，CML 谱系直接续篇）**：本篇 ref[8] 明列 *PTP* 72 (1984) 480（＝paper_184）与 74 (1985) 1033（＝paper_049），§6.1 把 STI（spatiotemporal intermittency）上溯到 Pomeau–Manneville [36] 与"作为其空间扩展 [8,35,5]"；本篇"图案竞争间歇性"是 paper_049 时空间歇性在"图案选择"视角下的深化。CML 谱系：1984 奠基（184）→ 1985 时空间歇性（049）→ **1989 图案动力学（185）** → 1997 同步稳定性（183）→ 2011 严格判据（182）。
- **库内 CML 图像加密谱系（本篇＝共同标注的经典框架来源）**：**paper_008**（第 271 行 "CML (Kaneko, 1989) — 固定耦合，仅相邻格子"）、**paper_010**（第 32 行 "Kaneko (1989) 首次提出耦合映射格子（CML）模型"、第 279 行）、**paper_011**（第 269 行）、**paper_024**（第 274 行 "经典 CML (Kaneko, 1989) — 固定耦合系数，Logistic 映射"）、**paper_037**（第 212 行 "继承了 CML/Kaneko (1989) 的经典框架"）——这 5 篇（连同 023）把 "Kaneko (1989)" 作为 CML 模型的经典/首创引用，**本篇即该被引文献**（*Physica D* 34:1-41 1989，式 (1) 的 $(1-\epsilon)f(x_i)+\frac{\epsilon}{2}[f(x_{i+1})+f(x_{i-1})]$ 正是这些应用论文所说"固定耦合系数、仅相邻格子的经典 CML"）。**需说明的谱系口径**：严格说 CML 首篇是 Kaneko 1983/1984（paper_184 ref[12] *PTP* 69 (1983) 1427、ref[8] *PTP* 72 (1984) 480），1989 长文是把 CML 图案动力学系统化为"lattice chaos theory"纲领并被应用领域广泛引用的经典综述/研究长文；库内应用论文的"1989 首创"表述属**引用惯例而非精确首发年代**，本篇可校正该谱系节点。
- **paper_183（1997 Ding PRE 同步混沌稳定性与 on-off 间歇）**：同为 CML 临界点解析标度——本篇 $\beta,\beta',\delta,\psi,\alpha$ 与 $\psi+\alpha=3$（式 24）vs paper_183 $\epsilon_c=1-e^{-\lambda_1}$、$P(T)\sim T^{-3/2}e^{-T/T_s}$、$T_s\sim(\epsilon_c-\epsilon)^{-2}$、最近邻 $L_m=6$；两者都用"横向 Lyapunov 谱/序参量 + 幂律/间歇标度"，本篇为现象学-统计力学路径、183 为解析谱路径。
- **paper_182（2011 Khellat GNCML Marotto 严格证 Li–Yorke）**：同为 CML 理论向，本篇以数值 Lyapunov 谱 + 定性 chaos 判据刻画"高维 crisis"，182 以 Marotto 定理给严格充分条件并明确警示"有限精度假象"（正好点出本篇第 5 条不足）；182 的 ref[8]＝paper_183，三篇构成 CML 理论向"严格判据 / 稳定性 / 现象学"三角。
- **有限精度/退化主线**：paper_170（Velichko 数值可靠性方法论）、paper_175（Fan 功能图诊断+QCG）、paper_177（Fan PCLA 连通子图）、paper_178（Li/Chen/Mou 2005 定量指标）、paper_179/180/181（抗退化三法与混合模型）——本篇 1987–1988 年在 FACOM M-380/VP-200 上做 $10^4$–$10^6$ 次迭代却无精度自评，是该主线**历史对照的最早样本**。
- **0-1 检验方法论族观察项**（对位 paper_170）：池内 `2003-Eng-Gottwald`、`2005-Eng-Hu`、`2009-Eng-Gottwald`、`2014-Eng-Fouda`、`2016-Eng-Gottwald`、`2020-Eng-Belaire` 与本篇"不依赖单个 LE 的符号化/熵/谱量化器族"方法论对位。
- **倍周期/周期三谱系**：paper_087（Li–Yorke 周期三意味着混沌，其 §"Devaney 1989" 命中属巧合）、paper_059、paper_025；本篇 $a_\infty=1.40155\dots$ 与 paper_184 同用费根鲍姆累积点。
- **本篇参考文献可延伸的池内/谱系节点**：ref[8]＝paper_184 + paper_049；ref[9] *Physica D* 23 (1986) 436（Kaneko，与 paper_183 ref 谱系相关）；ref[19] *Phys. Lett. A* 125 (1987) 25（＝本篇 §6 的 preliminary report，Crossref 核验 DOI 10.1016/0375-9601(87)90512-3 "Pattern competition intermittency and selective flicker noise"）；ref[18] *EPL* 6 (1988) 193（DOI 10.1209/0295-5075/6/3/002 "Chaotic Diffusion of Localized Turbulent Defect and Pattern Selection"，＝§5 的 preliminary）；ref[25] *PTP* 69 (1983) 1477（paper_184 已标为 CLL 首篇 1427，页码略差）；ref[36] Pomeau–Manneville *CMP* 74 (1980) 189（paper_184 亦引）；ref[23] Amit 重正化群；ref[2] Wolfram CA 文集（paper_184 ref[25] 亦引）；ref[24] Kaneko CA 章节（§4.2 $S_d$ 来源）。

## 九、精读与核读备注（含可复现性核算）

### 9.1 获取链路与核读方法

坚果云 hash `DW3I3mwQ6Jf5DRj59KEGIAA`；`pubDIRBrowse?hash&relPath=/` 核对新增（2027-01-01 当日 0、前一日 2026-12-31 亦 0、`isTruncated=false`、605 个文件），`pubDIRLink?k&dn=01-文献库&p&forwin=1` 取 `/c/dl-pubdir/...` 直链重下载；Git Bash 下用 Python urllib（`jg_browse_0101.py` / `jg_dl_kaneko1989.py`）规避 MSYS 路径转换。Physica D 1989 卷为 **TIF 扫描 + OCR 文本层**（Creator `634661002.TIF` / PageGenie PDFGenerator），`pdftotext -layout` 得 2549 行、正文可读但**符号与希腊字母严重错位**（$=$ 作 `ffi`、$\epsilon$ 作 `(`、`\alpha$ 作 `a`、`\psi$ 作 `¢`/`I/`、$2^4$ 类上标丢失、Table I 指数列几乎全错、式 (5) 乱码）；**3 张表**与关键指数/图注页经 `pdftoppm` **170dpi p3/p8/p9/p10/p22/p27/p28/p29/p32** 图像核读重建（Table I 五指数 $\alpha,\beta,\beta',\delta,\psi$、Table II/III 的 $S_p\propto(a-a_c)^{\beta'}$ 与 $S_d\propto(a-a_c)^\delta$、式 19–22、Fig.15/18/23–28/31/35 图注数值条件）；图上读数标注近似、不作精确表格值使用；DOI 经 Crossref 核验（`crossref_kaneko1989.py`）；8 组核算由 `kaneko1989_calc.py` 独立复算。

### 9.2 八项可复现性核算（`kaneko1989_calc.py`）

1. **不稳定不动点**：$x^*=(\sqrt{1+4a}-1)/(2a)$ 在 $a=1.40155/1.542/1.74/1.83/1.88/1.89/1.90/1.92/1.98/2.0$ 分别给 $0.560184/0.543876/0.523376/0.514875/0.510347/0.509457/0.508573/0.506819/0.501676/0.500000$，$|f'(x^*)|=1.570$–$2.000$ 全域 $>1$ 确为不稳定不动点，与式 (8)/(15) 的符号化分隔面自洽；$a=2$ 时 $x^*=0.5$ 恰为端点。
2. **费根鲍姆累积点**：正文 $1.40155\dots$ 与已知 $a_\infty=1.401155189092\dots$ 一致（截断到 6 位）；正文 $1.542\dots$ 的 2 带→1 带合并仅作定性 band splitting 依据，无精确 band merging 值表，$a=1.542$ 从 $x^*+\varepsilon$ 出发 12 步轨道在 $0.5436$–$0.5444$ 间（不动点邻域），与"双带区保证 domain separation"定性吻合。
3. **临界指数体系**：$\beta(N)=\{2:1.6,\,8:1.45,\,16:1.25,\,100:1.0\}$ 单调下降且误差棒约 0.1；$\beta'\approx\beta$、$\delta\approx\beta$ ⇒ $N=100$ 时三个指数均约 1.0；**式 (24) $\psi+\alpha=3$ 与正文数值 3.3**：用 $a=1.90$ 的 $\psi=1.6$（式 22/Fig.28）与全局 $\alpha\approx1.7$（Fig.19/20、窗口分析首值）恰得 **3.3**，精确复现正文；若误用 onset 处 $\alpha\approx2.0$ 则得 3.6 与正文不符 ⇒ 正文 3.3 对应 $a=1.90$ 全局 $\alpha$；小窗口 $M=2$ 给 $\alpha\approx1.4$ ⇒ $1.6+1.4=3.0$ 恢复式 (24)，与 §5.6 "小窗口 $\alpha$ 估计为 1.4 得一致结果"自洽；§6.4 的 $\psi\approx1.75+\alpha\approx1.5=3.25$ 同为 3.3 量级。
4. **窗口指数**：$b(1/2)\approx0.3$ 唯一为正（relevant），$b(0)=-0.25,\ b(1/8)=-0.3,\ b(2/8)=-0.2$ 为负（irrelevant），$M_c\approx64$；$\alpha$ 由 $M=256$ 的 1.7 单调降到 $M=2$ 的 1.4，与"减小窗口使 $\alpha$ 减小"一致。
5. **熵关系**：对 $Q(k)=(1-r)r^{k-1}$（$r=0.3/0.5/0.7$）数值验证 $S_p=0.8727/1.3863/2.0362$，无记忆跃迁 $T(i\to j)=Q(j)$ 时 $S_d=S_p$ 取等，与 §4.2 "$S_p\ge S_d$、冻结相 $S_d=0$、完全发展相 $S_d\approx S_p$"及 §5.6 "$Q(k)\propto\exp(-\mathrm{const}\times k)$ ⇒ 1-0 序列 Markov 近似"自洽。
6. **相变序列与图谱条件**：$\epsilon=0.1$ 的 $1.74/1.83/1.88$、$\epsilon=0.3$ 的 $1.55/1.66$–$1.76/1.72$–$1.76$、相图 $a$ 步长 0.01 与 $\epsilon$ 步长 0.02、$a'=1.92>a_c=1.88$、$a\approx0.13$ 时全局混沌抑制到 $a=2$，与正文/图注逐项对上；Fig.1–36 的 25 组图注数值条件全部核读列出（§5.1）。
7. **缺陷扩散链**：式 (17) $\langle(I_n-I_0)^2\rangle=2Dn$、准周期区 $n^{-b}(b<1/2)$→$n^{-1/2}$、混沌区 $n^{-1/2}$、$\log D$ 与 $\log$KS 熵增长率在混沌 zigzag 区一致、最大 LE 变化很小、瞬态长度 $\sim\sqrt{N}$ 指数增长（$N=40$ 约 $3\times10^4$ 步），均为**曲线/定性结论**，无精确数值表可独立复算，仅能核对内部自洽。
8. **记号/版式校勘**：Table I 的 $\alpha,\beta,\beta',\delta,\psi$ 五指数、Table II/III 的 $S_p,S_d$ 临界律经 p3/p10 图像核读纠正文本层 OCR 错位；§7.5.2 小节号 "7.J.2"、Ref.[47] "23 (1931) 343" 应为 1971、Ref.[33] "PTP 79 (1984) 96" 卷/年可疑，均属扫描 OCR/排印问题。

### 9.3 结论

本篇是知识库 **CML 谱系承上启下的经典长文**：上承 paper_184（1984 现象学奠基，§5 五条纲领）与 paper_049（1985 时空间歇性），下接 paper_183（1997 同步稳定性解析标度）与 paper_182（2011 严格判据），横向是 **paper_008/010/011/024/037 五篇 CML 图像加密论文共同标注的 "Kaneko (1989)" 经典框架来源**。其"符号化 → 序参量 → 临界指数 + 选择性 flicker 噪声 + 缺陷混沌扩散"方法论体系对库内理论向与复杂度评测族均有对位价值；但**0 数值表格、全曲线定性、临界指数仅粗略拟合、无有限精度自评、无应用闭环**，与库内绝大多数带 NIST/NPCR/UACI/密钥空间/硬件耗时指标的应用论文形成最鲜明对照，可作为"纯理论现象学长文"的评测缺口范本。
