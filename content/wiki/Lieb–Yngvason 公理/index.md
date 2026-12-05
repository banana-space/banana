---
title: Lieb–Yngvason 公理
categories: [统计物理]
navboxes: [统计物理]
---

在[[热力学]]中，**Lieb–Yngvason 公理**是[[热力学第二定律]]的一种[[公理化]]表述，
由 Elliott H. Lieb 和 Jakob Yngvason 提出 [@LiebYngvason1999]。
它只从“哪些状态可以经绝热过程相互转化”出发，推出[[熵]]的存在与唯一性。

大致来说，第二定律是说有些过程只能单向进行：
例如，用下落的重物带动搅拌器，可以使一杯水变热，
却不能让水变冷而把重物举起。
Lieb–Yngvason 公理把这种单向性记作状态之间的[[拟序集|预序]] $X \prec Y$，
读作“$Y$ 从 $X$ 绝热可达”，并要求它与系统的复合、缩放相容。
在这些条件下，熵就是把这一预序数值化的函数：
存在可加、广延的函数 $S$，使得对同一系统的状态 $X$、$Y$，有
\[
X \prec Y
\quad \Longleftrightarrow \quad
S (X) \leq S (Y) ,
\]
并且这样的 $S$ 在相差正比例因子和加法常数的意义下唯一。

这套理论不使用热量、热机或 Carnot 循环的概念。
[[温度]]也不是出发点，而是由熵对内能的偏导数定义的量。

## 公理

Lieb–Yngvason 公理分为三组。
A 系列公理要求绝热可达关系与系统的复合、缩放相容；
S 系列公理描述**简单系统**，即由内能和体积等坐标描述的系统；
T 系列公理描述两个简单系统之间的热接触。
其中 A1–A6 加上比较假设已足以构造熵，
其余公理则用于推出比较假设。

### 状态空间与绝热可达关系

Lieb–Yngvason 公理只考虑系统的平衡态。
系统之间可以复合，即把几个系统放在一起视为一个系统，
也可以缩放，即把物质的量变为原来的若干倍。

::: definition [状态空间] {@def:state-space}
每个热力学系统对应一个集合 $\Gamma$，称为它的**状态空间**，
其元素表示系统的平衡态。
状态空间之间有以下两种运算：

- **复合**：两个系统 $\Gamma_1$、$\Gamma_2$ 放在一起得到的系统称为**复合系统**，
  其状态空间为[[积集]] $\Gamma_1 \times \Gamma_2$。
  其中的状态 $(X_1, X_2)$ 表示两个子系统分别处于状态 $X_1$、$X_2$。

- **缩放**：对系统 $\Gamma$ 及实数 $t > 0$，
  把系统的物质的量和所有广延量同时变为 $t$ 倍、
  保持温度等强度量不变，得到的系统称为**缩放系统**，
  其状态空间记作 $t \Gamma$，其中与 $X \in \Gamma$ 对应的状态记作 $t X$。

缩放与复合满足自然的结合、交换和分配关系，
例如 $s (t X) = (st) X$、$t (X, Y) = (t X, t Y)$。
:::

复合系统的状态包含两个子系统尚未达到相互热平衡的状态。
例如，两份温度不同、彼此隔离的气体仍给出复合系统的一个状态。
复合也不表示混合物质；移去隔板后的系统需另行描述。

直观上，$Y$ 从 $X$ 绝热可达，是指存在一个过程，
借助辅助装置把系统从状态 $X$ 变为状态 $Y$，
而结束时辅助装置都回到原来的状态，
外界只可能留下一个重物高度的变化。
例如，搅拌、压缩、摩擦都可以是这样的过程。

::: definition [绝热可达关系] {@def:accessibility}
**绝热可达关系**是各状态空间的状态之间给定的关系 $\prec$。
若 $X \prec Y$，则称 $Y$ 从 $X$ **绝热可达**。
若 $X \prec Y$ 且 $Y \prec X$，则称 $X$ 与 $Y$ **绝热等价**，
记作 $X \sim_\mathrm{A} Y$。
若 $X \prec Y$ 但 $Y \not\prec X$，则记作 $X \prec\!\prec Y$。
:::

