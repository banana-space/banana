---
title: 温度
categories: [统计物理]
navboxes: [统计物理]
---

在[[热力学]]与[[统计物理]]中，**温度**是衡量物体冷热程度的物理量。
两个物体接触时，热量自发地从温度高的物体流向温度低的物体，
直到两者的温度相同，达到[[热平衡]]。

从微观上看，温度衡量粒子无规热运动的剧烈程度。
大致来说，温度为 $T$ 时，粒子在每个运动方向上的平均热运动动能为 $k_\mathrm{B} T / 2$，
其中 $k_\mathrm{B}$ 为 [[Boltzmann 常数]]。
因此，温度对应于粒子的[[速度分布函数]]的宽度：
温度越高，粒子的速度越分散；温度越低，粒子的速度越集中在平均速度附近。

## 定义

### 动理学定义

在[[动理学]]中，温度由粒子的速度分布函数直接定义：
它衡量粒子相对于平均流速的无规运动的平均动能。

::: definition [动理学温度]
设第 $s$ 种粒子的质量为 $m_s$，在位置 $\mathbf{r}$、
时刻 $t$ 的[[速度分布函数]]为 $f_s (\mathbf{r}, \mathbf{v}, t)$，
数密度为
\[
n_s (\mathbf{r}, t) = \int f_s (\mathbf{r}, \mathbf{v}, t) \, d^3 \mathbf{v} ,
\]
平均流速为
\[
\mathbf{u}_s (\mathbf{r}, t) = \frac{1}{n_s} \int \mathbf{v} f_s (\mathbf{r}, \mathbf{v}, t) \, d^3 \mathbf{v} .
\]
则在三维空间中，第 $s$ 种粒子的**动理学温度** $T_s$ 定义为
\[
\frac{3}{2} k_\mathrm{B} T_s (\mathbf{r}, t)
= \frac{1}{n_s} \int \frac{1}{2} m_s \lvert \mathbf{v} - \mathbf{u}_s \rvert^2 f_s (\mathbf{r}, \mathbf{v}, t) \, d^3 \mathbf{v} ,
\]
其中 $k_\mathrm{B}$ 为 [[Boltzmann 常数]]。
:::

定义中减去平均流速 $\mathbf{u}_s$，是为了去掉整体流动的动能，
只保留粒子无规热运动的贡献。
系数 $3 / 2$ 来自三个平动自由度，每个自由度贡献 $k_\mathrm{B} T_s / 2$，
这与[[能量均分定理]]一致。

### 热力学定义

在平衡态[[热力学]]中的一些公理化描述，例如 [[Lieb–Yngvason 公理]]中，
热力学温度 $T$ 由[[熵]] $S$ 随内能 $E$ 的变化率定义：
\[
\frac{1}{T} = \left( \frac{\partial S}{\partial E} \right)_{V, N} .
\]
当系统处于热平衡，且粒子满足经典统计时，热力学温度与上述动理学温度一致。

## 性质

### 速度分布的宽度

由定义，动理学温度正比于速度分布的方差，即其宽度的平方。
在局部热平衡下，粒子的速度服从 [[Maxwell–Boltzmann 分布]]。
沿任意方向 $x$，一维的速度分布是[[正态分布]]：
\[
f_s (v_x) = n_s \sqrt{\frac{m_s}{2 \pi k_\mathrm{B} T_s}}
\exp \left( -\frac{m_s (v_x - u_{s,x})^2}{2 k_\mathrm{B} T_s} \right) .
\]
这一正态分布的标准差，即分布的特征半宽，称为**热速度**：
\[
v_{\mathrm{th},s} = \sqrt{\frac{k_\mathrm{B} T_s}{m_s}} .
\]
在粒子数相同，即曲线下的面积相同时，温度越高，分布曲线越低而宽；
温度越低，曲线越高而窄，如下图所示。

