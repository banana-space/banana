---
title: 对偶空间
aliases: [对偶向量空间, 代数对偶空间]
categories: [线性代数]
navboxes: [线性代数]
---

在[[线性代数]]中，[[向量空间]] $V$ 的**对偶空间**
是由 $V$ 上所有[[线性函数]]构成的向量空间，记作 $V^*$ 或 $V^\vee$。
例如，在 $\mathbb{R}^3$ 上，取出第一个坐标的函数 $(x, y, z) \mapsto x$
和函数 $(x, y, z) \mapsto 2 x - y + 3 z$ 都是对偶空间中的元素。

对有限维向量空间而言，如果把 $V$ 中的元素看成列向量，
那么 $V^*$ 中的元素就是行向量：
行向量与列向量相乘得到一个数。
对线性映射取对偶则对应于矩阵的[[转置]]。

有限维向量空间与其对偶空间维数相同，
但二者没有自然的同构，只能通过选定一组基等方式来得到同构。
另一方面，有限维向量空间而言，
对偶空间的对偶空间就是原空间，这一等同无需做任何选择：
向量 $v$ 对应于“将给定的线性函数在 $v$ 处求值”这一线性函数。

## 定义

::: definition [对偶空间]
设 $k$ 是[[域]]，$V$ 是 $k$-[[向量空间]]。
$V$ 的**对偶空间**是
\[
V^* = \operatorname{Hom}_k (V, k),
\]
即所有 $k$-线性映射 $\varphi \colon V \to k$ 构成的向量空间。

其加法与数乘按函数值定义：
\[
(\varphi + \psi) (v) = \varphi (v) + \psi (v),
\qquad
(a \varphi) (v) = a \varphi (v),
\]
其中 $\varphi, \psi \in V^*$、$a \in k$、$v \in V$。
对偶空间也常记为 $V^\vee$。
:::

由定义，有自然的[[双线性映射]]
\[
V^* \times V \longrightarrow k,
\qquad
(\varphi, v) \longmapsto \varphi (v),
\]
称为**求值配对**。

::: remark [代数对偶与连续对偶]
这里的 $V^*$ 包含所有线性函数，
也称为**代数对偶空间**。
对实或复[[拓扑向量空间]]，
还可以考虑由连续线性函数构成的[[连续对偶空间]]。
在无限维情形下，二者可能不同。
:::

## 例子

::: example [零空间与一维空间]
零向量空间上只有零线性函数，因此 $0^* = 0$。

设 $k$ 是域，将 $k$ 视为自身上的一维向量空间。
线性函数 $\varphi \colon k \to k$ 由 $\varphi (1)$ 唯一确定，
因为
\[
\varphi (a) = a \varphi (1).
\]
所以有同构
\[
k^* \longrightarrow k,
\qquad
\varphi \longmapsto \varphi (1).
\]
:::

::: example [坐标空间]
设 $k$ 是域，$n \geq 1$。
坐标空间 $k^n$ 上的每个线性函数都唯一地写成
\[
\varphi (x_1, \ldots, x_n) = a_1 x_1 + \cdots + a_n x_n,
\qquad
a_1, \ldots, a_n \in k.
\]
因此，相对于标准坐标，
线性函数可以用[[行向量]]表示：
\[
\varphi (x) =
\begin{pmatrix}
  a_1 & \cdots & a_n
\end{pmatrix}
\begin{pmatrix}
  x_1 \\
  \vdots \\
  x_n
\end{pmatrix}.
\]

例如，$\varphi (x, y, z) = 2 x - y + 3 z$
是 $\mathbb{R}^3$ 上的线性函数。
:::

::: example [多项式的系数与求值]
设 $k$ 是域，$n \geq 0$，
$V = k[t]_{\leq n}$ 是次数不超过 $n$ 的多项式构成的向量空间。
对 $0 \leq i \leq n$，定义系数函数
\[
\varepsilon_i \left( \sum_{j = 0}^n c_j t^j \right) = c_i.
\]
这些函数都是线性的，并构成 $V^*$ 的一组基。

