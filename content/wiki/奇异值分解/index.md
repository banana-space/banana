---
title: 奇异值分解
aliases: [奇异值, 奇异向量]
categories: [线性代数]
navboxes: [线性代数]
---

在[[线性代数]]中，**奇异值分解**是将实或复[[矩阵]]
写成两个[[酉矩阵]]与一个非负对角矩阵之积的分解方法。

从几何上看，在定义域和值域中分别选取合适的[[标准正交基]]后，
任意有限维内积空间之间的[[线性映射]]都可以表示为沿各坐标方向的非负伸缩。
这些伸缩倍数称为矩阵的**奇异值**，对应的方向则给出**奇异向量**。

例如，矩阵
\[
\begin{pmatrix}
  3 & 1 \\
  1 & 3
\end{pmatrix}
\]
将平面上的单位圆映为椭圆，
两个奇异值 $4$、$2$ 正是椭圆的半轴长度。

奇异值分解适用于任意形状的实或复矩阵。
它可以用来描述矩阵的[[秩（线性代数）|秩]]、
[[核（代数）|核]]与[[像]]，
也可以用于[[低秩逼近]]和[[最小二乘法|最小二乘问题]]。

在 [[Lie 理论]]中，
奇异值分解可以推广到一般的[[实约化群]]上，称为 [[Cartan 分解]]。
具体来说，对实约化群 $G$, 
记它的[[极大紧子群]]为 $K$,
[[极大环面|极大分裂环面]]的单位连通分支为 $A$
（这里要求它们都从某个 [[Cartan 对合]]给出），
则有 $G = KAK$.
当取 $G$ 为 $\mathrm{GL}_n(\mathbb{F})$，
其中 $\mathbb{F} = \mathbb{R}, \mathbb{C}, \mathbb{H}$ 时，
相应的 $A$ 为对角阵 $(\mathbb{R}^+)^n$,
$K$ 分别为标准[[正交群]]、[[酉群]]、[[酉辛群]]，
即得到可逆矩阵的奇异值分解。

## 定义

以下设 $\mathbb{F} = \mathbb{R}$ 或 $\mathbb{C}$，
并在 $\mathbb{F}^n$ 上使用标准 Euclid 范数
\[
\| x \|_2 = \left( \sum_{i = 1}^n |x_i|^2 \right)^{1/2}.
\]

对矩阵 $A$，记
\[
A^* = \overline{A}^{\mathrm{T}}
\]
为其[[共轭转置]]。
实数情形下，$A^* = A^{\mathrm{T}}$。

方阵 $Q$ 称为酉矩阵，如果
\[
Q^* Q = Q Q^* = I.
\]
实酉矩阵也称为[[正交矩阵]]。

::: definition [奇异值分解] {@def:svd}
设 $A \in \mathbb{F}^{m \times n}$，
其中 $m$、$n$ 为正整数，记 $p = \min \{ m, n \}$。

$A$ 的**奇异值分解**是形如
\[
A = U \Sigma V^*
\]
的分解，其中：

- $U \in \mathbb{F}^{m \times m}$、
  $V \in \mathbb{F}^{n \times n}$ 为酉矩阵；

- $\Sigma \in \mathbb{R}^{m \times n}$ 的非对角元素均为零，
  对角元素满足
  \[
  \sigma_1 \geq \sigma_2 \geq \cdots \geq \sigma_p \geq 0.
  \]

数 $\sigma_1, \dotsc, \sigma_p$ 称为 $A$ 的**奇异值**，按重数计。

将 $U$、$V$ 的列分别记为
\[
U = (u_1, \dotsc, u_m),
\qquad
V = (v_1, \dotsc, v_n).
\]
这些列向量分别称为**左奇异向量**和**右奇异向量**。
对 $1 \leq i \leq p$，有
\[
A v_i = \sigma_i u_i,
\qquad
A^* u_i = \sigma_i v_i.
\]
:::

因此，右奇异向量给出定义域中的特殊方向：
沿 $v_i$ 输入的向量，映到左奇异向量 $u_i$ 的方向，
长度变为原来的 $\sigma_i$ 倍。