复合系统的绝热可达关系另行给定，并满足下面的 A3 等相容条件。
过程中允许子系统相互作用，但初、末态仍由两个子系统各自的平衡态表示。

### 一般公理

下面的公理要求绝热可达关系是预序，并且与复合、缩放相容。

::: definition (公理) [A1–A6] {@ax:order}
对任意系统的状态，绝热可达关系 $\prec$ 满足以下条件：

(A1) 自反性：$X \prec X$。

(A2) 传递性：若 $X \prec Y$ 且 $Y \prec Z$，则 $X \prec Z$。

(A3) 复合相容性：若 $X \prec X'$ 且 $Y \prec Y'$，则 $(X, Y) \prec (X', Y')$。

(A4) 缩放不变性：若 $X \prec Y$，则对任意 $t > 0$，有 $t X \prec t Y$。

(A5) 分割与重组：对 $0 < t < 1$，有 $X \sim_\mathrm{A} (t X, (1 - t) X)$。

(A6) 稳定性：若存在状态 $Z_0$、$Z_1$ 及趋于 $0$ 的正数列 $(\varepsilon_k)$，
     使得对每个 $k$ 都有 $(X, \varepsilon_k Z_0) \prec (Y, \varepsilon_k Z_1)$，
     则 $X \prec Y$。
:::

A6 是说，不能仅靠一个物质的量趋于零的辅助系统，
使原本不能实现的状态变化成为可能。
这些公理中的缩放和分割是宏观热力学的理想化。

A1–A6 并不保证任意两个状态都能比较，
即可能 $X$、$Y$ 之间两个方向都不能绝热到达。
能否比较是构造熵的关键：

::: definition [比较假设] {@def:comparison}
若状态空间 $\Gamma$ 中任意两个状态 $X$、$Y$ 都满足
$X \prec Y$ 或 $Y \prec X$，则称 $\Gamma$ 满足**比较假设**。
:::

@thm:entropy 假设所需的状态空间都满足比较假设。
对于简单系统及其复合，比较假设可以由下面的 A7、S 系列和 T 系列公理推出，
见 @thm:comparison。

### 简单系统

常见的热力学系统，例如一定量的气体，
其平衡态可以由内能和体积等坐标描述。
这样的系统称为简单系统。

::: definition [简单系统] {@def:simple}
**简单系统**是状态空间为 $\mathbb{R}^{n+1}$ 的非空[[凸集|凸]]开子集 $\Gamma$ 的系统，
其中 $n \geq 1$，其状态的坐标记作
\[
X = (U, V) = (U, V_1, \ldots, V_n) ,
\]
其中 $U$ 称为**[[内能]]**，$V_1, \ldots, V_n$ 称为**功坐标**。
缩放系统 $t \Gamma$ 中的状态 $t X$ 的坐标为 $(t U, t V)$。
:::

内能的物理意义以[[热力学第一定律]]为基础：
在辅助装置全部复原的过程中，内能的增加量等于重物输出的净功。
功坐标则是体积、总磁矩等广延量。

由于 $\Gamma$ 是凸集，对 $X, Y \in \Gamma$ 及 $0 \leq t \leq 1$，
坐标的凸组合
\[
t X + (1 - t) Y
= (t U_X + (1 - t) U_Y, \, t V_X + (1 - t) V_Y)
\]
仍属于 $\Gamma$。
下面的公理是说，把物质的量分别为 $t$、$1 - t$ 的两份系统合在一起，
总可以绝热地得到这一凸组合。
例如，抽去两份同种气体之间的隔板，让它们混合并达到平衡即可。