对任意 $a \in k$，求值函数
\[
\operatorname{ev}_a \colon V \longrightarrow k,
\qquad
p \longmapsto p (a)
\]
也属于 $V^*$，且
\[
\operatorname{ev}_a
= \varepsilon_0 + a \varepsilon_1 + \cdots + a^n \varepsilon_n.
\]
:::

## 对偶基与维数

选定有限维向量空间的一组基后，
可以由各坐标函数自然地构造对偶空间的一组基，
从而说明对偶空间与原空间维数相等。

::: definition [对偶基] {@def:dual-basis}
设有限维 $k$-向量空间 $V$ 有[[基]] $e_1, \ldots, e_n$。
定义 $e^i \in V^*$ 为第 $i$ 个坐标函数：
\[
e^i \left( \sum_{j = 1}^n a_j e_j \right) = a_i.
\]
换言之，
\[
e^i (e_j) =
\begin{cases}
  1, & i = j, \\
  0, & i \neq j.
\end{cases}
\]
称 $e^1, \ldots, e^n$ 为 $e_1, \ldots, e_n$ 的**对偶基**。
:::

下面的命题说明对偶基确实构成 $V^*$ 的基，
并给出向量与线性函数在相应基下的展开公式：

::: proposition [对偶基的展开公式] {@prop:dual-basis}
记号同 @def:dual-basis。
则 $e^1, \ldots, e^n$ 确实是 $V^*$ 的一组基，且
\[
v = \sum_{i = 1}^n e^i (v) e_i
\qquad (v \in V),
\]
\[
\varphi = \sum_{i = 1}^n \varphi (e_i) e^i
\qquad (\varphi \in V^*).
\]
特别地，
\[
\dim_k V^* = \dim_k V.
\]
:::

::: proof
第一个展开式就是向量按基的坐标展开。

对任意 $v = \sum_{i = 1}^n a_i e_i$，有
\[
\varphi (v)
= \sum_{i = 1}^n a_i \varphi (e_i)
= \left( \sum_{i = 1}^n \varphi (e_i) e^i \right) (v),
\]
故得到第二个展开式。
这说明 $e^1, \ldots, e^n$ 生成 $V^*$。

若 $\sum_{i = 1}^n b_i e^i = 0$，在 $e_j$ 上求值得到 $b_j = 0$。
所以这些函数线性无关，因而构成一组基。
:::

::: example [非标准基的对偶基]
在 $k^2$ 中取基
\[
v_1 = (1, 0),
\qquad
v_2 = (1, 1).
\]
由于
\[
(x, y) = (x - y) v_1 + y v_2,
\]
相应的对偶基是
\[
v^1 (x, y) = x - y,
\qquad
v^2 (x, y) = y.
\]
可直接验证 $v^i (v_j)$ 在 $i = j$ 时为 $1$，
在 $i \neq j$ 时为 $0$。
:::

## 对偶映射

向量空间之间的线性映射会自然诱导对偶空间之间反方向的线性映射。
本节介绍这一构造的性质及其在对偶基下的矩阵表示。

### 定义与复合

::: definition [对偶映射]
设 $V$、$W$ 是 $k$-向量空间，
$f \colon V \to W$ 是[[线性映射]]。
其**对偶映射**定义为
\[
f^* \colon W^* \longrightarrow V^*,
\qquad
\varphi \longmapsto \varphi \circ f.
\]
因此，对 $v \in V$，
\[
(f^* \varphi) (v) = \varphi (f (v)).
\]
:::

不难验证 $f^*$ 是线性映射。
对偶映射的方向与原映射相反：
$W$ 上的线性函数通过与 $f$ 复合，
成为 $V$ 上的线性函数。

与方向反转相应，对偶映射在复合时会调换顺序：

