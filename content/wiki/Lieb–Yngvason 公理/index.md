---
title: Lieb–Yngvason 公理
categories: [热力学]
navboxes: [热力学与统计力学]
---

在[[热力学]]中，**Lieb–Yngvason 公理**
由 Elliott H. Lieb 和 Jakob Yngvason 建立 [@LiebYngvason1999]，
是一种热力学的[[公理化]]描述。

大致来说，这套公理系统包含以下三组公理：

- 状态空间与绝热可达性（A 系列）：热力学系统的全体平衡态构成一个状态空间，
  绝热可达关系则是其上的[[二元关系]]，描述一种状态能否在绝热过程中变成另一种。

- 简单系统 (S 系列)：简单系统的状态空间构成 [[Euclid 空间]]的子集，
  满足一些好的拓扑性质。此空间的每个坐标预先给定，表示内能等物理量。

- 热接触（T 系列）：描述两个简单系统在热接触下的行为，例如它们何时热平衡。

在这套公理下，可证明在状态空间上存在唯一的实数值函数 $S$，
满足线性等约束，且绝热可达当且仅当熵不减少。
其它物理量（如温度、压强）则由熵对简单系统的各个坐标的偏导数定义。

## 公理

### 状态空间与复合系统

::: definition* (基本结构) [系统与状态]
每个热力学系统对应一个集合 $\Gamma$，称为它的**状态空间**，
其元素 $X\in\Gamma$ 表示系统的平衡态。
:::

::: definition [复合系统] {@def:compound}
设两个系统的状态空间分别为 $\Gamma_1$、$\Gamma_2$。
将它们作为整体得到的系统称为**复合系统**，其状态空间为[[积集]]
\[
\Gamma=\Gamma_1\times\Gamma_2.
\]
复合态 $(X_1,X_2)\in\Gamma$ 表示两个子系统分别处于
$X_1\in\Gamma_1$、$X_2\in\Gamma_2$。
:::

这里的乘积包含两个子系统尚未达到相互热平衡的状态。
例如，两个温度不同、彼此隔离的平衡态气体仍给出乘积空间中的一点。
复合系统的绝热可达关系另行给定，并满足 A3 等相容条件；
过程允许子系统相互作用，初、末态仍由各自平衡态组成的有序对表示。
复合也不表示混合物质；移去隔板后的系统需另行描述。

::: definition* (基本结构) [缩放系统]
对系统 $\Gamma$ 及 $t>0$，给定**缩放系统**的状态空间 $t\Gamma$ 及其状态 $tX$，
表示把系统的物质量和所有广延量同时扩大为 $t$ 倍，
保持温度等强度量不变。
缩放与复合满足自然的结合、交换和分配关系，
例如 $s(tX)=(st)X$、$t(X,Y)=(tX,tY)$。
:::

::: definition* (基本结构) [绝热可达关系]
在这些状态空间的状态之间给定关系 $\prec$。
全文统一用 $\prec$ 表示绝热可达关系，不另加下标。
$X\prec Y$ 称为 $Y$ 从 $X$ **绝热可达**。
记
\[
X\sim_{\mathrm A}Y
\quad\Longleftrightarrow\quad
X\prec Y\ \text{且}\ Y\prec X,
\]
并以 $X\prec\!\prec Y$ 表示 $X\prec Y$ 而 $Y\not\prec X$。
:::

这里绝热可达的物理意义是：允许借助辅助装置实现状态变化，最终所有辅助装置回到原态，
外界只可能留下重物高度的变化。

### 可达关系的公理

::: definition* (公理) [A1–A6] {@ax:order}
对各系统及其复合、缩放系统，要求 $\prec$ 满足以下条件。

1. **A1，自反性。** $X\prec X$。
2. **A2，传递性。** $X\prec Y$ 且 $Y\prec Z$ 蕴涵 $X\prec Z$。
3. **A3，复合相容性。** $X\prec X'$ 且 $Y\prec Y'$ 蕴涵
   $(X,Y)\prec(X',Y')$。