::: definition (公理) [A7]
对简单系统的状态空间 $\Gamma$、$X, Y \in \Gamma$ 及 $0 < t < 1$，有
\[
(t X, (1 - t) Y) \prec t X + (1 - t) Y ,
\]
其中左边是复合系统 $t \Gamma \times (1 - t) \Gamma$ 中的状态，
右边是 $\Gamma$ 中的凸组合。
:::

对 $X \in \Gamma$，称
\[
A_X = \{ Y \in \Gamma \mid X \prec Y \}
\]
为 $X$ 的**前向可达区域**，记 $\partial A_X$ 为它在 $\Gamma$ 中的边界。
对于气体，$A_X$ 就是从 $X$ 出发，经过压缩、膨胀、搅拌等过程能够到达的状态的全体。
简单系统还满足以下公理 [@LiebYngvason1999, 第 III.A–B 节]。

::: definition (公理) [S1–S3] {@ax:simple}
对简单系统的状态空间 $\Gamma \subset \mathbb{R}^{n+1}$ 及 $X = (U_X, V_X) \in \Gamma$，要求：

(S1) 不可逆性：存在 $Y \in \Gamma$，使得 $X \prec\!\prec Y$。

(S2) Lipschitz 切平面：$A_X$ 在 $X$ 处有唯一的支撑超平面，且它可以写成
     \[
     \Pi_X = \biggl\{ (U, V) \in \mathbb{R}^{n+1} \biggm|
     U - U_X + \sum_{i=1}^n P_i (X) \, (V_i - V_{X, i}) = 0 \biggr\} ,
     \]
     其中每个 $P_i \colon \Gamma \to \mathbb{R}$ 都是局部 Lipschitz 连续函数。

(S3) 边界的连通性：$\partial A_X$ 是[[道路连通空间|道路连通]]的。
:::

这里，支撑超平面是指 $A_X$ 全部位于 $\Pi_X$ 的某一侧。
S2 中 $U$ 的系数可以取为 $1$，表示支撑超平面不平行于 $U$ 轴，
即它关于功坐标的斜率有限。
函数 $P_i$ 称为**广义压强**；
只有体积一个功坐标时，$P_1$ 就是通常的[[压强]] $p$。

### 热接触

要比较不同系统的状态，例如判断两个系统何时处于热平衡，
还需要描述两个简单系统通过热接触交换能量的过程。

设 $\Gamma_i \subset \mathbb{R}^{n_i + 1}$（$i = 1, 2$）是简单系统的状态空间，
将其中的状态写成 $X_i = (U_i, V^{(i)})$，其中 $V^{(i)} \in \mathbb{R}^{n_i}$。
让两个系统接触并交换能量，同时保持各自的功坐标不变，
得到的系统只记得总能量与各自的功坐标。
因此，我们称
\[
\Delta_{12} =
\{ (U_1 + U_2, V^{(1)}, V^{(2)}) \mid (U_i, V^{(i)}) \in \Gamma_i, \ i = 1, 2 \}
\]
为 $\Gamma_1$ 与 $\Gamma_2$ 的**热结合**，
并记 $\phi_{12} \colon \Gamma_1 \times \Gamma_2 \to \Delta_{12}$ 为忘记能量分配的映射
\[
\phi_{12} (X_1, X_2) = (U_1 + U_2, V^{(1)}, V^{(2)}) .
\]

直观上，若两个系统接触之后什么也不会发生，即接触这一过程可逆，
则它们处于热平衡：

::: definition [热平衡] {@def:thermal-equilibrium}
设 $\Gamma_1$、$\Gamma_2$ 是简单系统的状态空间，
且 $\Delta_{12}$ 是某个简单系统的状态空间（见下面的 T1）。
若 $X_1 \in \Gamma_1$、$X_2 \in \Gamma_2$ 满足
\[
(X_1, X_2) \sim_\mathrm{A} \phi_{12} (X_1, X_2) ,
\]
则称 $X_1$ 与 $X_2$ 处于**[[热平衡]]**，记作 $X_1 \sim_\mathrm{T} X_2$。
:::

