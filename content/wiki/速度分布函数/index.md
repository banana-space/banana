---
title: 速度分布函数
aliases: [分布函数]
categories: [统计物理, 等离子体物理]
navboxes: [等离子体物理]
---

在[[统计物理]]与[[等离子体物理]]的[[动理学]]描述中，**速度分布函数**（常简称为**分布函数**）是刻画大量粒子在位置与速度构成的六维[[相空间]]中统计分布的函数，
通常记作 $f(\mathbf{r}, \mathbf{v}, t)$。
大致来说，它给出了在时刻 $t$、位置 $\mathbf{r}$ 附近单位体积与单位速度区间内平均有多少个粒子。

当系统粒子数极其庞大时，追踪每个粒子的精确轨道既不可能也无必要；
速度分布函数用连续的相空间密度取代离散粒子，既保留了速度空间中的细节（如非热平衡尾部与共振粒子），
又可以通过对速度积分直接过渡到宏观流体量。

## 定义

::: definition [速度分布函数]
设系统中第 $s$ 种粒子在时刻 $t$、
位置 $\mathbf{r}$ 附近体积元 $\mathrm{d}^3\mathbf{r}$ 与速度 $\mathbf{v}$ 附近速度元
$\mathrm{d}^3\mathbf{v}$ 构成的相空间微元内的平均粒子数为 $\mathrm{d}N_s$，
则其**速度分布函数** $f_s(\mathbf{r}, \mathbf{v}, t)$ 定义为
\[
\mathrm{d}N_s = f_s(\mathbf{r}, \mathbf{v}, t) \,\mathrm{d}^3\mathbf{r} \,\mathrm{d}^3\mathbf{v} .
\]
:::

上述定义以粒子数密度归一化；在部分文献中，也会将分布函数除以数密度 $n_s$ 或总粒子数 $N_s$，
使其在速度空间或整个相空间上的积分为 $1$，从而表示概率密度。

## 宏观量与速度矩

对分布函数乘以速度的各阶幂次并在全速度空间积分（称为取**速度矩**），即可得到宏观流体力学量：

- **数密度**（零阶矩）：
  \[
  n_s(\mathbf{r}, t) = \int f_s(\mathbf{r}, \mathbf{v}, t) \,\mathrm{d}^3\mathbf{v} .
  \]
- **宏观平均流速**（一阶矩）：
  \[
  \mathbf{u}_s(\mathbf{r}, t) = \frac{1}{n_s} \int \mathbf{v} f_s(\mathbf{r}, \mathbf{v}, t) \,\mathrm{d}^3\mathbf{v} .
  \]
- **压强张量与温度**（二阶中心矩）：记随机热速度为 $\mathbf{w} = \mathbf{v} - \mathbf{u}_s$，
  压强张量为
  \[
  \mathbf{P}_s(\mathbf{r}, t) = m_s \int \mathbf{w} \mathbf{w} \, f_s(\mathbf{r}, \mathbf{v}, t) \,\mathrm{d}^3\mathbf{v} ,
  \]
  其中 $m_s$ 为粒子质量；
  其迹给出了标量压强 $p_s = \frac{1}{3} \mathrm{tr}\,\mathbf{P}_s = n_s k_\mathrm{B} T_s$，
  由此定义动理学[[温度]] $T_s$。
- **热流密度**（三阶中心矩）：
  \[
  \mathbf{q}_s(\mathbf{r}, t) = \frac{1}{2} m_s \int \lvert \mathbf{w} \rvert^2 \mathbf{w} \, f_s(\mathbf{r}, \mathbf{v}, t) \,\mathrm{d}^3\mathbf{v} .
  \]

## 演化方程

粒子在相空间中的流动遵循粒子数守恒。
设单个粒子所受的宏观合力为 $\mathbf{F}_s$（在等离子体中主要是 [[Lorentz 力]]），
则 $f_s$ 满足动理学方程
\[
\frac{\partial f_s}{\partial t}
+ \mathbf{v} \cdot \nabla_{\mathbf{r}} f_s
+ \frac{\mathbf{F}_s}{m_s} \cdot \nabla_{\mathbf{v}} f_s
= \left( \frac{\partial f_s}{\partial t} \right)_{\mathrm{coll}} ,
\]
其中右端代表粒子间短程碰撞引起的分布变化率。
忽略碰撞项（右端取零）时即得无碰撞的 [[Vlasov 方程]]；计入二体弹性碰撞时则为 [[Boltzmann 方程]]。

```terms
速度分布函数:
  en: velocity distribution function
  fr: fonction de distribution des vitesses :f
  de: Geschwindigkeitsverteilungsfunktion :f
  ja: '[速度分布関数]<そくどぶんぷかんすう>'
  ko: 속도 분포 함수
```