::: remark [零奇异值的计数]
不同文献对零奇异值的计数约定可能不同。
本文将 $m \times n$ 矩阵的奇异值列为 $\min \{ m, n \}$ 个。

若按 $A^* A$ 的全部 $n$ 个特征值的非负平方根定义奇异值，
则在 $n > m$ 时还需补上 $n - m$ 个零。
:::

## 存在性

与仅适用于特定方阵的[[矩阵对角化|对角化]]不同，
奇异值分解对任意形状的实或复矩阵都成立：

::: theorem [奇异值分解的存在性] {@thm:existence}
每个实或复矩阵都存在奇异值分解。
:::

::: proof
设 $A \in \mathbb{F}^{m \times n}$。

矩阵 $A^* A$ 是 [[Hermite 矩阵]]（实数情形下为实对称矩阵），
且对任意 $x \in \mathbb{F}^n$，
\[
x^* A^* A x = \| A x \|_2^2 \geq 0,
\]
所以它是[[半正定矩阵]]。

由[[谱定理]]，存在 $\mathbb{F}^n$ 的标准正交基
$v_1, \dotsc, v_n$，使得
\[
A^* A v_i = \lambda_i v_i,
\qquad
\lambda_1 \geq \cdots \geq \lambda_n \geq 0.
\]
设其中恰有 $r$ 个正特征值。

对 $1 \leq i \leq r$，令
\[
\sigma_i = \sqrt{\lambda_i},
\qquad
u_i = \frac{A v_i}{\sigma_i}.
\]
于是
\[
u_i^* u_j
= \frac{v_i^* A^* A v_j}{\sigma_i \sigma_j}
= \frac{\lambda_j v_i^* v_j}{\sigma_i \sigma_j}
= \delta_{i j}.
\]
因此 $u_1, \dotsc, u_r$ 为标准正交向量组，特别地 $r \leq m$。

将它补成 $\mathbb{F}^m$ 的标准正交基
$u_1, \dotsc, u_m$。
当 $r = 0$ 时，直接任取一组标准正交基即可。

对 $i > r$，有
\[
\| A v_i \|_2^2 = v_i^* A^* A v_i = \lambda_i = 0,
\]
所以 $A v_i = 0$。

记
\[
U = (u_1, \dotsc, u_m),
\qquad
V = (v_1, \dotsc, v_n),
\]
并令 $\Sigma$ 为对角线上前 $r$ 项依次为
$\sigma_1, \dotsc, \sigma_r$、其余元素为零的
$m \times n$ 矩阵。

上述等式说明
\[
A V = U \Sigma.
\]
由于 $V$ 为酉矩阵，得到
\[
A = U \Sigma V^*.
\]
:::

## 例子

::: example [一维情形与对角矩阵]
对非零实数或复数 $a$，有
\[
(a) = \left( \frac{a}{|a|} \right) (|a|) (1).
\]
其中 $a / |a|$ 的模为 $1$，
所以这是 $1 \times 1$ 矩阵 $(a)$ 的奇异值分解。
其唯一的奇异值为 $|a|$。

特别地，矩阵 $(-2)$ 的特征值为 $-2$，奇异值则为 $2$。
零矩阵的所有奇异值均为零。

更一般地，对角矩阵的奇异值是其对角元素的绝对值，
按降序排列。
:::

::: example [实对称矩阵] {@ex:symmetric}
设
\[
A =
\begin{pmatrix}
  3 & 1 \\
  1 & 3
\end{pmatrix}.
\]
则
\[
A^{\mathrm{T}} A =
\begin{pmatrix}
  10 & 6 \\
  6 & 10
\end{pmatrix},
\]
其[[特征值]]为 $16$、$4$，
对应的标准正交[[特征向量]]可取
\[
v_1 = \frac{1}{\sqrt{2}}
\begin{pmatrix}
  1 \\ 1
\end{pmatrix},
\qquad
v_2 = \frac{1}{\sqrt{2}}
\begin{pmatrix}
  1 \\ -1
\end{pmatrix}.
\]