热接触的公理如下 [@LiebYngvason1999, 第 IV.A 节]。

::: definition (公理) [T1–T5] {@ax:thermal}
对任意简单系统的状态空间 $\Gamma$、$\Gamma_1$、$\Gamma_2$，要求：

(T1) 热接触：$\Delta_{12}$ 是某个简单系统的状态空间，
     且对任意 $X_1 \in \Gamma_1$、$X_2 \in \Gamma_2$，
     有 $(X_1, X_2) \prec \phi_{12} (X_1, X_2)$。

(T2) 热分割：对任意 $Z = (U, V^{(1)}, V^{(2)}) \in \Delta_{12}$，
     存在 $(U_i, V^{(i)}) \in \Gamma_i$，使得 $U_1 + U_2 = U$，且
     \[
     Z \sim_\mathrm{A} ((U_1, V^{(1)}), (U_2, V^{(2)})) .
     \]
     此外，对任意 $(U, V) \in \Gamma$ 及 $0 < t < 1$，有
     \[
     (U, (1 - t) V, t V)
     \sim_\mathrm{A} (((1 - t) U, (1 - t) V), (t U, t V)) ,
     \]
     其中左边是 $(1 - t) \Gamma$ 与 $t \Gamma$ 的热结合中的状态，
     右边是 $(1 - t) \Gamma \times t \Gamma$ 中的状态。

(T3) 热力学第零定律：对任意三个简单系统的状态 $X$、$Y$、$Z$，
     若 $X \sim_\mathrm{T} Y$ 且 $Y \sim_\mathrm{T} Z$，则 $X \sim_\mathrm{T} Z$。

(T4) 横截性：对任意 $X \in \Gamma$，存在 $X_0, X_1 \in \Gamma$，
     使得 $X_0 \sim_\mathrm{T} X_1$，且 $X_0 \prec\!\prec X \prec\!\prec X_1$。

(T5) 共同的温度范围：记 $\rho (U, V) = V$ 为功坐标的投影。
     对任意 $X \in \Gamma_1$ 及 $v \in \rho (\Gamma_2)$，
     存在 $Y \in \Gamma_2$，使得 $\rho (Y) = v$，且 $X \sim_\mathrm{T} Y$。
:::

T4 是说，在经过每个状态的绝热面两侧，都有彼此热平衡的状态；
T5 是说，任意两个简单系统的温度范围相同。

## 熵

Lieb–Yngvason 公理的主要结论是，
绝热可达关系可以完全由一个实值函数刻画，即熵。

::: definition [熵函数] {@def:entropy}
设一族系统对复合与缩放封闭。
若这些系统的状态上的实值函数 $S$ 满足：

- **单调性**：对同一状态空间中的状态 $X$、$Y$，有
  \[
  X \prec Y
  \quad \Longleftrightarrow \quad
  S (X) \leq S (Y) ,
  \]

- **可加性**与**广延性**：
  \[
  S (X, Y) = S (X) + S (Y) , \qquad
  S (t X) = t S (X) ,
  \]

则称 $S$ 为这族系统的**熵函数**。
:::

可加性要求不同系统的熵使用协调的尺度。

下面的定理是说，对于一个系统，只要比较假设成立，
A1–A6 就足以构造熵，并且熵在相差正仿射变换的意义下唯一。

::: theorem [单个系统的熵定理] {@thm:entropy}
设 $\Gamma$ 是状态空间，关系 $\prec$ 定义在所有形如
$t_1 \Gamma \times \cdots \times t_k \Gamma$ 的状态空间上，
满足 A1–A6，且这些状态空间都满足比较假设。
则存在函数 $S_\Gamma \colon \Gamma \to \mathbb{R}$，
使得对 $X_i, Y_j \in \Gamma$ 及满足 $\sum_i t_i = \sum_j s_j$ 的正数 $t_i$、$s_j$，有
\[
(t_1 X_1, \ldots, t_k X_k) \prec (s_1 Y_1, \ldots, s_m Y_m)
\quad \Longleftrightarrow \quad
\sum_{i=1}^k t_i S_\Gamma (X_i) \leq \sum_{j=1}^m s_j S_\Gamma (Y_j) .
\]
若存在 $X_0, X_1 \in \Gamma$ 使得 $X_0 \prec\!\prec X_1$，
则这样的函数在相差变换 $S_\Gamma \mapsto a S_\Gamma + b$（$a > 0$）的意义下唯一
[@LiebYngvason1999, 定理 2.2–2.3]。
:::

