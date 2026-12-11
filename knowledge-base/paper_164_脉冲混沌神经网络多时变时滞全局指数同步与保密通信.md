# Paper 164：脉冲混沌神经网络在多重时变泄漏时滞与传输时滞下的全局指数同步新条件及保密通信应用

## 题录

- **论文标题**：New global exponential synchronization conditions for impulsive chaotic neural networks with multiple time-varying leakage and transmission delays: Applications for secure communications
- **作者**：Guangxun Chen（陈广勋）, Yantao Wang（王延涛，通讯，mengxiang4692@sina.com）, Xian Zhang（张显，通讯，xianzhang@ieee.org）
- **单位**：黑龙江大学数学科学学院（哈尔滨 150080）；黑龙江大学复杂系统理论与计算黑龙江省重点实验室
- **期刊**：*Chaos, Solitons & Fractals*，Vol. 191, Art. No. 115842, 2025（SCI 一区 Top）
- **DOI**：10.1016/j.chaos.2024.115842
- **dates**：收稿 2024-06-20，修回 2024-10-09，录用 2024-11-26，在线 2024-12-06
- **基金**：国家自然科学基金 NSFC 62473131
- **关键词**：Chaotic neural networks / Impulse / Global exponential synchronization / Multiple time-varying transmission delays / Multiple time-varying leakage delays
- **入库来源与日期**：坚果云 01-文献库（文件 `2025-Eng-Chen-脉冲混沌神经网络多重时变泄漏与传输时滞的全局指数同步新条件及在安全通信中的应用.pdf`，1,884,799 字节 / 9 页，mtime 北京时间 2026-12-07 20:46）；2026-12-12 按顺延队列队首出队精读。全文经分享页 API 直链下载，`pdftotext -layout` 提取 693 行；Example 1/2 参数与最大 LE 图经 `pdftoppm` 第 6、7 页图像核读。

---

## 一、研究动机与核心贡献

混沌神经网络（CNN）在联想记忆、保密通信、跟踪控制与数据加密中有应用，其同步问题长期活跃。既有脉冲 CNN 同步研究多依赖**脉冲微分不等式**或 **Lyapunov–Krasovskii 泛函（LKF）**：文[33]假设激活函数有界、且**不含泄漏时滞**；文[34]用脉冲时滞微分不等式处理传输时滞+脉冲；文[35][36][37]用 LKF 或不等式处理混合时滞/分布时滞/模糊 CNN。作者指出：**同时含时变泄漏时滞与多时变传输时滞的脉冲 CNN 全局指数同步仍是公开问题**，而 LKF 路线计算量大、构造繁琐。

本文四项核心贡献：

1. **首次**研究带时变泄漏时滞与传输时滞的脉冲 CNN 的全局指数同步（作者自称首篇）。
2. 提出**基于系统解的直接分析法（system solution-based direct analysis method）**：不构造 LKF、不做模型变换，直接把误差系统的解写成三项积分表达式，推导同步判据，判据是若干**简单代数不等式**，便于验证、证明链更短。
3. 去掉脉冲与泄漏时滞可退化为无脉冲/无泄漏时滞 CNN 的特例（Corollary 1/2），统一性更好。
4. 基于同步判据设计**扩频（spread spectrum）保密通信方案**，并用三个数值例子验证。

作者反复强调与主流 LKF 方法的差异（Remark 2）：几乎全部同类文献用 LKF，本文用解的直接估计取而代之，减少计算量。

---

## 二、系统方程与模型构造

**主系统（CNN，式 1）**，对每个神经元 $i\in\langle n\rangle$，$t\in[t_k,t_{k+1})$：

$$\dot x_i(t)=-a_i\,x_i\big(t-\epsilon_i(t)\big)+\sum_{j=1}^{n} b_{ij} f_j\big(x_j(t)\big)+\sum_{j=1}^{n} c_{ij} f_j\big(x_j(t-\tau_{ij}(t))\big)$$

脉冲时刻状态跳变（式 1b）：

$$\Delta x_i(t_k)=x_i(t_k)-x_i(t_k^-)=D_{ik}\,x_i(t_k^-)-\tilde a_i\int_{t_k-\sigma}^{t_k} x_i(s)\,ds,\quad k\in\mathbb{Z}^+$$

