---
title: 真空介电常数
aliases: [真空电容率, 电常数]
categories: [电动力学]
---

在[[电动力学]]中，**真空介电常数**是出现在真空中电场方程里的基本物理常量，
记作 $\varepsilon_0$，也称为**真空电容率**或**电常数**。
它出现在 [[Coulomb 力]]、[[Gauß 定律]]等公式中，
例如真空中相距 $r$ 的两个点电荷 $q_1$、$q_2$ 之间的 Coulomb 力大小为
$\lvert q_1 q_2 \rvert / (4 \pi \varepsilon_0 r^2)$。
大致来说，$\varepsilon_0$ 是把电荷的单位与力学单位联系起来的换算因子，
其数值取决于单位制的选取；
在 [[Gauß 单位制]]中，相应的公式里没有这一常数。

## 定义与数值

在[[国际单位制]]中，真空介电常数满足 $\varepsilon_0 = e^2 / (2 \alpha h c)$，
其中 $e$ 为[[元电荷]]，$\alpha$ 为[[精细结构常数]]，$h$ 为 [[Planck 常数]]，
$c$ 为真空[[光速]]。
其推荐值约为
\[
\varepsilon_0 \approx 8.854\,187\,818\,8 \times 10^{-12} \, \mathrm{F} \, \mathrm{m}^{-1} ,
\]
其中 $\mathrm{F} \, \mathrm{m}^{-1} = \mathrm{C}^2 \, \mathrm{N}^{-1} \, \mathrm{m}^{-2}$。
它与[[真空磁导率]] $\mu_0$ 满足 $\varepsilon_0 \mu_0 c^2 = 1$。

在 2019 年国际单位制重新定义之前，$\mu_0$ 与 $c$ 均为精确值，
故 $\varepsilon_0 = 1 / (\mu_0 c^2)$ 也是精确值；
重新定义将 $e$ 与 $h$ 固定为精确值后，
$\varepsilon_0$ 改为通过精细结构常数由实验测定。

## 性质

- **本构关系**：在真空中，
  电位移矢量 $\mathbf{D}$ 与电场强度 $\mathbf{E}$ 满足 $\mathbf{D} = \varepsilon_0 \mathbf{E}$。

- **Coulomb 力**：
  真空中相距 $r$ 的两个静止点电荷 $q_1$、$q_2$ 之间的 [[Coulomb 力]]大小为
  $\lvert q_1 q_2 \rvert / (4 \pi \varepsilon_0 r^2)$。

- **Maxwell 方程组**：
  真空中的 [[Gauß 定律]]可写为 $\nabla \cdot \mathbf{E} = \rho / \varepsilon_0$，
  其中 $\rho$ 为电荷密度。

```terms
真空介电常数:
  en: vacuum permittivity
  fr: permittivité du vide :f
  de: elektrische Feldkonstante :f
  ja: 真<しん>空<くう>の誘<ゆう>電<でん>率<りつ>
  ko: 진공 유전율
```