下面的定理是这套理论的核心：
对于由简单系统组成的复合系统，比较假设不必作为假设，
而可以由前面的公理推出。

::: theorem [复合系统中比较假设的推导] {@thm:comparison}
对所考虑的简单系统、它们的缩放系统及热结合，
假设 A1–A7、S1–S3 和 T1–T4 成立。
则任意有限个简单系统的缩放系统的复合都满足比较假设。
因此，存在这些系统上的熵函数，
它在相差一个共同的正比例因子及每个简单系统各自的加法常数的意义下唯一
[@LiebYngvason1999, 定理 4.8]。
:::

## 温度与广义压强

在这套理论中，温度不是出发点，而是由熵导出的量。
在 A1–A7、S1–S3 及 T1–T5 下，可以证明简单系统的熵是连续可微的
[@LiebYngvason1999, 定理 5.1–5.3]，
从而可以用熵的偏导数定义温度。

::: definition [温度] {@def:temperature}
设简单系统的熵 $S (U, V)$ 连续可微，且 $\partial S / \partial U > 0$。
状态 $X$ 的**绝对温度** $T (X)$ 定义为
\[
\frac{1}{T (X)} = \biggl( \frac{\partial S}{\partial U} \biggr)_V (X) ,
\]
其中下标 $V$ 表示保持所有功坐标不变。
:::

S2 中的广义压强也可以用熵的偏导数表示
[@LiebYngvason1999, 第 V.A 节]：
\[
P_i = T \biggl( \frac{\partial S}{\partial V_i} \biggr)_{U, V_{j \neq i}} .
\]
由此得到平衡态的微分关系
\[
dU = T \, dS - \sum_i P_i \, dV_i .
\]

热量与功由过程给定，不是状态空间上的函数。
对于可逆的准静态过程，系统吸收的热量的微分为 $\delta Q_\mathrm{rev} = T \, dS$，
系统对外做功的微分为 $\delta W_\mathrm{rev} = \sum_i P_i \, dV_i$。

## 例子

::: example [定热容理想气体]
设系统是 $n$ 摩尔的[[理想气体]]，物质的量和组成固定，
摩尔定容热容为常数 $c_V > 0$，并选取内能零点使得 $U = n c_V T$。
它的状态空间为
\[
\Gamma_n = \{ (U, V) \mid U > 0, \ V > 0 \} ,
\]
其中记号 $\Gamma_n$ 标明了物质的量，
因此缩放系统 $t \Gamma_n$ 就是 $\Gamma_{tn}$。
熵可以写成
\[
S (U, V; n) =
n c_V \log \frac{U}{n u_*}
+ n R \log \frac{V}{n v_*}
+ n s_* ,
\]
其中 $R$ 是摩尔气体常数，$u_* > 0$、$v_* > 0$ 是参考摩尔内能、
参考摩尔体积，$s_*$ 是参考摩尔熵。
由偏导数得到
\[
T = \frac{U}{n c_V} , \qquad
p = \frac{n R T}{V} .
\]
把 $U$、$V$、$n$ 同时放大 $t$ 倍，熵也放大 $t$ 倍，
温度和压强则保持不变。
固定 $n$ 时，可逆绝热线满足
\[
U V^{R / c_V} = \text{常数} .
\]
等熵线上的不同状态绝热等价，
因此 $X \sim_\mathrm{A} Y$ 并不意味着 $X = Y$。
:::