4. **A4，缩放不变性。** $X\prec Y$ 蕴涵 $tX\prec tY$，其中 $t>0$。
5. **A5，分割与重组。** 对 $0<t<1$，
   \[
   X\sim_{\mathrm A}\bigl(tX,(1-t)X\bigr).
   \]
6. **A6，稳定性。** 若固定的状态 $Z_0$、$Z_1$ 及某列
   $\varepsilon_k>0$、$\varepsilon_k\to0$ 满足
   \[
   (X,\varepsilon_k Z_0)\prec(Y,\varepsilon_k Z_1),
   \]
   则 $X\prec Y$。
:::

A6 表示，不能仅靠一个物质量趋于零的辅助系统，
使原本不能实现的状态变化成为可能。
这些公理中的缩放和分割是宏观热力学的理想化。

::: definition* (条件) [比较假设] {@cond:comparison}
若状态空间 $\Gamma$ 中任意两态 $X$、$Y$ 满足
$X\prec Y$ 或 $Y\prec X$，则称它满足**比较假设**。
:::

熵定理对状态空间的全部有限缩放乘积施加比较假设。
对于简单系统，可以加入 A7、S 系列及热接触公理，
从这些条件推出复合系统中的比较假设，见 @thm:comparison。

### 简单系统与凸组合

在简单系统中，还要指定一组坐标，表示内能和体积等物理量。

::: definition* (基本结构) [简单系统]
**简单系统**的状态空间是非空[[凸集|凸开集]]
$\Gamma\subset\mathbb R^{n+1}$，其中 $n\geq1$。
其坐标预先指定
\[
X=(U,V_1,\ldots,V_n)=(U,V),
\]
由**[[内能]]** $U$ 与**功变量** $V_1,\ldots,V_n$ 给出，
后者也称**功坐标**。
缩放系统中的态 $tX$ 以 $(tU,tV)$ 为坐标。
:::

这里，内能的物理意义以[[热力学第一定律]]为基础：
在辅助装置全部复原的操作中，内能增加量等于重物输出的净功。
功坐标则是体积、总磁矩等广延变量。

对于 $X=(U_X,V_X)$、$Y=(U_Y,V_Y)\in\Gamma$ 和 $0\leq t\leq1$，
定义 $\Gamma$ 中的**凸组合**为坐标空间中的点
\[
tX+(1-t)Y
:=\bigl(tU_X+(1-t)U_Y,\ tV_X+(1-t)V_Y\bigr).
\]
体积等功坐标逐项作同样的线性组合；$\Gamma$ 的凸性保证结果仍属于 $\Gamma$。
这项运算使用模型指定的仿射结构。

::: definition* (公理) [A7，凸组合]
对 $X,Y\in\Gamma$ 和 $0<t<1$，要求
\[
(tX,(1-t)Y)\prec tX+(1-t)Y.
\]
右边是刚定义的 $\Gamma$ 中的凸组合，
左边则是 $t\Gamma\times(1-t)\Gamma$ 中的复合态。
:::

### 简单系统的公理

对 $X\in\Gamma$，定义其**前向可达区域**为
\[
A_X=\{Y\in\Gamma\mid X\prec Y\}.
\]
记 $\partial_\Gamma A_X$ 为它在 $\Gamma$ 中的相对边界。
在 A1–A7 之外，简单系统还要求以下条件
[@LiebYngvason1999, 第 III.A–B 节]。

::: definition* (公理) [S1–S3] {@ax:simple}
1. **S1，不可逆性。** 对每个 $X\in\Gamma$，存在 $Y\in\Gamma$，
   使 $X\prec\!\prec Y$。