::: proposition [对偶映射的复合] {@prop:dual-composition}
设 $f \colon V \to W$、$g \colon W \to Z$ 是线性映射。
则
\[
(g \circ f)^* = f^* \circ g^*,
\qquad
(\operatorname{id}_V)^* = \operatorname{id}_{V^*}.
\]
:::

::: proof
对 $\varphi \in Z^*$，
\[
(g \circ f)^* (\varphi)
= \varphi \circ g \circ f
= f^* (g^* (\varphi)).
\]
恒同映射的结论也直接由定义得到。
:::

### 矩阵表示

在有限维情形下，对偶映射正是矩阵转置的坐标无关版本：

::: proposition [对偶映射与转置] {@prop:dual-matrix}
设 $V$、$W$ 是有限维 $k$-向量空间，
基分别为 $e_1, \ldots, e_n$ 与 $w_1, \ldots, w_m$。
若 $f \colon V \to W$ 在这两组基下的矩阵为
$A = (a_{i j})$，即
\[
f (e_j) = \sum_{i = 1}^m a_{i j} w_i,
\]
则 $f^* \colon W^* \to V^*$ 在相应对偶基下的矩阵为
\[
A^{\mathrm{t}}.
\]
特别地，对偶映射与原映射的[[秩（线性代数）|秩]]相同。
:::

::: proof
设 $e^1, \ldots, e^n$ 与 $w^1, \ldots, w^m$ 是相应对偶基。
由定义，
\[
(f^* w^i) (e_j)
= w^i (f (e_j))
= a_{i j},
\]
所以
\[
f^* (w^i) = \sum_{j = 1}^n a_{i j} e^j.
\]
这正说明 $f^*$ 的矩阵为 $A^{\mathrm{t}}$。
由于矩阵与其转置的秩相等，对偶映射与原映射的秩相同。
:::

::: example [对偶映射的计算]
设 $V = W = k^2$，定义
\[
f (x, y) = (x + 2 y, y).
\]
对 $W$ 上的线性函数 $\varphi (u, v) = a u + b v$，有
\[
(f^* \varphi) (x, y)
= a (x + 2 y) + b y
= a x + (2 a + b) y.
\]
因此，在标准基及其对偶基下，
$f$ 与 $f^*$ 的矩阵分别为
\[
\begin{pmatrix}
  1 & 2 \\
  0 & 1
\end{pmatrix},
\qquad
\begin{pmatrix}
  1 & 0 \\
  2 & 1
\end{pmatrix}.
\]
:::

::: remark [复数域上的情形]
即使 $k = \mathbb{C}$，
@prop:dual-matrix 中出现的仍是普通转置，
不涉及复共轭。
这里的对偶映射定义不需要在向量空间上选择内积，
应与复[[内积空间]]中的[[伴随映射]]区分。
:::

## 双重对偶

对有限维向量空间 $V$，虽然 $V$ 与 $V^*$ 维数相同，
但构造同构 $V \simeq V^*$ 需要选定一组基。
若再取一次对偶，则可以通过求值得到不依赖基的映射 $V \to V^{**}$。

::: definition [双重对偶与求值映射]
设 $V$ 是 $k$-向量空间。
其**双重对偶空间**是
\[
V^{**} = (V^*)^*.
\]
每个 $v \in V$ 都定义了 $V^*$ 上的线性函数
$\varphi \mapsto \varphi (v)$，
从而得到线性映射
\[
\iota_V \colon V \longrightarrow V^{**},
\qquad
\iota_V (v) (\varphi) = \varphi (v),
\]
称为**求值映射**。
:::

在有限维情形下，求值映射给出原空间与双重对偶空间的自然同构：

::: theorem [有限维空间的双重对偶] {@thm:double-dual}
设 $V$ 是有限维 $k$-向量空间。
则求值映射
\[
\iota_V \colon V \longrightarrow V^{**}
\]
是同构。
:::

