---
title: 速度分布函数
categories: [统计物理, 等离子体物理]
navboxes: [统计物理, 等离子体物理]
---

在[[统计物理]]与[[等离子体物理]]中，**速度分布函数**是描述大量粒子的位置与速度如何分布的函数，
通常记作 $f (\mathbf{r}, \mathbf{v}, t)$，也简称为**分布函数**。
大致来说，它是粒子在位置与速度构成的六维[[相空间]]中的密度，
给出时刻 $t$ 在位置 $\mathbf{r}$ 附近、速度在 $\mathbf{v}$ 附近，
单位体积与单位速度区间内平均有多少个粒子。

气体或等离子体中的粒子数极多，追踪每个粒子的轨道既不可能，也无必要。
分布函数只记录粒子在相空间中的密度，这正是[[动理学]]所用的描述。
它比流体的描述保留了更多信息：
流体的密度、流速、温度等都是分布函数对速度的平均，
而分布函数还记录了速度分布的细节，例如偏离热平衡的高能粒子。

## 定义

::: definition [速度分布函数]
设系统中第 $s$ 种粒子在时刻 $t$，
位于位置 $\mathbf{r}$ 附近的体积元 $d^3 \mathbf{r}$、
速度在 $\mathbf{v}$ 附近的速度元 $d^3 \mathbf{v}$ 中的平均粒子数为 $dN_s$，
则其**速度分布函数** $f_s (\mathbf{r}, \mathbf{v}, t)$ 定义为
\[
dN_s = f_s (\mathbf{r}, \mathbf{v}, t) \, d^3 \mathbf{r} \, d^3 \mathbf{v} .
\]
:::

上述定义以粒子数归一化；
有些文献也将分布函数除以数密度 $n_s$ 或总粒子数 $N_s$，
使其在速度空间或整个相空间上的积分为 $1$，从而表示概率密度。

## 宏观量与速度矩

流体的宏观量都可以从分布函数得到：
把分布函数乘以速度的各次幂，再对速度积分，
所得的量称为分布函数的**速度矩**。
各阶速度矩给出以下宏观量：

- **数密度**（零阶矩）：
  \[
  n_s (\mathbf{r}, t) = \int f_s (\mathbf{r}, \mathbf{v}, t) \, d^3 \mathbf{v} .
  \]

- **平均流速**（一阶矩）：
  \[
  \mathbf{u}_s (\mathbf{r}, t) = \frac{1}{n_s} \int \mathbf{v} f_s (\mathbf{r}, \mathbf{v}, t) \, d^3 \mathbf{v} .
  \]

- **压强张量与温度**（二阶中心矩）：记粒子的随机热速度为 $\mathbf{w} = \mathbf{v} - \mathbf{u}_s$，
  则压强张量为
  \[
  \mathbf{P}_s (\mathbf{r}, t) = m_s \int \mathbf{w} \mathbf{w} \, f_s (\mathbf{r}, \mathbf{v}, t) \, d^3 \mathbf{v} ,
  \]
  其中 $m_s$ 为粒子质量。
  其迹的三分之一给出标量压强 $p_s = (\operatorname{tr} \mathbf{P}_s) / 3$，
  由 $p_s = n_s k_\mathrm{B} T_s$ 定义动理学[[温度]] $T_s$。

- **热流密度**（三阶中心矩）：
  \[
  \mathbf{q}_s (\mathbf{r}, t) = \frac{1}{2} m_s \int \lvert \mathbf{w} \rvert^2 \mathbf{w} \, f_s (\mathbf{r}, \mathbf{v}, t) \, d^3 \mathbf{v} .
  \]

## 演化方程

分布函数随时间的演化由动理学方程描述。
粒子在相空间中的流动遵循粒子数守恒。
设单个粒子所受的宏观合力为 $\mathbf{F}_s$，在等离子体中主要是 [[Lorentz 力]]，
则 $f_s$ 满足动理学方程
\[
\frac{\partial f_s}{\partial t}
+ \mathbf{v} \cdot \nabla_{\mathbf{r}} f_s
+ \frac{\mathbf{F}_s}{m_s} \cdot \nabla_{\mathbf{v}} f_s
= \left( \frac{\partial f_s}{\partial t} \right)_\mathrm{coll} ,
\]
其中右端代表粒子间短程碰撞引起的分布变化率。
忽略碰撞项，即右端取零时，得到无碰撞的 [[Vlasov 方程]]；
计入二体弹性碰撞时，则得到 [[Boltzmann 方程]]。

```terms
速度分布函数:
  en: velocity distribution function
  fr: fonction de distribution des vitesses :f
  de: Geschwindigkeitsverteilungsfunktion :f
  ja: 速<そく>度<ど>分<ぶん>布<ぷ>関<かん>数<すう>
  ko: 속도 분포 함수
速度矩:
  en: velocity moment
```