因此，$A$ 的奇异值为 $4$、$2$。
又因为
\[
A v_1 = 4 v_1,
\qquad
A v_2 = 2 v_2,
\]
可以取 $u_1 = v_1$、$u_2 = v_2$。

令
\[
Q = \frac{1}{\sqrt{2}}
\begin{pmatrix}
  1 & 1 \\
  1 & -1
\end{pmatrix},
\]
则
\[
A = Q
\begin{pmatrix}
  4 & 0 \\
  0 & 2
\end{pmatrix}
Q^{\mathrm{T}}
\]
是一个奇异值分解。

该线性映射将单位圆映为椭圆，
其半轴长度分别为 $4$、$2$，
方向分别为 $u_1$、$u_2$。
:::

```tikz {caption="例中矩阵将单位圆映为半轴长为 $4$、$2$ 的椭圆"}
\begin{tikzpicture}[scale=0.5, font=\small]
  \draw[->] (-1.5,0) -- (1.5,0);
  \draw[->] (0,-1.5) -- (0,1.5);
  \draw[thick] (0,0) circle (1);
  \draw[->,thick] (0,0) -- ({1/sqrt(2)},{1/sqrt(2)})
    node[above right] {$v_1$};
  \draw[->,thick] (0,0) -- ({1/sqrt(2)},{-1/sqrt(2)})
    node[below right] {$v_2$};
  \draw[->,thick] (1.8,0) -- (4.2,0)
    node[midway,above] {$A$};
  \begin{scope}[xshift=8cm]
    \draw[->] (-3.5,0) -- (3.8,0);
    \draw[->] (0,-3.5) -- (0,3.5);
    \draw[thick,rotate=45] (0,0) ellipse (4 and 2);
    \draw[->,thick] (0,0) -- ({4/sqrt(2)},{4/sqrt(2)})
      node[above right] {$4u_1$};
    \draw[->,thick] (0,0) -- ({2/sqrt(2)},{-2/sqrt(2)})
      node[below right] {$2u_2$};
  \end{scope}
\end{tikzpicture}
```

::: example [秩为一的矩形矩阵]
设
\[
A =
\begin{pmatrix}
  1 & 2 & 2 \\
  2 & 4 & 4
\end{pmatrix}.
\]
取单位向量
\[
u_1 = \frac{1}{\sqrt{5}}
\begin{pmatrix}
  1 \\ 2
\end{pmatrix},
\qquad
v_1 = \frac{1}{3}
\begin{pmatrix}
  1 \\ 2 \\ 2
\end{pmatrix}.
\]
则
\[
A = 3 \sqrt{5} \, u_1 v_1^{\mathrm{T}}.
\]
因此，$A$ 的两个奇异值为 $3 \sqrt{5}$、$0$。

分别将 $u_1$、$v_1$ 补成所在空间的标准正交基，
即可得到完整的奇异值分解。
:::

## 性质

本节讨论奇异值与特征值的联系、分解的唯一性程度，
以及奇异值分解如何给出矩阵的秩、核、像与常用范数。

### 与特征值的关系

奇异值分解可以直接导出 $A^* A$ 与 $A A^*$ 的谱分解，
从而说明奇异值由矩阵唯一确定：

::: proposition [与特征值的关系] {@prop:eigenvalues}
设 $A \in \mathbb{F}^{m \times n}$ 有奇异值分解 $A = U \Sigma V^*$，则
\[
A^* A = V \Sigma^* \Sigma V^*,
\qquad
A A^* = U \Sigma \Sigma^* U^*.
\]

因此，$A^* A$ 与 $A A^*$ 的非零特征值相同，
均为 $A$ 的非零奇异值的平方，且重数相同。
:::

::: proof
利用 $U^* U = I_m$、$V^* V = I_n$，直接计算即得。
:::

具体地，记 $p = \min \{ m, n \}$，
则 $A^* A$ 的特征值为
\[
\sigma_1^2, \dotsc, \sigma_p^2
\]
以及额外的 $n - p$ 个零；
$A A^*$ 的特征值为同一组数以及额外的 $m - p$ 个零。