初值 $x_i(s)=\theta_i(s),\ s\in[-d,0]$。这里 $\epsilon_i(t)\in C^2$ 为**泄漏时滞**（leakage delay，出现在自反馈项 $-a_i x_i(t-\epsilon_i(t))$），$\tau_{ij}(t)\in C$ 为**传输时滞**，$d=\max\{\max\taû_{ij},\max\epsilon̂_i,\sigma\}$；$D_{ik}$ 描述脉冲强度，$\tilde a_i$ 与窗口积分项刻画脉冲时刻的历史依赖；$t_0=0<t_1<\cdots,\ t_k\to+\infty$。泄漏时滞 $\dot\epsilon_i,\ddot\epsilon_i$ 有界为 Assumption 1。

**从系统（式 2）**结构同主系统，附加控制输入 $u_i(t)$，同型脉冲项。

**误差系统（式 3）**：令 $\omega_i=y_i-x_i$，$g_i(\omega_i)=f_i(y_i)-f_i(x_i)$：

$$\dot\omega_i(t)=-a_i\,\omega_i(t-\epsilon_i(t))+\sum_j b_{ij} g_j(\omega_j(t))+\sum_j c_{ij} g_j(\omega_j(t-\tau_{ij}(t)))+u_i(t)$$

$$\Delta\omega_i(t_k)=D_{ik}\,\omega_i(t_k^-)-\tilde a_i\int_{t_k-\sigma}^{t_k}\omega_i(s)\,ds$$

控制器取**线性状态反馈** $u_i(t)=k_i\,\omega_i(t)$（式 4），$k_i$ 为待定增益。同步定义（Definition 1）：存在 $\lambda>0,\ \mu\ge 1$ 使 $\|\omega(t)\|\le \mu\|\varsigma\|_d e^{-\lambda t}$。

**四个假设**：
- **A1**：$\check\epsilon_i^d\le\dot\epsilon_i(t)\le\hat\epsilon_i^d<1$，$|\ddot\epsilon_i(t)|\le\epsilon$（泄漏时滞变化率受界，且严格小于 1 保证可逆）。
- **A2**：激活满足 Lipschitz：$|g_i(\cdot)|\le F_i|\cdot|$（**无需有界**，这是相对文[33]的放宽）。
- **A3**：取 $0<\lambda<\min_i(\zeta_i-\mu_i)$，$l_i\in\mathbb R,\ \mu_i\ge 1$，使 $\Re_{i0}(\lambda)+\Re_{i1}(\lambda)+\Re_{i2}(\lambda)>0$，其中 $\Re_{i0}=\frac{1}{\mu_i}(1-(1+\hat\epsilon_i\hat\zeta_i))-l_i(\lambda)\hat\zeta_i[(\zeta_i-\lambda)\mu_i-l_i]$，$\Re_{i1}=l_i(\lambda)\hat\zeta_i[l_i-(\hat\zeta_i+\eta_i)\mu_i]$，$\Re_{i2}=-\sum_j \Bk_{ij}(\lambda)\mu_j$，$\Bk_{ij}=F_i(|b_{ij}|+|c_{ij}|e^{\lambda\hat\tau_{ij}})$。
- **A4**：存在 $\tilde t>0$ 使 $\frac{\ln(\rho\lambda\mu)}{\lambda}<\tilde t\le t_{k+1}-t_k$，即**脉冲间隔有下界**，$\rho=\max_{i}\{1+D+\frac{\tilde a_i D(e^{\lambda\sigma}-1)}{\lambda},\,e^{\lambda d}\}$，$\tilde\mu=\max_i\mu_i$。

---

## 三、核心方法：基于系统解的直接分析

**Theorem 1（解的分解）**：误差系统任一解可写成三项之和 $\omega_i(t)=\sum_{l=0}^{2}J_{il}(t)$。引入辅助函数

$$z_i(t)=\frac{a_i}{1-\dot\epsilon_i(t)}\int_{t-\epsilon_i(t)}^{t}\omega_i(\theta)\,d\theta,\qquad \nu_i(t)=\frac{a_i[k_i(1-\dot\epsilon_i(t))-a_i-\ddot\epsilon_i(t)]}{(1-\dot\epsilon_i(t))^2}$$

及 $\digamma_i(t)=-k_i t+\int_{0}^{t}\frac{a_i}{1-\dot\epsilon_i(\theta)}d\theta$，$h_i=k_i-\zeta_i$、$\hat h_i=k_i-\hat\zeta_i$。三项 $J_{i0}$（含 $z_i$ 与脉冲初值）、$J_{i1}$（泄漏时滞积分项，含 $\nu_i$）、$J_{i2}$（连接权重与传输时滞积分项）分别被估计为（式 6–8）：

