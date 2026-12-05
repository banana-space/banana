---
title: 等离子体频率
aliases: [Langmuir 频率]
categories: [等离子体物理]
navboxes: [等离子体物理]
---

在[[等离子体物理]]中，**等离子体频率**是[[等离子体]]中较轻的[[电子]]在较重的[[离子]]背景下集体振荡的特征角频率，
通常记作 $\omega_\mathrm{pe}$（或简称 $\omega_\mathrm{p}$）。

大致来说，当等离子体中的电子整体相对离子发生微小偏移时，
正负电荷分离会产生一个将电子拉回平衡位置的静电场；
由于电子具有惯性，它们会越过平衡位置并在离子背景附近来回做简谐振荡，
这种集体振荡的频率就是等离子体频率。

## 定义

本条目采用[[国际单位制]]。

::: definition [等离子体频率]
设等离子体中的电子数密度为 $n_\mathrm{e}$、电子质量为 $m_\mathrm{e}$，则电子**等离子体频率**定义为
\[
\omega_\mathrm{pe} = \sqrt{\frac{n_\mathrm{e} e^2}{\varepsilon_0 m_\mathrm{e}}} ,
\]
其中 $e$ 为[[元电荷]]，$\varepsilon_0$ 为[[真空介电常数]]。
:::

更一般地，对电荷为 $q_s$、质量为 $m_s$、数密度为 $n_s$ 的第 $s$ 种带电粒子，其等离子体频率定义为
\[
\omega_{\mathrm{p}s} = \sqrt{\frac{n_s q_s^2}{\varepsilon_0 m_s}} ,
\]
系统的总等离子体频率满足 $\omega_\mathrm{p}^2 = \sum_s \omega_{\mathrm{p}s}^2$。
由于离子质量远大于电子质量（$m_\mathrm{i} \gg m_\mathrm{e}$），通常电子项占绝对主导，
$\omega_\mathrm{p} \approx \omega_\mathrm{pe}$。

## 推导

考虑一团均匀、[[准中性]]的冷等离子体，未扰动的电子与一价正离子数密度均为 $n_\mathrm{e}$。
离子比电子重得多，在电子振荡的时间尺度上可视为固定不动的均匀正电荷背景。

假设电子整体沿 $x$ 方向发生均匀微小位移 $\xi(t)$，
则在等离子体边界处会出现净面电荷密度 $\pm e n_\mathrm{e} \xi$。
由 [[Gauss 定律]]，电荷分离在内部产生均匀的恢复电场
\[
E_x = \frac{e n_\mathrm{e}}{\varepsilon_0} \xi .
\]
每个电子受到的恢复力为 $-e E_x$，
代入牛顿第二定律 $m_\mathrm{e} \frac{\mathrm{d}^2 \xi}{\mathrm{d} t^2} = -e E_x$，得
\[
\frac{\mathrm{d}^2 \xi}{\mathrm{d} t^2} + \frac{n_\mathrm{e} e^2}{\varepsilon_0 m_\mathrm{e}} \xi = 0 .
\]
此即简谐振动方程，
其角频率正是 $\omega_\mathrm{pe} = \sqrt{\frac{n_\mathrm{e} e^2}{\varepsilon_0 m_\mathrm{e}}}$。

## 性质

- **碰撞判据**：只有当 $\omega_\mathrm{pe}$ 远大于粒子间的[[碰撞频率]] $\nu$ 时，
  电子的集体电磁振荡才不会被频繁碰撞打断，系统才表现为等离子体。
- **与 Debye 长度的关系**：
  设电子热速度 $v_{\mathrm{th,e}} = \sqrt{k_\mathrm{B} T_\mathrm{e} / m_\mathrm{e}}$，
  则 [[Debye 长度]]为 $\lambda_\mathrm{D} = v_{\mathrm{th,e}} / \omega_\mathrm{pe}$，
  即电子在振荡特征时间 $1/\omega_\mathrm{pe}$ 内以热速度走过的距离。
- **电磁波截止**：在无磁化冷等离子体中，
  横电磁波的色散关系为 $\omega^2 = \omega_\mathrm{pe}^2 + c^2 k^2$。
  只有频率 $\omega > \omega_\mathrm{pe}$ 的电磁波才能穿透等离子体，
  频率低于 $\omega_\mathrm{pe}$ 的电磁波会被反射（例如地球电离层反射短波无线电信号）。
- **与 Langmuir 波的关系**：在零温近似下，上述电子振荡的频率与波矢 $k$ 无关，群速度为零；
  计入电子热压强后，振荡会以 [[Langmuir 波]]的形式传播，
  其色散关系为 $\omega^2 = \omega_\mathrm{pe}^2 + 3 k^2 v_{\mathrm{th,e}}^2$。

```terms
等离子体频率:
  en: plasma frequency
  fr: fréquence plasma :f
  de: Plasmafrequenz :f
  ja: '[プラズマ周波数]<プラズマしゅうはすう>'
  ko: 플라즈마 진동수
```
