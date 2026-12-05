---
title: 真空磁导率
aliases: [真空导磁率, 磁常数]
categories: [电动力学]
---

在[[电动力学]]中，**真空磁导率**是出现在真空中磁场方程里的基本物理常量，
记作 $\mu_0$，也称为**磁常数**。
它出现在 [[Ampère 定律]]、平行电流之间的作用力等公式中。
与[[真空介电常数]] $\varepsilon_0$ 一样，它是由单位制的选取决定的换算因子。
两者满足 $\varepsilon_0 \mu_0 c^2 = 1$，其中 $c$ 为真空[[光速]]：
真空中电磁波的速度 $1 / \sqrt{\varepsilon_0 \mu_0}$ 恰好等于光速，
这使 Maxwell 认识到光是电磁波。

## 定义与数值

在[[国际单位制]]中，真空磁导率满足 $\mu_0 = 2 \alpha h / (e^2 c)$，
其中 $\alpha$ 为[[精细结构常数]]，$h$ 为 [[Planck 常数]]，$e$ 为[[元电荷]]。
其推荐值约为
\[
\mu_0 \approx 1.256\,637\,061\,27 \times 10^{-6} \, \mathrm{N} \, \mathrm{A}^{-2} ,
\]
其中 $\mathrm{N} \, \mathrm{A}^{-2} = \mathrm{H} \, \mathrm{m}^{-1}$。

在 2019 年国际单位制重新定义之前，安培由平行载流导线间的磁力定义，
$\mu_0$ 因此固定为精确值 $4 \pi \times 10^{-7} \, \mathrm{N} \, \mathrm{A}^{-2}$；
重新定义将 $e$ 与 $h$ 固定为精确值后，
$\mu_0$ 改为通过精细结构常数由实验测定，
其数值仍极接近 $4 \pi \times 10^{-7} \, \mathrm{N} \, \mathrm{A}^{-2}$。

## 性质

- **本构关系**：在真空中，
  [[磁感应强度]] $\mathbf{B}$ 与磁场强度 $\mathbf{H}$ 满足 $\mathbf{B} = \mu_0 \mathbf{H}$。

- **稳恒磁场**：由 [[Maxwell 方程组]]，
  真空中稳恒电流激发的磁场满足 $\nabla \times \mathbf{B} = \mu_0 \mathbf{J}$。
  两根相距 $d$、通有电流 $I_1$、$I_2$ 的无限长平行直导线之间，
  单位长度所受磁力的大小为 $\mu_0 I_1 I_2 / (2 \pi d)$。

- **电磁波的传播**：
  $\mu_0$ 与 $\varepsilon_0$ 共同决定真空光速 $c = 1 / \sqrt{\varepsilon_0 \mu_0}$
  与真空波阻抗 $Z_0 = \sqrt{\mu_0 / \varepsilon_0} = \mu_0 c \approx 376.73 \, \Omega$。

```terms
真空磁导率:
  en: vacuum permeability
  fr: perméabilité du vide :f
  de: magnetische Feldkonstante :f
  ja: 真<しん>空<くう>の透<とう>磁<じ>率<りつ>
  ko: 진공 투자율
```
