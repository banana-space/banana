---
title: 常值层
aliases: [常层]
categories: [层论]
navboxes: [层论]
---

在[[层论]]中，**常值层**，也称**常层**，
是由取值于固定集合的[[局部常值映射]]组成的[[层]]。

大致来说，它允许在空间的每个点附近选取一个固定的值，
并要求这些选择在相交处一致。
这里的“常值”不要求每个截面在整个定义域上只取一个值：
在不连通的开集上，截面可以在不同部分取不同的值。

例如，实直线上的整数常值层，
在连通开区间上的截面就是常整数函数；
在两个不相交开区间的并上，
则可以分别选择两个整数。

常值层也可以由[[常值预层]]经过[[层化]]得到。
常值层与常值预层应加以区别。

## 定义

设 $X$ 是[[拓扑空间]]，$A$ 是[[集合]]。

映射 $s\colon U\to A$ 称为**局部常值**，
如果对每个 $x\in U$，存在 $x$ 在 $U$ 中的开邻域 $V$，
使得 $s|_V$ 为常值映射。

等价地，给 $A$ 配备[[离散拓扑]]后，
局部常值映射就是到 $A$ 的[[连续映射]]。

::: definition [常值层] {@def-constant-sheaf}
集合 $A$ 在拓扑空间 $X$ 上的**常值层**记作
$A_X$、$\underline{A}$ 或 $\underline{A}_X$，定义为
\[
A_X(U)=
\{s\colon U\to A\mid s\text{ 为局部常值映射}\},
\]
其中 $U$ 遍历 $X$ 的开集。

对开集 $V\subset U$，限制映射为通常的函数限制：
\[
A_X(U)\longrightarrow A_X(V),
\qquad s\longmapsto s|_V.
\]

与某个 $A_X$ 同构的层也称为常值层。
:::

特别地，
\[
A_X(\varnothing)=\{*\},
\]
其中唯一的元素是从空集到 $A$ 的映射。

::: proposition
上述定义给出 $X$ 上的集合层。
:::

::: proof
设 $U=\bigcup_{i\in I}U_i$，
并设每个 $U_i$ 上有局部常值映射 $s_i\colon U_i\to A$，
满足
\[
s_i|_{U_i\cap U_j}=s_j|_{U_i\cap U_j}.
\]
由函数的粘接，存在唯一映射 $s\colon U\to A$，
使得 $s|_{U_i}=s_i$。

对任意 $x\in U$，选取包含 $x$ 的某个 $U_i$。
由于 $s_i$ 局部常值，$s$ 在 $x$ 的某个开邻域上也为常值。
因此 $s\in A_X(U)$，满足层公理。
:::

### 带有代数结构的常值层

若 $A$ 是[[群]]、[[Abel 群]]、[[环]]或[[模]]，
可以对局部常值映射逐点定义相应运算。

例如，当 $A$ 为 Abel 群时，
\[
(s+t)(x)=s(x)+t(x).
\]
所得映射仍然局部常值，限制映射也保持运算，
因此 $A_X$ 是 [[Abel 层]]。

类似地，可以得到常值[[环层]]。
若 $M$ 为环 $R$ 上的模，
则 $M_X$ 自然是 $R_X$ 上的[[模层]]。

## 例子

::: example [单点空间与离散空间]
若 $X=\{x\}$ 是单点空间，则
\[
A_X(X)\simeq A.
\]

更一般地，若 $X$ 是离散空间，
则任意映射 $U\to A$ 都局部常值，因此
\[
A_X(U)=\prod_{x\in U}A.
\]
例如，在两个点组成的离散空间上，
整体截面构成 $A\times A$。
:::

::: example [不连通开集上的截面] {@example-disconnected}
取 $X=\mathbb{R}$、$A=\mathbb{Z}$，
并令
\[
U=(-2,-1)\cup(1,2).
\]
则
\[
\mathbb{Z}_X(U)\simeq\mathbb{Z}\times\mathbb{Z}.
\]
两个整数分别给出截面在两个开区间上的值。

例如，
\[
s(x)=
\begin{cases}
  0, & x\in(-2,-1),\\
  1, & x\in(1,2)
\end{cases}
\]
是 $U$ 上的截面，但不是 $U$ 上的常值函数。

