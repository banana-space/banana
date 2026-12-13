---
title: 商模
categories: [模论]
navboxes: [模论]
---

将[[模]] $M$ 的[[子模]] $N$ 中的元素都视为零，
所得的模 $M / N$ 称为**商模**。
其中，$m$、$m'$ 的像相等，当且仅当 $m - m' \in N$。

若 $N$ 由一族元素生成，
商去 $N$ 就相当于加入这些[[生成元]]等于零的关系。
底环为域时，这一构造就是[[商向量空间]]。

## 定义

::: definition [商模]
设 $R$ 是[[环]]，$M$ 是 $R$-[[左模]]，$N \subset M$ 是子模。
在加法[[商群]]
\[
M / N = \{ m + N \mid m \in M \}
\]
上定义 $R$ 的作用
\[
r (m + N) = r m + N .
\]
所得的 $R$-左模称为 $M$ 关于 $N$ 的**商模**。
:::

$N$ 对环作用封闭，保证上述运算不依赖代表元的选择。
自然的**商映射**
\[
\pi \colon M \longrightarrow M / N,
\qquad m \longmapsto m + N
\]
是满的[[模|模同态]]，其核为 $N$，因而给出[[短正合列]]
\[
0 \longrightarrow N \longrightarrow M
\xrightarrow{\pi} M / N \longrightarrow 0 ,
\]
其中 $N \to M$ 为含入映射。
右模的商模类似地定义。

## 例子

::: example [自由模的商未必自由]
设 $n \geq 2$ 为整数。
$\mathbb{Z}$-模 $\mathbb{Z} / n \mathbb{Z}$
由 $\bar{1} = 1 + n \mathbb{Z}$ 生成，且
\[
n \bar{1} = 0, \qquad \bar{1} \neq 0 .
\]
自由 $\mathbb{Z}$-模中不存在这样的非零元素，
所以 $\mathbb{Z} / n \mathbb{Z}$ 不是[[自由模]]，
尽管它是自由模 $\mathbb{Z}$ 的商。
:::

::: example [多项式模]
设 $k$ 是[[域]]。
商模 $M = k[t] / (t^2)$ 中的元素唯一写成
\[
a \bar{1} + b \bar{t}, \qquad a, b \in k ,
\]
其中 $\bar{1}$、$\bar{t}$ 分别为 $1$、$t$ 的像。

作为 $k$-[[向量空间]]，$M$ 的基为 $\bar{1}$、$\bar{t}$；
其 $k[t]$-模结构还记录了 $t$ 的作用：
\[
t \cdot (a \bar{1} + b \bar{t}) = a \bar{t} .
\]
因此，$t$ 的作用非零，而 $t^2$ 的作用为零。
:::

## 性质

### 万有性质

::: proposition [万有性质] {@prop:universal}
设 $R$ 是环，$M$、$P$ 是 $R$-左模，$N \subset M$ 是子模，
$\pi \colon M \to M / N$ 为商映射。
对满足 $N \subset \ker f$ 的模同态 $f \colon M \to P$，
存在唯一的模同态
\[
\bar{f} \colon M / N \longrightarrow P
\]
使得 $f = \bar{f} \circ \pi$。
:::

::: proof
由于 $\pi$ 为满射，所求同态若存在，必满足
\[
\bar{f} (m + N) = f (m) ,
\]
所以至多存在一个。

若 $m + N = m' + N$，则 $m - m' \in N \subset \ker f$，
故 $f (m) = f (m')$。
因此上述公式良定，且保持加法与 $R$ 的作用，
给出所求的模同态。
:::

在[[模|模范畴]]中，
这说明商映射是含入映射 $N \to M$ 的[[余核]]。

### 第一同构定理

::: theorem [第一同构定理]
设 $R$ 是环，$M$、$P$ 是 $R$-左模，$f \colon M \to P$ 是模同态。
则有自然同构
\[
M / \ker f \longrightarrow \operatorname{im} f,
\qquad m + \ker f \longmapsto f (m) .
\]
:::

::: proof
由 @prop:universal，上述映射是良定的模同态。
它按像的定义为满射；
若 $f (m) = 0$，则 $m \in \ker f$，故其核为零。
因此它是同构。
:::

### 子模对应

::: theorem [子模对应定理]
设 $R$ 是环，$N$ 是 $R$-左模 $M$ 的子模。
商映射 $\pi \colon M \to M / N$ 给出保持包含关系的一一对应：
\[
\{ L \subset M \mid L \text{ 是子模且 } N \subset L \}
\longleftrightarrow
\{ K \subset M / N \mid K \text{ 是子模} \} ,
\]
其中 $L \mapsto L / N$，逆映射为 $K \mapsto \pi^{-1} (K)$。
:::

::: proof
子模的像与原像仍为子模，
且 $\pi^{-1} (K)$ 包含 $\ker \pi = N$。

若 $N \subset L$，则
\[
\pi^{-1} (\pi (L)) = L + N = L .
\]
由于 $\pi$ 为满射，对任意子模 $K \subset M / N$，有
\[
\pi (\pi^{-1} (K)) = K .
\]
因此两种对应互逆，并保持包含关系。
:::

## 参考文献

商模及其基本性质见 [@AdkinsWeintraub1992, 第 3.2 节]。

```bibliography
AdkinsWeintraub1992:
  type: book
  author: [William A. Adkins, Steven H. Weintraub]
  title: 'Algebra: An Approach via Module Theory'
  year: 1992
  series: Graduate Texts in Mathematics
  volume: 136
  publisher: Springer
  doi: '10.1007/978-1-4612-0923-2'
```

```terms
商模:
  en: quotient module
  fr: module quotient :m
  de: Quotientenmodul :m
```