$$|J_{i0}|\le\hat\zeta_i\!\int_{t-\hat\epsilon_i}^{t}\!|\omega_i|+\;e^{h_i(t-t_k)}|\omega_i(t_k)|+\hat\zeta_i\!\int_{t_k-\hat\epsilon_i}^{t_k}\!|\omega_i|$$
$$|J_{i1}|\le\int_{t_k}^{t} e^{h_i(t-s)}(-\hat h_i+\eta_i)\hat\zeta_i\!\int_{s-\hat\epsilon_i}^{s}\!|\omega_i(\theta)|d\theta\,ds$$
$$|J_{i2}|\le\sum_j\int_{t_k}^{t} e^{h_i(t-s)}\big(|b_{ij}|F_j|\omega_j(s)|+|c_{ij}|F_j|\omega_j(s-\tau_{ij}(s))|\big)ds$$

**Theorem 2（同步判据）**：若 A1–A4 成立，则 (i) 对每个脉冲区间 $|ω_i(t)|\le μ_i\|\tilde\omega_{t_k}\|_d e^{-\lambda(t-t_k)}$；(ii) 在控制器 (4) 下主/从系统全局指数同步，且整体误差满足

$$\|\omega(t)\|\le\sqrt n\,\tilde\mu\,\|\tilde\omega_{t_0}\|_d\,e^{-qt},\qquad q=\lambda-\frac{\ln(\rho\tilde t\mu)}{\tilde t}>0$$

证明用反证法：设 $\tilde v$ 时刻首次突破包络 $T$，把式 6–8 代入，利用 $\int_{s-\hat\epsilon_i}^{s}e^{-\lambda(\theta-t_k)}d\theta=\mathcal l_i(\lambda)e^{-\lambda(s-t_k)}$ 与 $\Re$ 条件得 $|ω_{\tilde v}(T)|<\mu_{\tilde v}\|\tilde\omega_{t'}\|_d e^{-\lambda(T-t')}$，与突破假设矛盾，故 (i) 成立；再由脉冲时刻跳变估计 (14)–(18) 与脉冲间隔下界 A4 累积得到 (ii)。**关键技巧是 $e^{\digamma_i(t)}(\omega_i-z_i)$ 的积分变换**，把含 $\dot\epsilon_i,\ddot\epsilon_i$ 的时变泄漏时滞项吸收进 $\nu_i,z_i$，从而无需 LKF。

**推论**：当 $\epsilon_i(t)\equiv0,\ D_{ik}\equiv0$（无脉冲、无泄漏时滞），系统退化为经典时滞 CNN（式 20–22），得 Corollary 1（解的表达，式 23）与 Corollary 2（在 A1 下 $k_i=\mu_i^{l_i}$ 型增益保证同步的判据）。

---

## 四、动力学与实验指标

这是**同步控制理论论文**，不含密码学指标（NPCR/UACI/信息熵/密钥空间/NIST/耗时均为**不适用**，此处按任务要求显式标注缺失/不适用）。三例均为二维（$n=2$）CNN。

**例 1（含脉冲+泄漏时滞+传输时滞，验证 Theorem 2）**，参数（第 6 页图像核读）：

| 项 | 取值 |
|---|---|
| 激活/脉冲 | $f_i=\tanh(\cdot)$，$t_k-t_{k-1}=3$，$D_{ik}=0.1$ |
| 时滞 | $\sigma=0.1$，$\epsilon_i(t)=0.1\sin t+0.1$，$\tau_{ij}(t)=\frac{e^{t}}{e^{t}+1}$ |
| 自反馈/脉冲系数 | $a_1=a_2=1$，$\tilde a_1=\tilde a_2=1$ |
| 连接权 | $b_{11}=2.1,\ b_{21}=-5.1,\ b_{12}=-0.12,\ b_{22}=-3.2$；$c_{11}=-1.6,\ c_{21}=-0.2,\ c_{12}=-0.1,\ c_{22}=-2.4$ |
| 假设界 | $\check\epsilon_i=0,\hat\epsilon_i=0.2,\check\epsilon_i^d=-0.1,\hat\epsilon_i^d=0.1,\epsilon=0.1,\hat\tau_{ij}=1,F_i=1$ |
| 解不等式($\lambda=1$) | $l_1=-48.1003,\ l_2=-104.7942,\ \mu_1=5.0111,\ \mu_2=5.0143$；$k_1=-9.5987,\ k_2=-20.8989$ |
| 初值 | $\theta_1=0.1,\theta_2=0.3,\chi_1=\chi_2=2,\ s\in[-1,0]$ |