特别地，按降序排列的奇异值由 $A$ 唯一确定。

::: remark [奇异值与特征值的区别]
奇异值均为非负实数，而方阵的特征值可以为负数或非实数。

例如
\[
A =
\begin{pmatrix}
  0 & 1 \\
  0 & 0
\end{pmatrix}
\]
的特征值均为零，但奇异值为 $1$、$0$。

这个矩阵不能[[矩阵对角化|对角化]]，
却仍然具有奇异值分解。
:::

### 分解的非唯一性

虽然奇异值唯一，但奇异值分解中的 $U$、$V$ 一般不唯一。

- 对应同一个正奇异值的 $u_i$、$v_i$，
  可以同时乘以任意模为 $1$ 的标量。
  实数情形下，这表现为同时改变二者的符号。

- 若某个正奇异值重复出现，
  可以在对应的左、右奇异向量组中同时作相同的酉基变换。

- 对应零奇异值的部分，
  还涉及对 $\ker A$、$\ker A^*$ 选取标准正交基的自由。

### 秩、核与像

奇异值分解直接给出矩阵的秩以及四个基本子空间的标准正交基：

::: proposition [秩、核与像] {@prop:rank-kernel-image}
设 $A \in \mathbb{F}^{m \times n}$ 有奇异值分解 $A = U \Sigma V^*$，
且恰有 $r$ 个正奇异值，则
\[
A = \sum_{i = 1}^r \sigma_i u_i v_i^*.
\]
并且
\[
\operatorname{rank} A = r,
\]
\[
\operatorname{im} A = \operatorname{span} \{ u_1, \dotsc, u_r \},
\]
\[
\ker A = \operatorname{span} \{ v_{r + 1}, \dotsc, v_n \},
\]
\[
\ker A^* = \operatorname{span} \{ u_{r + 1}, \dotsc, u_m \}.
\]
:::

::: proof
将矩阵乘积 $U \Sigma V^*$ 按列展开，即得求和表达式。

由
\[
A v_i =
\begin{cases}
  \sigma_i u_i, & 1 \leq i \leq r, \\
  0, & r < i \leq n,
\end{cases}
\]
以及两组基的线性无关性，
可得核与像的表达式，并得到 $\operatorname{rank} A = r$。
对 $A^*$ 同理。
:::

当 $r > 0$ 时，令
\[
U_r = (u_1, \dotsc, u_r),
\qquad
V_r = (v_1, \dotsc, v_r),
\]
以及
\[
D_r = \operatorname{diag} (\sigma_1, \dotsc, \sigma_r).
\]
则
\[
A = U_r D_r V_r^*.
\]
这称为**紧致奇异值分解**。

其中 $U_r$、$D_r$、$V_r$ 的尺寸分别为
$m \times r$、$r \times r$、$n \times r$，且
\[
U_r^* U_r = V_r^* V_r = I_r.
\]
这里 $U_r$、$V_r$ 通常不是方阵，因而不应称为酉矩阵。

### 范数

矩阵空间上常用的两种[[范数]]是：

- **[[谱范数]]**，即由 Euclid 范数诱导的[[算子范数]]：
  \[
  \| A \|_2 = \max_{\| x \|_2 = 1} \| A x \|_2.
  \]

- **[[Frobenius 范数]]**：
  \[
  \| A \|_{\mathrm{F}} = \left( \sum_{i, j} |a_{i j}|^2 \right)^{1/2}.
  \]

这两种范数都可以直接用奇异值表出：

::: proposition [谱范数与 Frobenius 范数] {@prop:norms}
设 $A \in \mathbb{F}^{m \times n}$ 的奇异值为
$\sigma_1 \geq \cdots \geq \sigma_p$，其中 $p = \min \{ m, n \}$，则
\[
\| A \|_2 = \sigma_1,
\qquad
\| A \|_{\mathrm{F}}^2 = \sum_{i = 1}^p \sigma_i^2.
\]
:::

