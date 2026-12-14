---
title: 商模
categories: [模论]
navboxes: [模论]
---

在[[代数学]]中，**商模**是将[[模]] $M$ 的[[子模]] $N$ 中的元素都视为零
而得到的模，记为 $M / N$。
大致来说，$M$ 中的两个元素 $m$、$m'$ 在 $M / N$ 中相等，
当且仅当它们相差 $N$ 中的元素，即 $m - m' \in N$。

若 $N$ 由一族元素生成，
商去 $N$ 就相当于在 $M$ 中加入“这些元素等于零”的关系。
因此，商模是用[[生成元]]和关系描述模的基本工具。

商模是[[商群]]、[[商向量空间]]的类比。
特别地，当底环为[[域]]时，商模就是商向量空间。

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

由于 $N$ 对环的作用封闭，上述作用不依赖代表元的选择。
我们称自然的映射
\[
\pi \colon M \longrightarrow M / N,
\qquad m \longmapsto m + N
\]
为**商映射**。
它是满的[[模|模同态]]，其[[核]]为 $N$，因而给出[[短正合列]]
\[
0 \longrightarrow N \longrightarrow M
\overset{\pi}{\longrightarrow} M / N \longrightarrow 0 ,
\]
其中 $N \to M$ 为[[含入映射]]。
右模的商模类似地定义。

## 例子

::: example [平凡情形]
设 $R$ 是环，$M$ 是 $R$-左模。
则 $M / 0 \simeq M$，而 $M / M \simeq 0$。
:::

::: example [循环群]
设 $n \geq 2$ 为整数。
则 $\mathbb{Z}$-模 $\mathbb{Z} / n \mathbb{Z}$
是 $n$ 阶[[循环群]]。
特别地，自由模的商模未必自由。
:::

::: example [截断多项式]
设 $k$ 是[[域]]。
商模 $M = k[t] / (t^2)$ 作为 $k$-[[向量空间]]以 $1$、$t$ 两个元素为一组基。
元素 $t \in k[t]$ 的作用非零，它将 $1$ 映射到 $t$，而 $t$ 映射到 $0$；
元素 $t^2 \in k[t]$ 的作用为零。
:::

## 性质

### 万有性质

商模的[[万有性质]]是说，
从 $M / N$ 出发的模同态即是从 $M$ 出发并将 $N$ 映到 $0$ 的模同态。
换言之，商映射 $M \to M / N$ 是含入映射 $N \to M$ 的[[余核]]。

::: proposition [万有性质] {@prop:universal}
设 $R$ 是环，$M$、$P$ 是 $R$-左模，$N \subset M$ 是子模，
$\pi \colon M \to M / N$ 为商映射。

则对任意模同态 $f \colon M \to P$，若 $N \subset \ker f$，
则存在唯一的模同态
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
因此上述公式良定义，且保持加法与 $R$ 的作用，
给出所求的模同态。
:::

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
由 @prop:universal，上述映射是良定义的模同态。
它显然是满射。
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


```terms
商模:
  en: quotient module
  fr: module quotient :m
  de: Quotientenmodul :m
```