2. **S2，切平面的局部 Lipschitz 正则性。**
   对每个 $X=(U_X,V_X)\in\Gamma$，$A_X$ 在 $X$ 处有唯一的支撑超平面
   \[
   \Pi_X=\left\{(U,V)\in\mathbb R^{n+1}\;\middle|\;
   U-U_X+\sum_{i=1}^nP_i(X)(V_i-V_{X,i})=0\right\}.
   \]
   每个 $P_i\colon\Gamma\to\mathbb R$ 都是有限值的局部 Lipschitz 连续函数。
   支撑是指 $A_X$ 全部位于 $\Pi_X$ 的某一侧；
   不预设 $P_i$ 的符号，也不预设是哪一侧。
3. **S3，可达区域边界的弧连通性。**
   对每个 $X\in\Gamma$，$\partial_\Gamma A_X$ 弧连通。
:::

S2 中 $U$ 项的系数能取为 $1$，表示支撑超平面不包含能量方向，
从而功坐标方向的斜率有限。
$P_i$ 称为**广义压强**；只有体积一个功坐标时，$P_1$ 就是通常的压强 $p$。

### 热接触的公理

设 $\Gamma_i\subset\mathbb R^{n_i+1}$ 是简单系统的状态空间，
写 $X_i=(U_i,V^{(i)})$，其中 $V^{(i)}\in\mathbb R^{n_i}$。
两个系统的**热结合**使用一个总能量坐标和各自的功坐标，其状态空间为
\[
\Delta_{12}=\bigl\{(U_1+U_2,V^{(1)},V^{(2)})
\mid (U_i,V^{(i)})\in\Gamma_i,\ i=1,2\bigr\}.
\]
记 $\phi_{12}\colon\Gamma_1\times\Gamma_2\to\Delta_{12}$ 为映射
\[
\phi_{12}(X_1,X_2)=(U_1+U_2,V^{(1)},V^{(2)}).
\]
它忘去能量在两个子系统之间的分配，只保留总能量与功坐标。
这表示在保持各自功变量不变的条件下让两个子系统接触并交换能量。
因而功变量的选取也必须与模型指定的热接触操作相容。
一旦给定下面 T1 所要求的热结合系统，就定义**热平衡关系**
\[
X_1\sim_{\mathrm T}X_2
\quad\Longleftrightarrow\quad
(X_1,X_2)\sim_{\mathrm A}\phi_{12}(X_1,X_2).
\]
热接触公理对所考虑的全部简单系统及其缩放系统施加以下要求
[@LiebYngvason1999, 第 IV.A 节]。

::: definition* (公理) [T1–T5] {@ax:thermal}
1. **T1，热接触。** 对任意两个简单系统 $\Gamma_1$、$\Gamma_2$，
   存在以 $\Delta_{12}$ 为状态空间的另一个简单系统；
   对所有 $X_i\in\Gamma_i$，要求
   \[
   (X_1,X_2)\prec\phi_{12}(X_1,X_2).
   \]
2. **T2，热分割。** 对每个 $Z=(U,V^{(1)},V^{(2)})\in\Delta_{12}$，
   存在 $(U_i,V^{(i)})\in\Gamma_i$，满足 $U_1+U_2=U$ 且
   \[
   Z\sim_{\mathrm A}\bigl((U_1,V^{(1)}),(U_2,V^{(2)})\bigr).
   \]
   此外，对任意简单系统 $\Gamma$、$(U,V)\in\Gamma$ 及 $0<t<1$，
   还要求按原态比例分配能量的分割满足
   \[
   (U,(1-t)V,tV)
   \sim_{\mathrm A}\bigl(((1-t)U,(1-t)V),(tU,tV)\bigr).
   \]
   左边属于 $(1-t)\Gamma$ 与 $t\Gamma$ 的热结合空间，
   右边属于 $(1-t)\Gamma\times t\Gamma$。
3. **T3，热力学第零定律。** 对分别属于任意三个简单系统的态 $X,Y,Z$，
   $X\sim_{\mathrm T}Y$ 且 $Y\sim_{\mathrm T}Z$ 蕴涵 $X\sim_{\mathrm T}Z$。
4. **T4，横截性。** 对每个简单系统 $\Gamma$ 和每个 $X\in\Gamma$，
   存在同一空间中的 $X_0,X_1\in\Gamma$，使
   \[
   X_0\sim_{\mathrm T}X_1,
   \qquad X_0\prec\!\prec X\prec\!\prec X_1.
   \]