::: proof
酉矩阵保持向量的 Euclid 范数，因此
\[
\| A x \|_2 = \| \Sigma V^* x \|_2.
\]
当 $\| x \|_2 = 1$ 时，其最大值为 $\sigma_1$。

又由[[迹]]的性质，
\[
\| A \|_{\mathrm{F}}^2
= \operatorname{tr} (A^* A)
= \operatorname{tr} (\Sigma^* \Sigma)
= \sum_{i = 1}^p \sigma_i^2.
\]
:::

特别地，左右乘以酉矩阵均不改变这两种范数。

## 几何解释

本节从几何变换、内积空间上的线性映射以及酉等价分类三个角度理解奇异值分解。

### 主轴与伸缩

在实数情形下，分解
\[
A = U \Sigma V^{\mathrm{T}}
\]
可以理解为三个步骤：

1. $V^{\mathrm{T}}$ 将输入向量改写为右奇异向量组成的基下的坐标。

2. $\Sigma$ 沿各坐标方向按 $\sigma_i$ 伸缩，
   并将对应零奇异值的方向压缩为零。

3. $U$ 将所得坐标转换为左奇异向量给出的方向。

正交矩阵可以包含旋转与反射，
因此这里的坐标变换不一定都是旋转。

设 $A$ 的秩为 $r > 0$。
闭单位球
\[
\{ x \in \mathbb{R}^n \mid \| x \|_2 \leq 1 \}
\]
在 $A$ 下的像为
\[
\left\{
  \sum_{i = 1}^r \sigma_i c_i u_i
  \;\middle|\;
  c_i \in \mathbb{R}, \quad
  \sum_{i = 1}^r c_i^2 \leq 1
\right\}.
\]
这是位于 $\operatorname{im} A$ 中的实心椭球，
其半轴长度为 $\sigma_1, \dotsc, \sigma_r$，
方向为 $u_1, \dotsc, u_r$。

当 $A = 0$ 时，闭单位球的像只有原点。

### 内积空间上的表述

设 $E$、$F$ 为有限维[[内积空间]]，
$T \colon E \to F$ 为线性映射。

奇异值分解等价于：存在 $E$、$F$ 的标准正交基，
使得
\[
T (x) = \sum_{i = 1}^r \sigma_i \langle x, v_i \rangle u_i,
\qquad \sigma_i > 0.
\]
这里采用内积对第一个变量线性的约定。

因此，奇异值分解描述的是线性映射与内积之间的关系，
不依赖于最初使用的坐标。

### 酉变换下的分类

下面的命题说明，在定义域和值域中分别允许酉基变换时，
奇异值构成了矩阵的完备不变量：

::: proposition [酉等价分类]
同一数域上、同形状的矩阵 $A$、$B \in \mathbb{F}^{m \times n}$ 具有相同的奇异值，
当且仅当存在酉矩阵 $P \in \mathbb{F}^{m \times m}$、$Q \in \mathbb{F}^{n \times n}$，使得
\[
B = P A Q^*.
\]
实数情形下可以要求 $P$、$Q$ 为正交矩阵。
:::

::: proof
若
\[
A = U_A \Sigma V_A^*,
\qquad
B = U_B \Sigma V_B^*,
\]
取
\[
P = U_B U_A^*,
\qquad
Q = V_B V_A^*,
\]
即可得到 $B = P A Q^*$。

反之，若 $B = P A Q^*$，则
\[
B^* B = Q A^* A Q^*.
\]
因此 $B^* B$ 与 $A^* A$ 具有相同的特征值。
由 @prop:eigenvalues，$A$、$B$ 的奇异值相同。
:::

## 应用

奇异值分解在数值线性代数与数据分析中有广泛应用，
下面介绍最佳低秩逼近与最小二乘问题两个基本应用。

### 最佳低秩逼近

如果较小的奇异值远小于较大的奇异值，
便可以舍去对应项，以较低秩的矩阵近似原矩阵。

下面的结论是 [[Eckart–Young–Mirsky 定理]]
在谱范数和 Frobenius 范数下的形式：