::: example [有热容的理想弹性链]
考虑由 $N$ 个长度为 $b$、可自由转动的链段组成的[[弹性链]]，
一端固定，另一端沿固定方向拉伸。
以端到端距离 $L$ 为功坐标；链的轮廓长 $N b$ 保持不变。
固定链段数 $N$，在小伸长区域取状态空间
\[
\Gamma_N = \{ (U, L) \mid U > 0, \ 0 < L < \eta N b \} ,
\]
其中 $0 < \eta \ll 1$ 为固定常数。
给链加入提供热容的内部自由度，采用如下宏观熵函数：
\[
S (U, L; N) =
N c \log \frac{U}{N u_*}
- \frac{3 k_\mathrm{B} L^2}{2 N b^2}
+ N s_* .
\]
这里 $c > 0$ 是常数，$u_* > 0$、$s_*$ 分别为参考单链段内能和熵，
$k_\mathrm{B}$ 为 [[Boltzmann 常数]]。
第一项描述内部自由度的热贡献，第二项是链在小伸长近似下的构型熵：
端点分离越远，可实现该伸长的构型越少。
这一小伸长近似及其力学关系见 [@RubinsteinColby2003, 第 2.6 节]。

由熵对内能的偏导数得到温度：
\[
\frac{1}{T} =
\biggl( \frac{\partial S}{\partial U} \biggr)_L
= \frac{N c}{U} , \qquad
T = \frac{U}{N c} .
\]
因此固定 $L$ 时的[[热容]]为 $C_L = (\partial U / \partial T)_L = N c > 0$。
记外界沿增大 $L$ 的方向施加的拉力为 $\tau$，则
\[
\tau =
- T \biggl( \frac{\partial S}{\partial L} \biggr)_U
= \frac{3 k_\mathrm{B} T}{N b^2} L , \qquad
dU = T \, dS + \tau \, dL .
\]
在本文的广义压强记号下，$P_L = -\tau$。
固定 $L$ 时，拉力随温度升高而增大。
在固定温度下，这种链表现为线性弹簧，
其回复力来自构型熵的减少，称为[[熵弹性]]。
通常金属弹簧的回复力主要来自材料变形时增加的弹性内能；
本例的理想链在固定温度下内能不随 $L$ 改变。
可逆绝热拉伸满足 $dS = 0$，从而 $dU = \tau \, dL > 0$，温度随之升高。

```tikz {caption="弹性链的拉伸示意图。$L$ 为端到端距离，链的轮廓长为 $N b$；折线未按比例绘制。"}
\begin{tikzpicture}[x=1cm,y=1cm]
  \coordinate (A) at (0,0);
  \coordinate (B) at (4.4,0);
  \draw[thick] (0,-0.6) -- (0,0.85);
  \draw (-0.18,-0.55) -- (0,-0.37);
  \draw (-0.18,-0.2) -- (0,-0.02);
  \draw (-0.18,0.15) -- (0,0.33);
  \draw (-0.18,0.5) -- (0,0.68);
  \node[left] at (-0.25,0.2) {固定端};
  \draw[thick]
    (A) -- node[midway,above,sloped] {$b$}
    (0.6,0.5) -- (1.2,0) -- (1.8,0.5);
  \draw[densely dashed] (1.8,0.5) -- (2.6,0.5);
  \draw[thick]
    (2.6,0.5) -- (3.2,0) -- (3.8,0.5) -- (B);
  \node at (2.2,1.05) {$N$ 个链段（中间省略）};
  \draw[fill=black] (A) circle (0.035);
  \draw[fill=black] (B) circle (0.035);
  \draw[->,thick] (B) -- (5.6,0)
    node[midway,above] {外力 $\tau$};
  \draw[dashed] (0,-0.6) -- (0,-1);
  \draw[dashed] (B) -- (4.4,-1);
  \draw[<->] (0,-0.85) -- (4.4,-0.85)
    node[midway,below] {$L$};
  \draw[->] (4.8,-0.55) -- (5.6,-0.55)
    node[right] {$x$};
\end{tikzpicture}
```