5. **T5，共同的温度范围。** 对任意两个简单系统 $\Gamma_1$、$\Gamma_2$，
   令 $\rho_2(U,V)=V$ 为 $\Gamma_2$ 的功坐标投影。
   对每个 $X\in\Gamma_1$ 及每个 $v\in\rho_2(\Gamma_2)$，
   存在 $Y\in\Gamma_2$，满足
   \[
   \rho_2(Y)=v,\qquad X\sim_{\mathrm T}Y.
   \]
:::

## 物理量 ##

对简单系统，内能、体积等物理量已事先指定，
以下给出熵、温度、压强等物理量在这套公理系统下的定义。

### 熵

::: definition [熵函数] {@def:entropy}
设一族系统对复合与缩放封闭。
若实值函数 $S$ 对同一状态空间中的态满足
\[
X\prec Y\quad\Longleftrightarrow\quad S(X)\leq S(Y),
\]
并且满足**可加性**与**广延性**
\[
S(X,Y)=S(X)+S(Y),\qquad S(tX)=tS(X),
\]
则称 $S$ 为这族系统的**熵函数**。
:::

复合系统允许子系统交换能量，可加性使不同系统的熵使用协调的尺度。
熵函数的存在与唯一性由后面的熵定理保证。

### 温度与其他物理量

在 A1–A7、S1–S3 及 T1–T5 下，可以证明熵的连续可微性
[@LiebYngvason1999, 定理 5.1–5.3]。
从而用熵对各个坐标的偏导数定义物理量。

::: definition [温度与广义压强]
设熵 $S(U,V)$ 连续可微，且固定功变量时的能量偏导数为正。
态 $X$ 的**绝对温度** $T(X)$ 定义为
\[
\frac1{T(X)}=\left(\frac{\partial S}{\partial U}\right)_V(X).
\]
下标 $V$ 表示在简单系统的定义中已指定的全部物理功变量保持不变。

**广义压强** $P_i$ 则由温度和熵对其它变量的偏导数定义。
\[
P_i=T\left(\frac{\partial S}{\partial V_i}\right)_{U,V_{j\ne i}},
\qquad dU=T\,dS-\sum_iP_i\,dV_i.
\]
:::

由此给出平衡态微分关系
\[
\qquad dU=T\,dS-\sum_iP_i\,dV_i.
\]
热量与功由过程给定，不是状态空间上的函数。
对于可逆准静态过程，系统吸收的热量微分为
$\delta Q_{\mathrm{rev}}=T\,dS$，
系统对外做功的微分为 $\delta W_{\mathrm{rev}}=\sum_iP_i\,dV_i$。

对于只有体积功的简单系统，[[热力学势]]是由状态函数组成的新函数，
例如焓 $H=U+pV$、Helmholtz 自由能 $F=U-TS$、
Gibbs 自由能 $G=U-TS+pV$。
在相应变量可作局部坐标的区域，
它们分别适合使用 $(S,p)$、$(T,V)$、$(T,p)$ 描述状态；例如
\[
dF=-S\,dT-p\,dV.
\]
相应的几何解释见[[热力学的切触几何描述]]。

## 例子

::: example [定热容理想气体]
设系统是 $n$ 摩尔的[[理想气体]]，物质量和组成固定，
摩尔定容热容为常数 $c_V>0$，选取内能零点使 $U=nc_VT$。
取 $\Gamma_n=\{(U,V)\mid U>0,\ V>0\}$，
并给每个物质量的状态空间保留标签 $n$。
熵可写成
\[
S(U,V;n)=nc_V\log\frac{U}{nu_*}
+nR\log\frac{V}{nv_*}+ns_*,
\]
其中 $R$ 是摩尔气体常数，$u_*>0$、$v_*>0$ 是参考摩尔内能、
参考摩尔体积，$s_*$ 是参考摩尔熵。
由偏导数得到
\[
T=\frac{U}{nc_V},\qquad p=\frac{nRT}{V}.
\]
把 $U,V,n$ 同时放大 $t$ 倍使熵放大 $t$ 倍，
温度和压强则保持不变。
固定 $n$ 的可逆绝热线满足
\[
UV^{R/c_V}=\text{常数}.
\]
等熵线上的不同状态绝热等价，
因此 $X\sim_{\mathrm A}Y$ 并不意味着 $X=Y$。
:::