**最大 Lyapunov 指数（Remark 3，第 7 页图像核读）**：上述参数下**最大 LE = 0.2527 > 0**，判为混沌（Fig.5）；令 $\tau_{ij}(t)=h\cdot\frac{e^t}{e^t+1},\ h\in[0,1]$，最大 LE 随 $h$ 先降后升（$h\approx0.3$ 处约 $-0.08$，$h=1$ 处约 $0.21$），即标度因子决定混沌/非混沌。误差曲线 Fig.4 显示 $\omega_i\to0$。**仅给出最大 LE 单值，无完整 LE 谱、无 D_KY、无平衡点/分岔/吸引盆等动力学刻画**。

**例 2（无脉冲、无泄漏时滞，验证 Corollary 2 并与文献[38]对比）**，参数（第 7 页图像核读）：$f_i=\frac{|\cdot+1|+|\cdot-1|}{2}$，$\tau_{ij}=\frac{e^t}{e^t+1}$；$a_1=a_2=1$，$b_{11}=1+\frac4\pi,\ b_{12}=20,\ b_{21}=0.1,\ b_{22}=1+\frac\pi4$，$c_{11}=c_{22}\approx-1.3\frac{\sqrt{4\sqrt{2\pi}}}{2}$（根式细节以原式为准），$c_{12}=c_{21}=0.1$。$\lambda=1$ 解出 $l_1=-2.8989,\ l_2=-5.8660,\ \mu_1=1.0108,\ \mu_2=1.0013$，$k_1=-2.86786,\ k_2=-5.8582$；初值 $\theta_1=\theta_2=0.1,\chi_1=\chi_2=-0.3$。Fig.6 对比文献[38]的 Fig.7，误差在更短时间收敛到零，声称"同步性能提升"（**仅有图示定性对比，无收敛时间/衰减率数值表**）。

**例 3（保密通信）**：信号 $I(t)=\sin t,\ 0\le t\le30$；取 $T_0=15,\ S_1=S_2=10$，系统(25)/(27)参数同例 1。发射端按式(24)把 $I$ 扩频叠加到 $x_i$ 得 $m_i(t)$；接收端由同步的 $y_i$ 按式(26)解扩得 $\hat I_i$，最终 $\hat I=(\hat I_1+\hat I_2)/2$（式 28）。Fig.8–11 给出输入信号、变换信号、恢复信号与误差 $\hat I-I$ 曲线，定性表明方案可行。**无任何定量通信指标**（无 BER/SNR、无 NPCR/UACI、无抗截获/抗攻击分析、无恢复误差数值）。

---

## 五、不足（逐条，含评测缺口）

1. **判据保守且验证门槛高**：A3 要解一组耦合非线性不等式 $\Re_{i0}+\Re_{i1}+\Re_{i2}>0$，A4 又对脉冲间隔下界提出 $\tilde t>\ln(\rho\lambda\mu)/\lambda$ 的隐式约束；文中仅以 $\lambda=1$ 手工试算给出可行解，**无一般性可行域讨论、无 Conservatism 与既有 LKF 判据的数值比较**。
2. **动力学刻画严重不足**：全篇仅例 1 报一个最大 LE=0.2527（且是图读数），无完整 LE 谱、无分岔图/平衡点稳定性/吸引子结构，混沌"存在性"证据单薄；相对库中诸多给出双正 LE、D_KY、分岔与复杂度熵的论文，动力学深度浅。
3. **"首次"Claim 的边界偏窄**：只针对"脉冲+时变泄漏时滞+多时变传输时滞"这一特定组合宣称首次，与海量 CNN 同步文献的差异化更多在模型组合而非方法本质；方法（解的直接估计/积分不等式）并非全新。
4. **同步性能无定量指标**：例 2 仅以图形断言"比[38]收敛更快"，无收敛时间、衰减率 $q$、同步误差峰值等量化对比；A4 中的 $q$ 未在数值例中计算。
5. **保密通信方案很初步**：仅 $\sin t$ 单信号、$T_0=15$ 一处切换、$S_1=S_2=10$ 一组固定扩频增益；无 BER、无噪声信道、无抗攻击/抗参数摄动、无密钥空间与统计测试，与"secure communication"的密码学要求差距大。数据可得性声明写"The data that has been used is confidential"，结果难以复现核验。
6. **激活函数假设偏强**：A2 要求全局 Lipschitz 常数 $F_i$，对 tanh/分段线性适用，但排除了非 Lipschitz 或有界不连续激活， generality 受限。
7. **符号与排版瑕疵**：A1 的 $\epsilon_i$ 同时用于泄漏时滞函数与其二阶导上界，符号复用；$\Re_{i0}$ 定义中 $(1-\hat\epsilon_i\hat\zeta_i)$ 等量纲/括号在 PDF 提取中存在歧义，需对照原 PDF 谨慎引用；$B_{ik}$ 序列上界 $D$ 的定义跨行排版混乱。
8. **无硬件实现**：纯 MATLAB 数值仿真，无 FPGA/DSP 电路验证，与库内同期硬件实现类论文相比工程落地弱。