::: proof
取 $V$ 的基 $e_1, \ldots, e_n$ 及其对偶基
$e^1, \ldots, e^n$。
若 $\iota_V (v) = 0$，则对所有 $i$，
\[
e^i (v) = \iota_V (v) (e^i) = 0.
\]
因此 $v = 0$，说明 $\iota_V$ 是单射。
又由 @prop:dual-basis，
\[
\dim_k V^{**} = \dim_k V^* = \dim_k V,
\]
故 $\iota_V$ 是同构。
:::

这个同构不依赖于基的选择。
它还与线性映射相容：
对 $f \colon V \to W$，有
\[
f^{**} \circ \iota_V = \iota_W \circ f.
\]
事实上，对 $v \in V$、$\varphi \in W^*$，
\[
(f^{**} (\iota_V (v))) (\varphi)
= \iota_V (v) (f^* \varphi)
= \varphi (f (v))
= \iota_W (f (v)) (\varphi).
\]

::: remark [原空间与对偶空间的同构]
对有限维 $V$，选定基 $e_1, \ldots, e_n$ 后，
可以通过 $e_i \mapsto e^i$ 得到同构 $V \simeq V^*$，
但这种同构依赖于所选的基。

相比之下，求值映射 $V \to V^{**}$
直接由求值定义，不需要选择基。
:::

## 范畴论观点

从[[范畴论]]的角度看，取对偶是一个反转态射方向的函子，
而求值映射的“自然性”可以用[[自然变换]]精确表述。

### 取对偶的函子性

记 $\mathsf{Vect}_k$ 为 $k$-向量空间与线性映射构成的[[范畴]]。
取对偶不仅将向量空间 $V$ 对应到 $V^*$，
还将线性映射 $f \colon V \to W$
对应到方向相反的线性映射
\[
f^* \colon W^* \longrightarrow V^*.
\]

由 @prop:dual-composition，
\[
(g \circ f)^* = f^* \circ g^*,
\qquad
(\operatorname{id}_V)^* = \operatorname{id}_{V^*}.
\]
因此，取对偶定义了[[反变函子]]
\[
D \colon \mathsf{Vect}_k^{\mathrm{op}} \longrightarrow \mathsf{Vect}_k,
\qquad
V \longmapsto V^*,
\qquad
f \longmapsto f^*,
\]
其中 $\mathrm{op}$ 表示[[反范畴]]。

### 双重对偶的自然性