::: theorem [最佳低秩逼近] {@thm:low-rank}
设 $A \in \mathbb{F}^{m \times n}$ 的秩为 $r$，并写成
\[
A = \sum_{i = 1}^r \sigma_i u_i v_i^*.
\]
对整数 $0 \leq k < r$，令
\[
A_k = \sum_{i = 1}^k \sigma_i u_i v_i^*.
\]
则
\[
\min_{\operatorname{rank} B \leq k} \| A - B \|_2
= \| A - A_k \|_2
= \sigma_{k + 1},
\]
以及
\[
\min_{\operatorname{rank} B \leq k} \| A - B \|_{\mathrm{F}}
= \| A - A_k \|_{\mathrm{F}}
= \left( \sum_{i = k + 1}^r \sigma_i^2 \right)^{1/2}.
\]
:::

::: proof
由 @prop:norms，$A - A_k$ 的非零奇异值为
$\sigma_{k + 1}, \dotsc, \sigma_r$，
故只需证明任意秩不超过 $k$ 的矩阵 $B$ 均满足相应下界。

先考虑谱范数。
在 $k + 1$ 维子空间
\[
L = \operatorname{span} \{ v_1, \dotsc, v_{k + 1} \}
\]
上，$B$ 的限制映射的秩不超过 $k$。
因此，存在单位向量 $x \in L \cap \ker B$。

写成
\[
x = \sum_{i = 1}^{k + 1} c_i v_i,
\qquad
\sum_{i = 1}^{k + 1} |c_i|^2 = 1,
\]
则
\[
\| (A - B) x \|_2^2
= \| A x \|_2^2
= \sum_{i = 1}^{k + 1} \sigma_i^2 |c_i|^2
\geq \sigma_{k + 1}^2.
\]
所以 $\| A - B \|_2 \geq \sigma_{k + 1}$。

再考虑 Frobenius 范数。
由于 $\dim \ker B \geq n - k$，
可以在 $\ker B$ 中选取标准正交向量
$q_1, \dotsc, q_{n - k}$，
并补成整个定义域的标准正交基。
由 Frobenius 范数在酉基变换下的不变性，
\[
\| A - B \|_{\mathrm{F}}^2
\geq \sum_{j = 1}^{n - k} \| A q_j \|_2^2.
\]

设 $A^* A$ 的全部特征值为
$\lambda_1 \geq \cdots \geq \lambda_n \geq 0$，
对应标准正交特征向量为 $v_1, \dotsc, v_n$。
令
\[
c_i = \sum_{j = 1}^{n - k} |v_i^* q_j|^2.
\]
由标准正交性，
\[
0 \leq c_i \leq 1,
\qquad
\sum_{i = 1}^n c_i = n - k,
\]
且
\[
\sum_{j = 1}^{n - k} \| A q_j \|_2^2
= \sum_{i = 1}^n \lambda_i c_i.
\]

利用特征值的降序排列，
\[
\begin{aligned}
  \sum_{i = 1}^n \lambda_i c_i - \sum_{i = k + 1}^n \lambda_i
  &= \sum_{i = 1}^k \lambda_i c_i
    - \sum_{i = k + 1}^n \lambda_i (1 - c_i) \\
  &\geq \lambda_{k + 1}
    \left(
      \sum_{i = 1}^k c_i - \sum_{i = k + 1}^n (1 - c_i)
    \right) \\
  &= 0.
\end{aligned}
\]
因此
\[
\| A - B \|_{\mathrm{F}}^2
\geq \sum_{i = k + 1}^n \lambda_i
= \sum_{i = k + 1}^r \sigma_i^2.
\]
:::

当允许的秩不小于 $r$ 时，直接取 $B = A$，最小误差为零。

### 伪逆与最小二乘问题

::: definition [Moore–Penrose 伪逆]
设 $A \in \mathbb{F}^{m \times n}$ 的秩为 $r$，并写成
\[
A = \sum_{i = 1}^r \sigma_i u_i v_i^*.
\]
其 **[[Moore–Penrose 伪逆]]**定义为
\[
A^+ = \sum_{i = 1}^r \frac{1}{\sigma_i} v_i u_i^*.
\]