由于 $\mathbb{R}$ 连通，限制映射
\[
\mathbb{Z}_X(\mathbb{R})
\longrightarrow\mathbb{Z}_X(U)
\]
在上述识别下为
\[
\mathbb{Z}\longrightarrow\mathbb{Z}\times\mathbb{Z},
\qquad n\longmapsto(n,n).
\]
因此，$s$ 不能延拓为 $\mathbb{R}$ 上的整体截面。
:::

::: example [实数常值层与连续函数层]
实数常值层 $\mathbb{R}_X$ 的截面是局部常值的实值函数。

这里将 $\mathbb{R}$ 视为离散集合，
而不是使用实数的通常拓扑。
因此，$\mathbb{R}_X$ 一般不同于[[连续函数层]]。

例如，在实直线上，函数 $x\mapsto x$ 连续，
却不是 $\mathbb{R}_{\mathbb{R}}$ 的截面。
:::

::: example [不可约空间]
设 $X$ 是非空[[不可约空间]]。
其每个非空开集都不可约，因而连通，
所以对每个非空开集 $U$，
\[
A_X(U)\simeq A.
\]
在这些识别下，非空开集之间的限制映射均为恒等映射。

例如，[[整概形]]的底层拓扑空间具有这一性质。
:::

## 常值预层与层化

### 常值预层

考虑如下[[预层]]：
\[
A_X^{\mathrm{pre}}(U)=
\begin{cases}
  A, & U\neq\varnothing,\\
  \{*\}, & U=\varnothing.
\end{cases}
\]
非空开集之间的限制映射取为 $\operatorname{id}_A$，
到空集的限制映射取为唯一映射。

它称为 **[[常值预层]]**。
也有文献在空集处同样取 $A$；
这两种约定的层化相同。

常值预层一般不满足层公理。
例如，在 @example-disconnected 的两个开区间上，
分别选取 $0$、$1$。
由于两个区间不相交，它们是相容的局部截面，
却不能由 $A_X^{\mathrm{pre}}(U)=\mathbb{Z}$
中的同一个整数限制得到。

这个例子也说明：
即使 $X$ 连通，常值预层也未必是层，
因为 $X$ 的开集仍然可能不连通。

### 层化得到常值层

存在自然的预层态射
\[
\eta\colon A_X^{\mathrm{pre}}\longrightarrow A_X,
\]
它在非空开集上将 $a\in A$ 映为取值恒为 $a$ 的函数。

::: proposition [常值预层的层化] {@sheafification}
映射 $\eta$ 诱导自然同构
\[
\left(A_X^{\mathrm{pre}}\right)^\#
\simeq A_X,
\]
其中 $^\#$ 表示层化。
:::

::: proof
设 $\mathcal{F}$ 为层，
并给定预层态射
\[
\varphi\colon A_X^{\mathrm{pre}}\longrightarrow\mathcal{F}.
\]

对局部常值截面 $s\in A_X(U)$，
可以选取开覆盖 $U=\bigcup_i U_i$，
使得 $s|_{U_i}$ 为常值 $a_i$。
于是得到局部截面
\[
\varphi_{U_i}(a_i)\in\mathcal{F}(U_i).
\]

若 $U_i\cap U_j$ 非空，则 $a_i=a_j$，
所以这些局部截面在交集上相容。
它们因而唯一粘接为 $\mathcal{F}(U)$ 的截面。

所得截面不依赖覆盖的选择，
并与限制映射相容。
这给出唯一的层态射 $A_X\to\mathcal{F}$，
使原态射通过 $\eta$ 分解。
因此 $A_X$ 满足层化的泛性质。
:::

直观地说，层化允许把局部的常值选择粘接起来，
因而将“常值”扩充为“局部常值”。

## 性质

### 茎

::: proposition {@stalks}
对每个 $x\in X$，存在自然同构
\[
(A_X)_x\simeq A.
\]
:::

::: proof
将截面 $s$ 在 $x$ 处的[[芽]]映到 $s(x)$，
得到从[[茎]] $(A_X)_x$ 到 $A$ 的映射。