把 $U$、$L$、$N$ 同时放大 $t$ 倍，熵也放大 $t$ 倍，
温度与拉力保持不变。
这里的缩放保持每个链段的平均伸长 $L / N$ 不变，
可以理解为把相同状态的链沿拉伸方向串接。
:::

::: example [磁体]
固定磁体的体积和粒子数，沿均匀外场方向的总[[磁矩]] $M$ 可以作为功坐标。
这里 $M$ 是广延量，与单位体积的磁矩不同。
采用把样品与外场的相互场能计入系统能量的约定，
并保留晶格的热自由度，以 $U$ 记此约定下的内能。
设熵为 $S (U, M)$，则温度与共轭的[[磁场]]变量 $\mathcal{B}$ 满足
\[
\frac{1}{T} = \biggl( \frac{\partial S}{\partial U} \biggr)_M , \qquad
\mathcal{B} = - T \biggl( \frac{\partial S}{\partial M} \biggr)_U , \qquad
dU = T \, dS + \mathcal{B} \, dM .
\]
因此对应的广义压强为 $P_M = -\mathcal{B}$。
这一磁功约定见 [@BarrettMacdonald1999, 式 (1)–(4)]。
:::

::: example [两个系统的热平衡]
设两个简单系统的状态空间分别为 $\Gamma_1$、$\Gamma_2$，
在包含它们、对复合与缩放封闭的系统族上取定熵函数 $S$。
记 $S_i = S |_{\Gamma_i}$，则由可加性，复合系统
$\Gamma_1 \times \Gamma_2$ 的熵为
\[
S (X_1, X_2) = S_1 (X_1) + S_2 (X_2) .
\]
将两个子系统置于绝热刚性外壳内，只允许相互交换能量。
固定各子系统的物质的量、总能量 $U$ 和功坐标 $V^{(1)}$、$V^{(2)}$，
在 T1、T2 和熵的凹性成立时，热平衡由函数
\[
u \longmapsto S_1 (u, V^{(1)}) + S_2 (U - u, V^{(2)})
\]
的最大值描述 [@LiebYngvason1999, 定理 4.3]。
若最大值在允许区间的内部取得，且两个熵函数可微，则
\[
\frac{1}{T_1} = \frac{1}{T_2} .
\]
这说明温度相等是熵的极值条件；
熵的凹性使这一驻点成为全局最大值点。
:::

## 参考文献

```bibliography
LiebYngvason1999:
  type: article
  author: [Elliott H. Lieb, Jakob Yngvason]
  title: The physics and mathematics of the second law of thermodynamics
  journaltitle: Physics Reports
  volume: 310
  number: 1
  year: 1999
  pages: 1--96
  doi: '10.1016/S0370-1573(98)00082-9'
  arxiv: 'cond-mat/9708200'

RubinsteinColby2003:
  type: book
  author: [Michael Rubinstein, Ralph H. Colby]
  title: Polymer Physics
  year: 2003
  publisher: Oxford University Press

BarrettMacdonald1999:
  type: article
  author: [Martin Barrett, Alan Macdonald]
  title: The Form of Magnetic Work in a Fundamental Thermodynamic Equation for a Paramagnet
  journaltitle: American Journal of Physics
  volume: 67
  year: 1999
  pages: 613--615
  doi: '10.1119/1.19332'
  url: https://www.faculty.luther.edu/~macdonal/Paramag.pdf
```

```terms
Lieb–Yngvason 公理:
  en: Lieb–Yngvason axioms
绝热可达:
  en: adiabatic accessibility
比较假设:
  en: comparison hypothesis
简单系统:
  en: simple system
广延性:
  en: extensivity
功坐标:
  en: work coordinate
前向可达区域:
  en: forward sector
广义压强:
  en: generalized pressure
热结合:
  en: thermal join
```
