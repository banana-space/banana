---
title: Debye 长度
aliases: [德拜长度]
categories: [等离子体物理]
navboxes: [等离子体物理]
---

在[[等离子体物理]]中，**Debye 长度**是[[等离子体]]屏蔽静电扰动的特征尺度。
大致来说，把试探电荷放进等离子体，它周围的异号电荷会聚集起来，同号电荷会散开，
形成一团总电荷与之相反的电荷云；
在离试探电荷远大于 Debye 长度的位置，电荷云的电场与试探电荷的电场几乎完全抵消。
等离子体越热，电荷云越弥散，Debye 长度越大；
等离子体越密，电荷云越紧凑，Debye 长度越小。

## 定义

本条目采用[[国际单位制]]。

::: definition [Debye 长度]
设等离子体中[[电子]]的数密度为 $n_\mathrm{e}$、[[温度]]为 $T_\mathrm{e}$，
则其 **Debye 长度**为
\[
\lambda_\mathrm{D} = \sqrt{\frac{\varepsilon_0 k_\mathrm{B} T_\mathrm{e}}{n_\mathrm{e} e^2}} ,
\]
其中 $\varepsilon_0$ 为[[真空介电常数]]，$k_\mathrm{B}$ 为 [[Boltzmann 常数]]，
$e$ 为[[元电荷]]。
:::

若等离子体中有多种可运动的带电粒子，屏蔽由它们共同完成。

::: remark* [多种粒子]
设第 $s$ 种粒子的电荷为 $q_s$、数密度为 $n_s$、温度为 $T_s$，
则等离子体的 Debye 长度为
\[
\frac{1}{\lambda_\mathrm{D}^2} = \sum_s \frac{n_s q_s^2}{\varepsilon_0 k_\mathrm{B} T_s} .
\]
上面的定义只保留了电子项，这是因为离子比电子重得多，
在电子响应的时间尺度上来不及移动，只构成均匀的正电荷背景；
对于这样的快过程，屏蔽只由电子完成。
对于静态的屏蔽，离子也会参与，其贡献一般不能忽略：
温度出现在分母中，离子温度较低时，离子项反而更大。
:::

## 推导

下面从热平衡的电子分布出发，说明试探电荷的电势为何在 Debye 长度之外迅速衰减。

考虑均匀的等离子体，其未扰动的电子数密度为 $n_0$、电子温度为 $T_\mathrm{e}$。
[[离子]]比电子重得多，在电子响应的时间尺度上可视为固定不动的均匀正电荷背景；
设离子带电荷 $+e$，数密度处处为 $n_0$。
在原点放入电荷量为 $q$ 的试探电荷，
将试探电荷与周围等离子体共同产生的总静电势记为 $\varphi (\mathbf{r})$。

电子带电荷 $-e$，在势场中的势能为 $-e \varphi$。
热平衡时，电子的相空间分布正比于
$\exp (-(m_\mathrm{e} v^2 / 2 - e \varphi) / k_\mathrm{B} T_\mathrm{e})$；
对速度积分，并由无穷远处 $\varphi \to 0$ 时 $n_\mathrm{e} \to n_0$ 定出归一化常数，
得电子数密度
\[
n_\mathrm{e} (\mathbf{r}) = n_0 \exp \left( \frac{e \varphi (\mathbf{r})}{k_\mathrm{B} T_\mathrm{e}} \right) .
\]
当 $\lvert e \varphi \rvert \ll k_\mathrm{B} T_\mathrm{e}$ 时，对指数做线性展开，
等离子体的净电荷密度 $\rho = e n_0 - e n_\mathrm{e}$ 近似为
\[
\rho \approx -\frac{n_0 e^2}{k_\mathrm{B} T_\mathrm{e}} \varphi .
\]
在原点以外的区域，代入 [[Poisson 方程]] $\nabla^2 \varphi = -\rho / \varepsilon_0$，得
\[
\nabla^2 \varphi = \frac{\varphi}{\lambda_\mathrm{D}^2} ,
\qquad
\lambda_\mathrm{D} = \sqrt{\frac{\varepsilon_0 k_\mathrm{B} T_\mathrm{e}}{n_0 e^2}} .
\]

由球对称性，$\varphi$ 只依赖于 $r = \lvert \mathbf{r} \rvert$。
令 $u (r) = r \varphi (r)$，上述方程化为
\[
\frac{d^2 u}{d r^2} = \frac{u}{\lambda_\mathrm{D}^2} ,
\]
其通解为
$u (r) = A \, \mathrm{e}^{-r / \lambda_\mathrm{D}} + B \, \mathrm{e}^{r / \lambda_\mathrm{D}}$。
由 $r \to \infty$ 时 $\varphi \to 0$ 知 $B = 0$。
在靠近试探电荷、而线性化仍然适用的范围内（例如试探电荷 $q$ 足够小时），
电势由真空中的 Coulomb 势 $q / (4 \pi \varepsilon_0 r)$ 主导，
由此定出 $A = q / (4 \pi \varepsilon_0)$，即
\[
\varphi (r) = \frac{q}{4 \pi \varepsilon_0 r} \, \mathrm{e}^{-r / \lambda_\mathrm{D}} .
\]
当 $\lvert e \varphi \rvert$ 与 $k_\mathrm{B} T_\mathrm{e}$ 可比时，例如在极靠近点电荷处，
线性化失效，上式不再适用。

## 性质

### 屏蔽的总电荷

以原点为中心取半径为 $R$ 的球面。
由 [[Gauß 定律]]，球内的总电荷等于 $\varepsilon_0$ 乘以穿过球面的电通量。
由于 $\varphi (r)$ 随 $r$ 指数衰减，这一电通量在 $R \to \infty$ 时趋于零，
故全空间的总电荷为零：
重新分布的电子云的净电荷恰为 $-q$，与试探电荷完全抵消。

### 与等离子体振荡的关系

设 $v_{\mathrm{th,e}} = \sqrt{k_\mathrm{B} T_\mathrm{e} / m_\mathrm{e}}$ 为电子的热速度，
$\omega_\mathrm{pe} = \sqrt{n_\mathrm{e} e^2 / (\varepsilon_0 m_\mathrm{e})}$ 为[[等离子体频率]]，则
\[
\lambda_\mathrm{D} = \frac{v_{\mathrm{th,e}}}{\omega_\mathrm{pe}} .
\]
也就是说，Debye 长度是电子在等离子体振荡的特征时间 $1 / \omega_\mathrm{pe}$ 内
以热速度走过的距离。

### 与准中性的关系

等离子体中出现电荷分离时，分离的尺度至多是 Debye 长度的量级；
因此在远大于 $\lambda_\mathrm{D}$ 的尺度上，净电荷密度可以忽略，
等离子体呈[[准中性]]。

### 集体行为的判据

以 Debye 长度为半径的球内，平均电子数为
\[
N_\mathrm{D} = \frac{4 \pi}{3} n_\mathrm{e} \lambda_\mathrm{D}^3 .
\]
只有 $N_\mathrm{D} \gg 1$ 时，单个粒子周围才有足够多的粒子来屏蔽它的电场，
前面基于连续电荷分布与线性化的推导才成立。

```terms
Debye 长度:
  en: Debye length
  fr: longueur de Debye :f
  de: Debye-Länge :f
  ja: Debye 長<ちょう>
  ko: Debye 길이
```