每个 $a\in A$ 都由常值函数表示，所以该映射满射。

若两个局部常值函数在 $x$ 处取值相同，
则它们在 $x$ 的某个共同开邻域上都恒等于该值，
所以表示同一个芽。
因此该映射也为单射。
:::

这说明常值层在每个点处都具有同一个局部模型 $A$。
但反过来，所有茎都同构，并不足以保证一个层是常值层；
见下文的局部常值层例子。

### 连通性与截面

::: proposition [连通开集上的截面] {@connected-sections}
若 $U\subset X$ 是非空[[连通空间|连通]]开集，
则常值函数给出自然双射
\[
A\simeq A_X(U).
\]
若 $A$ 带有群、环或模结构，则这是相应结构的同构。
:::

::: proof
局部常值函数 $s\colon U\to A$ 的每个纤维都是开集，
其补集也是开集。

由于 $U$ 非空且连通，
$s$ 只能取一个值。
:::

因此，当 $X$ 非空且连通时，
\[
\Gamma(X,A_X)\simeq A,
\]
其中 $\Gamma$ 表示[[整体截面]]。

::: proposition [局部连通空间]
若 $X$ 为[[局部连通空间]]，
则对每个开集 $U$，
\[
A_X(U)\simeq
\prod_{C\in\operatorname{Comp}(U)}A,
\]
其中 $\operatorname{Comp}(U)$ 表示 $U$ 的[[连通分支]]集合。
:::

::: proof
局部连通空间的开集仍局部连通，
其连通分支都是开集。

局部常值函数在每个连通分支上恒定。
反之，在各连通分支上任意指定常值，
所得函数由于这些分支开放而局部常值。
:::

::: remark [局部连通假设]
一般空间上的局部常值函数仍在每个连通分支上恒定，
但在各连通分支上任意指定常值，
未必得到局部常值函数。

例如，取
\[
X=\{0\}\cup\{1/n\mid n\geq1\}\subset\mathbb{R}.
\]
其连通分支均为单点，
但函数
\[
s(0)=0,\qquad s(1/n)=1
\]
在 $0$ 附近不局部常值。
:::

### 函子性与泛性质

映射 $h\colon A\to B$ 通过复合诱导层态射
\[
h_X\colon A_X\longrightarrow B_X,
\qquad s\longmapsto h\circ s.
\]
因此，取常值层给出[[函子]]
\[
\Delta_X\colon\mathsf{Set}\longrightarrow\mathsf{Sh}(X),
\qquad A\longmapsto A_X.
\]
这里 $\mathsf{Sh}(X)$ 表示 $X$ 上的集合层范畴。

::: proposition [与整体截面函子的伴随]
对任意集合 $A$ 和集合层 $\mathcal{F}$，
存在自然双射
\[
\operatorname{Hom}_{\mathsf{Sh}(X)}(A_X,\mathcal{F})
\simeq
\operatorname{Hom}_{\mathsf{Set}}
\bigl(A,\Gamma(X,\mathcal{F})\bigr).
\]
换言之，$\Delta_X$ 是整体截面函子的[[左伴随]]。
:::

::: proof
层态射 $A_X\to\mathcal{F}$
将每个常值整体截面 $a$ 映为 $\mathcal{F}$ 的整体截面，
因而给出右侧的映射。

反之，给定 $A\to\Gamma(X,\mathcal{F})$，
将这些整体截面限制到小开集上，
再按照局部常值函数的取值粘接，
即可得到唯一的层态射。
:::

### 逆像

设 $p\colon X\to\{*\}$ 为到单点空间的唯一映射。
将集合 $A$ 视为单点空间上的层，则
\[
A_X\simeq p^{-1}A.
\]
因此，常值层也可以理解为从单点空间拉回的层。

对任意连续映射 $f\colon X\to Y$，有自然同构
\[
f^{-1}(A_Y)\simeq A_X.
\]
这由逆像函子对复合的相容性得到。
此处 $f^{-1}$ 指集合层或 Abel 层的[[拉回层|逆像层]]。

## 几何解释