等价地，若 $A = U \Sigma V^*$，则
\[
A^+ = V \Sigma^+ U^*,
\]
其中 $\Sigma^+$ 是 $n \times m$ 矩阵，
对角线上的正元素为原来对应元素的倒数，其余元素为零。

特别地，零矩阵的伪逆仍为零矩阵，行列数相互交换。
:::

伪逆的作用是：沿非零奇异值对应的方向逆转伸缩，
同时将其余方向映为零。

下面的命题说明伪逆给出了线性最小二乘问题的极小范数解：

::: proposition [最小二乘解] {@prop:least-squares}
设 $A \in \mathbb{F}^{m \times n}$。对任意 $b \in \mathbb{F}^m$，
\[
x_0 = A^+ b
\]
使 $\| A x - b \|_2$ 达到最小值。

所有最小二乘解恰为
\[
x = A^+ b + z,
\qquad
z \in \ker A.
\]
其中 $A^+ b$ 是唯一具有最小 Euclid 范数的解。
:::

::: proof
令
\[
c = V^* x,
\qquad
\beta = U^* b.
\]
由酉矩阵保持范数，
\[
\begin{aligned}
  \| A x - b \|_2^2
  &= \| \Sigma c - \beta \|_2^2 \\
  &= \sum_{i = 1}^r |\sigma_i c_i - \beta_i|^2
    + \sum_{i = r + 1}^m |\beta_i|^2.
\end{aligned}
\]

因此，最小值恰在
\[
c_i = \frac{\beta_i}{\sigma_i},
\qquad
1 \leq i \leq r
\]
时取得，其余坐标 $c_{r + 1}, \dotsc, c_n$ 可以任意选取。

将这些自由坐标全部取零，得到
\[
x_0 = \sum_{i = 1}^r \frac{u_i^* b}{\sigma_i} v_i = A^+ b.
\]
由 @prop:rank-kernel-image，
其余解与 $x_0$ 的差恰为 $\ker A$ 中的向量。

又因为 $\| x \|_2 = \| c \|_2$，
只有将自由坐标全部取零，才能使解的范数最小。
:::

上述唯一性说明，$A^+$ 不依赖于奇异向量的具体选择。
当 $A$ 为可逆方阵时，$A^+ = A^{-1}$。

由求和表达式还可以得到
\[
A A^+ = \sum_{i = 1}^r u_i u_i^*,
\qquad
A^+ A = \sum_{i = 1}^r v_i v_i^*.
\]
它们分别是到 $\operatorname{im} A$ 和
$(\ker A)^\perp$ 的[[正交投影]]，
其中 $^\perp$ 表示[[正交补]]。

因此，最小二乘问题的几何意义是：
先将 $b$ 正交投影到 $\operatorname{im} A$，
再在所有映到该投影的向量中，
选择与 $\ker A$ 正交的向量。

## 参考文献

奇异值分解的存在性及其在线性映射中的表述，
可参见 [@Axler2024, 第 7E 节]。
矩阵范数与低秩逼近可参见
[@Axler2024, 第 7F 节] 和 [@Moitra2014, 第 2.1 节]。
伪逆与最小二乘问题可参见 [@Axler2024, 第 6C 节]。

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

Moitra2014:
  type: preprint
  author: Ankur Moitra
  title: Algorithmic Aspects of Machine Learning
  year: 2014
  url: https://people.csail.mit.edu/moitra/docs/bookex.pdf
```

```terms
奇异值分解:
  en: singular value decomposition
奇异值:
  en: singular value
左奇异向量:
  en: left singular vector
右奇异向量:
  en: right singular vector
紧致奇异值分解:
  en: compact singular value decomposition
谱范数:
  en: spectral norm
Frobenius 范数:
  en: Frobenius norm
Moore–Penrose 伪逆:
  en: Moore–Penrose pseudoinverse
```
