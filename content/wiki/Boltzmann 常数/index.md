---
title: Boltzmann 常数
aliases: [玻尔兹曼常数, 玻尔兹曼常量]
categories: [统计物理]
---

在[[统计物理]]与[[热力学]]中，**Boltzmann 常数**是联系[[温度]]与能量的基本物理常量，
记作 $k_\mathrm{B}$，也记作 $k$。
大致来说，温度为 $T$ 时，微观粒子热运动的典型能量是 $k_\mathrm{B} T$ 的量级；
例如在室温下，$k_\mathrm{B} T$ 约为 $0.026 \, \mathrm{eV}$。
因此，在统计物理的公式中，温度通常以 $k_\mathrm{B} T$ 的组合出现；
在[[自然单位制]]中常取 $k_\mathrm{B} = 1$，此时温度直接以能量为单位。

## 定义与数值

在[[国际单位制]]中，Boltzmann 常数取为精确值
\[
k_\mathrm{B} = 1.380\,649 \times 10^{-23} \, \mathrm{J} \, \mathrm{K}^{-1} .
\]
自 2019 年国际单位制重新定义起，开尔文（$\mathrm{K}$）不再由水的三相点定义，
而是由 $k_\mathrm{B}$ 的上述精确值定义，
从而把宏观的热力学温度直接与微观粒子的能量联系起来。

## 性质

- **Boltzmann 分布**：在[[热平衡]]下，
  能量为 $E$ 的微观状态出现的概率正比于 Boltzmann 因子 $\mathrm{e}^{-E / k_\mathrm{B} T}$，
  其中 $T$ 为热力学温度。

- **能量均分**：在经典统计力学中，
  温度为 $T$ 的系统的每个二次自由度的平均热能为 $k_\mathrm{B} T / 2$。

- **熵的统计定义**：
  孤立系统的[[熵]] $S$ 与微观状态数 $\Omega$ 满足 Boltzmann 公式 $S = k_\mathrm{B} \ln \Omega$。

- **与气体常数的关系**：
  理想气体常数 $R$ 与 [[Avogadro 常数]] $N_\mathrm{A}$ 满足 $R = N_\mathrm{A} k_\mathrm{B}$。

```terms
Boltzmann 常数:
  en: Boltzmann constant
  fr: constante de Boltzmann :f
  de: Boltzmann-Konstante :f
  ja: Boltzmann 定<てい>数<すう>
  ko: Boltzmann 상수
```