::: example [有热容的理想弹性链]
考虑由 $N$ 个长度为 $b$、可自由转动的链段组成的[[弹性链]]，
一端固定，另一端沿固定方向拉伸。
以端到端距离 $L$ 为功坐标；链的轮廓长 $Nb$ 保持不变。
固定链段数 $N$，在小伸长区域取状态空间
\[
\Gamma_N=\{(U,L)\mid U>0,\ 0<L<\eta Nb\},
\]
其中 $0<\eta\ll1$ 为固定常数。
给链加入提供热容的内部自由度，采用如下宏观熵函数：
\[
S(U,L;N)
=Nc\log\frac{U}{Nu_*}
-\frac{3k_{\mathrm B}L^2}{2Nb^2}
+Ns_*.
\]
这里 $c>0$ 是常数，$u_*>0$、$s_*$ 分别为参考单链段内能和熵，
$k_{\mathrm B}$ 为[[Boltzmann 常数]]。
第一项描述内部自由度的热贡献，第二项是链在小伸长近似下的构型熵：
端点分离越远，可实现该伸长的构型越少。
这一小伸长近似及其力学关系见
[@StanfordBiopolymers, 第 1.2.3 节，式 (1.2.24)、(1.2.29)–(1.2.30)]。

由熵对内能的偏导数得到温度：
\[
\frac1T=\left(\frac{\partial S}{\partial U}\right)_L
=\frac{Nc}{U},
\qquad T=\frac{U}{Nc}.
\]
因此固定 $L$ 时的[[热容]]为
$C_L=(\partial U/\partial T)_L=Nc>0$。
记外界沿增大 $L$ 的方向施加的拉力为 $\tau$，则
\[
\tau=-T\left(\frac{\partial S}{\partial L}\right)_U
=\frac{3k_{\mathrm B}T}{Nb^2}L,
\qquad dU=T\,dS+\tau\,dL.
\]
在本文的广义压强记号下，$P_L=-\tau$。
固定 $L$ 时拉力随温度升高而增大。
在固定温度下，这种链表现为线性弹簧，其回复力来自构型熵的减少，称为[[熵弹性]]。
通常金属弹簧的回复力主要来自材料变形时增加的弹性内能；
本例的理想链在固定温度下内能不随 $L$ 改变。
可逆绝热拉伸满足 $dS=0$，从而 $dU=\tau\,dL>0$，温度随之升高。