记 $D^{\mathrm{op}} \colon \mathsf{Vect}_k \to \mathsf{Vect}_k^{\mathrm{op}}$
为 $D$ 的反函子。
连续取两次对偶时，映射的方向反转两次，
从而得到协变函子
\[
D \circ D^{\mathrm{op}} \colon \mathsf{Vect}_k \longrightarrow \mathsf{Vect}_k,
\qquad
V \longmapsto V^{**},
\qquad
f \longmapsto f^{**}.
\]
求值映射 $\iota_V \colon V \to V^{**}$
组成从恒同函子到 $D \circ D^{\mathrm{op}}$ 的[[自然变换]]。
其自然性就是：对任意线性映射 $f \colon V \to W$，
下面的图表交换：
\[
\begin{tikzcd}
  V \ar[r, "f"] \ar[d, "\iota_V"']
  & W \ar[d, "\iota_W"] \\
  V^{**} \ar[r, "f^{**}"']
  & W^{**}
\end{tikzcd}
\]

这说明求值映射不仅分别联系了每个空间与其双重对偶，
还与空间之间的线性映射相容。

限制到有限维向量空间后，取对偶函子给出范畴等价：

::: proposition [有限维对偶性]
记 $\mathsf{Vect}_k^{\mathrm{fd}}$
为有限维 $k$-向量空间与线性映射构成的范畴。
取对偶给出[[范畴等价]]
\[
D \colon (\mathsf{Vect}_k^{\mathrm{fd}})^{\mathrm{op}}
\longrightarrow \mathsf{Vect}_k^{\mathrm{fd}}.
\]
也就是说，有限维向量空间范畴与其反范畴等价。
:::

::: proof
有限维向量空间的对偶仍为有限维，
所以取对偶限制为函子
$D \colon (\mathsf{Vect}_k^{\mathrm{fd}})^{\mathrm{op}} \to \mathsf{Vect}_k^{\mathrm{fd}}$，
其反函子
$D^{\mathrm{op}} \colon \mathsf{Vect}_k^{\mathrm{fd}} \to (\mathsf{Vect}_k^{\mathrm{fd}})^{\mathrm{op}}$
给出反方向的函子。

由 @thm:double-dual，在有限维情形下，
每个求值映射 $\iota_V \colon V \to V^{**}$ 都是同构。
由其自然性，这些映射组成[[自然同构]]
\[
\operatorname{Id}_{\mathsf{Vect}_k^{\mathrm{fd}}} \simeq D \circ D^{\mathrm{op}}.
\]
类似地，在反范畴中 $\iota_V$ 给出态射 $V^{**} \to V$，
从而组成自然同构
$D^{\mathrm{op}} \circ D \simeq \operatorname{Id}_{(\mathsf{Vect}_k^{\mathrm{fd}})^{\mathrm{op}}}$。
因此 $D$ 与 $D^{\mathrm{op}}$ 互为拟逆，从而给出范畴等价。
:::

## 子空间与商空间

对偶空间中的零化子可以将子空间与定义它的线性方程对应起来，
并刻画商空间的对偶以及对偶映射的核与像。

::: definition [零化子]
设 $U$ 是 $k$-向量空间 $V$ 的[[子向量空间]]。
$U$ 的**零化子**定义为
\[
U^\circ = \{ \varphi \in V^* \mid \varphi (u) = 0 \text{ 对所有 } u \in U \text{ 成立} \}.
\]
它是 $V^*$ 的子向量空间，
由所有在 $U$ 上恒为零的线性函数组成。
:::

下面的命题说明零化子正好对应于[[商向量空间]]的对偶，
并给出它的维数公式：

::: proposition [零化子的维数与商空间] {@prop:annihilator}
设 $V$ 是有限维 $k$-向量空间，$U \subset V$ 是子空间。
则
\[
\dim_k U^\circ = \dim_k V - \dim_k U.
\]
此外，若 $\pi \colon V \to V / U$ 是自然投影，
则其对偶映射 $\pi^* \colon (V / U)^* \to V^*$ 的像为 $U^\circ$，
从而给出自然同构
\[
(V / U)^* \simeq U^\circ.
\]
:::

::: proof
取 $U$ 的基 $e_1, \ldots, e_r$，
并将其扩充为 $V$ 的基 $e_1, \ldots, e_n$。
设相应对偶基为 $e^1, \ldots, e^n$。
线性函数在 $U$ 上恒为零，
当且仅当其在 $e^1, \ldots, e^r$ 方向的系数都为零。
所以
\[
U^\circ = \operatorname{span}_k (e^{r + 1}, \ldots, e^n),
\]
由此得到维数公式。

对任意 $\psi \in (V / U)^*$，$\psi \circ \pi$ 在 $U$ 上为零，
故 $\pi^* (\psi) \in U^\circ$。
反之，若 $\varphi \in U^\circ$，则
\[
v + U \longmapsto \varphi (v)
\]
定义了 $V / U$ 上的线性函数，
其良定义性来自 $\varphi |_U = 0$。
这两个构造互逆，故得到所述同构。
:::

::: example [用线性方程描述子空间]
取 $V = \mathbb{R}^3$ 及其子空间
\[
U = \{ (x, y, z) \in \mathbb{R}^3 \mid x + y + z = 0 \}.
\]
定义线性函数
\[
\varphi (x, y, z) = x + y + z.
\]
则
\[
U^\circ = \operatorname{span}_{\mathbb{R}} (\varphi).
\]
这里 $U$ 是二维子空间，
而 $U^\circ$ 是一维空间，
记录了定义 $U$ 的线性方程。
:::

利用零化子，可以用原映射的像与核描述对偶映射的核与像：

::: proposition [对偶映射的核与像]
设 $f \colon V \to W$ 是有限维 $k$-向量空间之间的线性映射。
则
\[
\ker (f^*) = (\operatorname{im} f)^\circ,
\qquad
\operatorname{im} (f^*) = (\ker f)^\circ.
\]
第一个零化子在 $W^*$ 中取，
第二个零化子在 $V^*$ 中取。
:::

::: proof
由定义，
\[
f^* \varphi = 0
\quad \Longleftrightarrow \quad
\varphi (f (v)) = 0 \text{ 对所有 } v \in V \text{ 成立},
\]
即 $\varphi$ 在 $\operatorname{im} f$ 上恒为零，
故得到第一个等式。

若 $\lambda = f^* \varphi$，则对 $v \in \ker f$，
$\lambda (v) = \varphi (f (v)) = 0$，
所以 $\operatorname{im} (f^*) \subset (\ker f)^\circ$。
另一方面，由 @prop:dual-matrix 及 @prop:annihilator，
\[
\dim_k \operatorname{im} (f^*)
= \operatorname{rank} f
= \dim_k V - \dim_k \ker f
= \dim_k (\ker f)^\circ.
\]
因此该包含关系是等式。
:::

## 无限维情形

无限维向量空间也有代数对偶空间，
但有限维情形的一些结论不再直接适用。

::: example [有限支撑序列的对偶]
设 $k$ 是域，令
\[
V = \bigoplus_{i \geq 1} k e_i.
\]
其元素是只有有限个非零项的序列。

线性函数 $\varphi \in V^*$ 由所有数值
$a_i = \varphi (e_i)$ 唯一确定，
而序列 $(a_i)_{i \geq 1}$ 不必具有有限支撑。
反之，任意序列都通过
\[
\varphi \left( \sum_i v_i e_i \right) = \sum_i a_i v_i
\]
定义线性函数，因为右边只有有限项非零。
因此
\[
V^* \simeq \prod_{i \geq 1} k.
\]

特别地，坐标函数
\[
e^i \left( \sum_j v_j e_j \right) = v_i
\]
虽然线性无关，却不能生成整个 $V^*$。
例如，函数
\[
\varphi \left( \sum_i v_i e_i \right) = \sum_i v_i
\]
满足 $\varphi (e_i) = 1$ 对所有 $i$ 成立，
所以不能写成有限个坐标函数的线性组合。
:::

## 参考文献

有限维对偶空间、对偶映射与零化子的更多性质，
可参见 [@Axler2024, 第 3F 节]。
双重对偶的讨论可参见 [@TreilDuality, 第 8.1.2 节]。

```bibliography
Axler2024:
  type: book
  author: Sheldon Axler
  title: Linear Algebra Done Right
  edition: 4
  year: 2024
  series: Undergraduate Texts in Mathematics
  publisher: Springer
  doi: '10.1007/978-3-031-41026-0'
  url: https://linear.axler.net/LADR4e.pdf

TreilDuality:
  type: incollection
  author: Sergei Treil
  title: Dual spaces and tensors
  booktitle: Linear Algebra Done Wrong
  year: 2026
  url: https://www.math.brown.edu/streil/papers/LADW/HTML_2026_04-30/Ch8.html
```

```terms
对偶空间:
  en: dual space
求值配对:
  en: evaluation pairing
对偶基:
  en: dual basis
对偶映射:
  en: dual map
双重对偶空间:
  en: double dual space
求值映射:
  en: evaluation map
零化子:
  en: annihilator
```