给集合 $A$ 配备离散拓扑，考虑投影
\[
\pi\colon X\times A\longrightarrow X.
\]
其每个纤维都是同一个集合 $A$。

$U$ 上的连续[[截面]]
$\sigma\colon U\to X\times A$
必可唯一写成
\[
\sigma(x)=(x,s(x)).
\]
它连续当且仅当 $s\colon U\to A$ 局部常值。
因此，$A_X$ 正是该投影的截面层。

这一描述将常值层表现为空间 $X$ 上的一族平凡的离散纤维。

## 与局部常值层的区别

层 $\mathcal{F}$ 称为 **[[局部常值层]]**，
如果存在 $X$ 的开覆盖 $(U_i)$，
使得每个 $\mathcal{F}|_{U_i}$
都同构于 $U_i$ 上的某个常值层。

常值层一定局部常值，
但局部常值层未必是常值层：
各小开集上的常值模型在粘接时可能发生非平凡的置换。

::: example [圆周上的二重覆盖] {@double-cover}
设
\[
S^1=\{z\in\mathbb{C}\mid |z|=1\},
\]
并考虑[[覆盖映射]]
\[
p\colon S^1\longrightarrow S^1,
\qquad z\longmapsto z^2.
\]
令 $\mathcal{F}$ 为它的连续局部截面构成的层：
\[
\mathcal{F}(U)=
\{s\colon U\to S^1\text{ 连续}\mid p\circ s=\operatorname{id}_U\}.
\]

在充分小的开弧上，可以连续选择两个平方根分支，
所以 $\mathcal{F}$ 局部同构于
$\{0,1\}_{S^1}$。
特别地，每个茎都是二元集合。

但 $\mathcal{F}$ 没有整体截面。
事实上，若存在连续映射 $s\colon S^1\to S^1$
满足 $s(z)^2=z$，则函数
\[
h(t)=s(\mathrm{e}^{\mathrm{i}t})\mathrm{e}^{-\mathrm{i}t/2},
\qquad 0\leq t\leq2\pi,
\]
连续且满足 $h(t)^2=1$。
因此 $h$ 取值于 $\{1,-1\}$，
由区间的连通性可知它恒定。

另一方面，
\[
h(2\pi)=-h(0),
\]
矛盾。

二元集合常值层在连通圆周上有两个整体截面，
而 $\mathcal{F}$ 没有整体截面。
因此，$\mathcal{F}$ 是局部常值层，却不是常值层。
:::

## 景上的常值层

常值层也可以定义在一般的[[景]]上：
先取值为 $A$、限制映射均为恒等映射的常值预层，
再对其层化。

在拓扑空间对应的开集景上，
这一定义给出 @def-constant-sheaf 中的局部常值函数层。

在其他景上，应使用该景的覆盖来理解层化。
例如，概形的 [[Zariski 拓扑]]与[[平展拓扑]]
给出不同的景；
讨论其常值层时，需要明确所使用的拓扑。

## 参考文献

常值层的定义见 [@Stacks006W]，
与常值预层层化的关系见 [@Stacks0081]。
景上的常值层与局部常值层分别见
[@Stacks093I]、[@Stacks093P]。

```bibliography
Stacks006W:
  type: online
  site: The Stacks project
  title: Definition 6.7.4 — Constant sheaf
  label: 'Stacks, Tag 006W'
  url: https://stacks.math.columbia.edu/tag/006W

Stacks0081:
  type: online
  site: The Stacks project
  title: Example 6.17.4 — Sheafification of the constant presheaf
  label: 'Stacks, Tag 0081'
  url: https://stacks.math.columbia.edu/tag/0081

Stacks093I:
  type: online
  site: The Stacks project
  title: Constant sheaves
  label: 'Stacks, Tag 093I'
  url: https://stacks.math.columbia.edu/tag/093I

Stacks093P:
  type: online
  site: The Stacks project
  title: Locally constant sheaves
  label: 'Stacks, Tag 093P'
  url: https://stacks.math.columbia.edu/tag/093P
```

```terms
常值层:
  en: constant sheaf
  fr: faisceau constant
  de: konstante Garbe
常值预层:
  en: constant presheaf
局部常值层:
  en: locally constant sheaf
```