```tikz {caption="弹性链的拉伸示意图。L 为端到端距离，链的轮廓长为 Nb；折线未按比例绘制。"}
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

把 $U,L,N$ 同时放大 $t$ 倍，熵也放大 $t$ 倍，
温度与拉力保持不变。
这里的缩放保持每个链段的平均伸长 $L/N$ 不变，
可以理解为把相同状态的链沿拉伸方向串接。
:::

::: example [磁体]
固定磁体的体积和粒子数，沿均匀外场方向的总[[磁矩]] $M$ 可以作为功坐标。
这里 $M$ 是广延量，与单位体积的磁矩不同。
采用把样品与外场的相互场能计入系统的能量约定，
并保留晶格的热自由度，以 $U$ 记此约定下的内能。
设熵为 $S(U,M)$，则温度与共轭的[[磁场]]变量 $\mathcal B$ 满足
\[
\frac1T=\left(\frac{\partial S}{\partial U}\right)_M,
\qquad
\mathcal B=-T\left(\frac{\partial S}{\partial M}\right)_U,
\qquad dU=T\,dS+\mathcal B\,dM.
\]
因此对应的广义压强为 $P_M=-\mathcal B$。
这一磁功约定见 [@BarrettMacdonald1999, 式 (1)–(4)]。
:::

::: example [两个系统的热平衡]
设两个简单系统的状态空间分别为 $\Gamma_1$、$\Gamma_2$，
在包含它们的、对复合与缩放封闭的系统族上取定熵函数 $S$。
记 $S_i=S|_{\Gamma_i}$，则由可加性，复合系统
$\Gamma=\Gamma_1\times\Gamma_2$ 的熵为
\[
S(X_1,X_2)=S_1(X_1)+S_2(X_2).
\]
将两个子系统置于绝热刚性外壳内，只允许相互交换能量。
固定各子系统的物质量、总能量 $U$ 和功坐标 $V^{(1)},V^{(2)}$，
在 T1、T2 和熵的凹性成立时，热平衡由函数
\[
u\longmapsto S_1(u,V^{(1)})+S_2(U-u,V^{(2)})
\]
的最大值描述。
若最大值在允许区间的内部取得，且两熵可微，则
\[
\frac1{T_1}-\frac1{T_2}=0.
\]
这说明温度相等是熵极值条件；熵的凹性使该驻点成为全局最大点。
这一最大熵刻画见 [@LiebYngvason1999, 定理 4.3]。
:::

## 性质

### 比较假设与熵的存在

下面的熵定理直接以全部所需复合系统的比较性为假设，由 A1–A6 构造熵。

::: theorem [单个系统的熵定理] {@thm:entropy}
设关系 $\prec$ 定义在状态空间 $\Gamma$ 的所有有限缩放乘积上，
满足 A1–A6，且这些乘积空间满足比较假设。
则存在 $S_\Gamma\colon\Gamma\to\mathbb R$，使对
$X_i,Y_j\in\Gamma$、$t_i,s_j>0$ 及 $\sum_it_i=\sum_js_j$，
有
\[
(t_1X_1,\ldots,t_kX_k)\prec(s_1Y_1,\ldots,s_mY_m)
\quad\Longleftrightarrow\quad
\sum_it_iS_\Gamma(X_i)\leq\sum_js_jS_\Gamma(Y_j).
\]
若存在严格可达的状态对，则这样的函数在正仿射变换
$S_\Gamma\mapsto aS_\Gamma+b$、$a>0$ 下唯一。
参见 [@LiebYngvason1999, 定理 2.2–2.3]。
:::

比较假设也可以由 A、S、T 系列公理推出。

::: theorem [复合系统中比较假设的推导] {@thm:comparison}
对所考虑的简单系统、它们的缩放系统及热结合系统，
假设 A1–A7、S1–S3 和 T1–T4 成立。
则任意有限缩放复合系统满足比较假设。
因此，可以选取统一定标的熵函数，使其可加、广延，
并刻画各复合系统中的绝热可达关系。
该熵在一个共同的正比例因子及各简单系统的加法常数外唯一。
参见 [@LiebYngvason1999, 定理 4.8]。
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
  doi: 10.1016/S0370-1573(98)00082-9
  arxiv: 'cond-mat/9708200'
StanfordBiopolymers:
  type: online
  title: Biopolymers
  site: Stanford University
  url: https://biomechanics.stanford.edu/me339/me339_s050607.pdf
BarrettMacdonald1999:
  type: article
  author: [Martin Barrett, Alan Macdonald]
  title: The Form of Magnetic Work in a Fundamental Thermodynamic Equation for a Paramagnet
  journaltitle: American Journal of Physics
  volume: 67
  year: 1999
  pages: 613--615
  doi: 10.1119/1.19332
  url: https://www.faculty.luther.edu/~macdonal/Paramag.pdf
```

```terms
Lieb–Yngvason 公理:
  en: Lieb–Yngvason axiomatic formulation of thermodynamics
比较假设:
  en: comparison hypothesis
简单系统:
  en: simple system
广延性:
  en: extensivity
```