```tikz {caption="一维 Maxwell–Boltzmann 速度分布的宽度与温度的关系（两曲线下面积相等，$T_2 = 4 T_1$）"}
\usetikzlibrary{arrows.meta}
\begin{tikzpicture}[scale=1.15]
  % Axes
  \draw[-Stealth] (-3.6, 0) -- (3.7, 0) node[right] {$v_x$};
  \draw[-Stealth] (0, 0) -- (0, 2.8) node[above] {$f(v_x)$};
  \node[below] at (0, -0.05) {$u_x$};

  % Low temperature T1: sigma = 0.65, peak = 2.4
  \draw[thick, blue!75!black, domain=-3.2:3.2, samples=140]
    plot (\x, {2.4*exp(-(\x)^2 / 0.845)});
  \node[blue!75!black, right] at (0.55, 2.15) {低温 $T_1$};

  % Width arrow for T1 at y = 2.4 * exp(-0.5) ≈ 1.456
  \draw[blue!75!black, dashed] (-0.65, 0) -- (-0.65, 1.456);
  \draw[blue!75!black, dashed] (0.65, 0) -- (0.65, 1.456);
  \draw[Stealth-Stealth, blue!75!black] (-0.65, 1.456) -- (0.65, 1.456);
  \node[blue!75!black, above, fill=white, inner sep=1pt] at (0, 1.50) {$\sim \sqrt{k_\mathrm{B} T_1 / m}$};

  % High temperature T2 = 4 T1: sigma = 1.30, peak = 1.2
  \draw[thick, red!75!black, domain=-3.5:3.5, samples=140]
    plot (\x, {1.2*exp(-(\x)^2 / 3.38)});
  \node[red!75!black, right] at (1.35, 1.05) {高温 $T_2 > T_1$};

  % Width arrow for T2 at y = 1.2 * exp(-0.5) ≈ 0.728
  \draw[red!75!black, dashed] (-1.30, 0) -- (-1.30, 0.728);
  \draw[red!75!black, dashed] (1.30, 0) -- (1.30, 0.728);
  \draw[Stealth-Stealth, red!75!black] (-1.30, 0.728) -- (1.30, 0.728);
  \node[red!75!black, below, fill=white, inner sep=1pt] at (0, 0.68) {$\sim \sqrt{k_\mathrm{B} T_2 / m}$};
\end{tikzpicture}
```

### 多温度与各向异性温度

动理学定义不要求整个系统处于热平衡，因而在弱碰撞的[[等离子体]]中尤为重要：

- **多种粒子的不同温度**：由于[[电子]]与[[离子]]的质量相差悬殊，碰撞交换能量很慢，
  等离子体中常出现电子温度 $T_\mathrm{e}$ 与离子温度 $T_\mathrm{i}$ 长期不同的情形。

- **各向异性温度**：在强[[磁场]]中，粒子平行与垂直于磁场方向的速度分布宽度可以不同，
  分别对应**平行温度** $T_\parallel$（$1$ 个自由度）与**垂直温度** $T_\perp$（$2$ 个自由度）：
  \[
  \frac{1}{2} k_\mathrm{B} T_\parallel = \frac{1}{n} \int \frac{1}{2} m w_\parallel^2 f \, d^3 \mathbf{v} ,
  \qquad
  k_\mathrm{B} T_\perp = \frac{1}{n} \int \frac{1}{2} m w_\perp^2 f \, d^3 \mathbf{v} ,
  \]
  其中 $\mathbf{w} = \mathbf{v} - \mathbf{u}$。
  总的动理学温度则是两者的加权平均 $T = (T_\parallel + 2 T_\perp) / 3$。

## 单位

在[[国际单位制]]中，温度的单位为开尔文，记作 $\mathrm{K}$。
在[[等离子体物理]]与[[粒子物理]]中，由于 $k_\mathrm{B} T$ 直接表示特征热能，
也常用能量单位[[电子伏特]]（$\mathrm{eV}$）表示温度，换算关系为
\[
1 \, \mathrm{eV} / k_\mathrm{B} \approx 11\,605 \, \mathrm{K} .
\]

```terms
温度:
  en: temperature
  fr: température :f
  de: Temperatur :f
  ja: 温<おん>度<ど>
  ko: 온도
动理学温度:
  en: kinetic temperature
热速度:
  en: thermal velocity
平行温度:
  en: parallel temperature
垂直温度:
  en: perpendicular temperature
```