---

## 六、可借鉴之处

- **基于系统解的直接分析法**：把时变泄漏时滞项经 $z_i,\nu_i$ 变换吸收，用 $e^{\digamma_i(t)}(\omega_i-z_i)$ 积分估计代替 LKF，是规避 LKF 构造与降计算量的可迁移技巧，可用于本人时滞/脉冲系统的同步证明。
- $z_i(t)=\frac{a_i}{1-\dot\epsilon_i}\int_{t-\epsilon_i}^t\omega_i$ 这一"泄漏时滞状态重构"思路，对处理时变时滞自反馈项有通用价值。
- 用 $\mathcal l_i(\lambda)=\frac{e^{\lambda\hat\epsilon_i}-1}{\lambda}$ 把卷积型积分化为指数核，是统一估计各积分项的简洁记号。
- 同步判据设计成"若干简单不等式"、并给出无脉冲/无泄漏时滞的退化推论（Corollary），增强结果可读性与适用范围——写理论论文时的组织范式值得借鉴。
- 扩频系数在 $T_0$ 前后切换（$S_1/S_2$）的保密通信框架可作为后续做保密通信定量评测（BER/抗攻击）的骨架。

---

## 七、与知识库已有论文的关联

- **paper_029（FPGA 混沌神经网络同步实时实现）**：同属"CNN 同步"主线；029 偏硬件实时实现，本文偏纯理论判据，二者构成"理论判据—硬件落地"互补对读。
- **paper_051（复杂简化 Lorenz 系统动力学与同步）**：同为连续系统同步理论与仿真验证；051 给完整动力学+LE，本文仅单值最大 LE，可对比两者动力学刻画的充分性。
- **paper_115（离散忆阻异质 HNN 多企鹅/蚕形 + RM-DCSK 安全通信）**、**paper_117（离散忆阻超混沌映射多腔多结构 + RS-DCSK 安全通信）**、**paper_125（离散忆阻保守混沌映射 + 安全通信，TCYB）**：三篇均把混沌源用于 DCSK/扩频类保密通信，本文用"脉冲 CNN 同步 + 扩频"实现同类目标，是通信应用层面对位；但库内三篇给出 BER/SNR 定量，本文无，凸显本文评测缺口。
- **paper_012（冲击系统 Lyapunov 指数的计算）**：均涉及"冲击/脉冲（impulse/impact）"非光滑行为与 LE 计算，本文的脉冲跳变与最大 LE 图可与其对照（注意 012 是机械 impact，非控制脉冲，机理不同）。
- **paper_089（双神经网络异质耦合多涡卷系统）**、**paper_110（双忆阻耦合单向环网隐藏放电）**：同属神经网络耦合动力学网络，可作为同步判据未来施加的候选网络模型。
- **方法学对位点**：本文强调"不构造 LKF"，与库中大量依赖 LKF 的同步理论形成方法论对照，建议日后单独整理"CNN 同步方法谱系（LKF / 脉冲微分不等式 / 解的直接分析）"专题笔记。

---

## 八、入库与流程备注

- 编号 164（paper_001–164；046 历史重复一次故文件数=编号+1）。index.md 上次更新至 160（12-08），164<170，**本次不改 index.md**，下一整十节点 **170** 统一更新。
- 选文来源：2026-12-12 坚果云 API 核对当日新上传 0 篇（601 文件 / isTruncated=false），按规则(a)取 12-11 日志顺延队列队首 Chen 文出队；判重确认标题/作者/DOI 未入任何 `paper_*.md`、池内文件名唯一。
- 关键数值（例 1/2 参数、增益 $l,\mu,k$、最大 LE=0.2527）经 `pdftoppm` 第 6、7 页图像核读；本文无数据表格，故无 Table 数值项。
