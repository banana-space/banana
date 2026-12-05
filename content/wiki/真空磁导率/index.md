---
title: 真空磁导率
aliases: [真空导磁率, 磁常数]
categories: [电动力学]
---

在[[电动力学]]中，**真空磁导率**（又称为**磁常数**）是联系[[电流]]与真空中[[磁场]]的基本物理常量，
记作 $\mu_0$。

## 定义与数值

在[[国际单位制]]中，真空磁导率满足关系 $\mu_0 = \frac{2 \alpha h}{e^2 c}$，
其中 $\alpha$ 为[[精细结构常数]]、$h$ 为 [[Planck 常数]]、$e$ 为[[元电荷]]、$c$ 为真空[[光速]]。
其推荐数值约为
\[
\mu_0 \approx 1.256\,637\,061\,27 \times 10^{-6} \, \mathrm{N}\,\mathrm{A}^{-2}
\quad
\text{（即 } \mathrm{H}\,\mathrm{m}^{-1}\text{）} ,
\]
且与[[真空介电常数]] $\varepsilon_0$ 满足 $\varepsilon_0 \mu_0 c^2 = 1$。

在 2019 年国际单位制重新定义之前，安培由平行载流导线间的磁力定义，
$\mu_0$ 曾被人为固定为精确值 $4\pi \times 10^{-7}\,\mathrm{N}\,\mathrm{A}^{-2}$；
重新定义将 $e$ 固定为精确值后，$\mu_0$ 改为通过精细结构常数实验测定，
其数值仍极接近 $4\pi \times 10^{-7}\,\mathrm{N}\,\mathrm{A}^{-2}$。

## 性质

- **电磁本构关系**：在真空中，
  [[磁感应强度]] $\mathbf{B}$ 与磁场强度 $\mathbf{H}$ 满足 $\mathbf{B} = \mu_0 \mathbf{H}$。
- **稳恒磁场**：在 [[Maxwell 方程组]]中，
  真空稳恒电流激发的磁场满足 $\nabla \times \mathbf{B} = \mu_0 \mathbf{J}$；两根相距 $d$、
  通有电流 $I_1, I_2$ 的无限长平行直导线，
  单位长度所受磁力大小为 $\frac{\mu_0}{2\pi} \frac{I_1 I_2}{d}$。
- **电磁波传播**：
  与 $\varepsilon_0$ 共同决定真空光速 $c = 1/\sqrt{\varepsilon_0 \mu_0}$ 与真空波阻抗
  $Z_0 = \sqrt{\mu_0 / \varepsilon_0} = \mu_0 c \approx 376.73\,\Omega$。

```terms
真空磁导率:
  en: vacuum permeability
  fr: perméabilité du vide :f
  de: magnetische Feldkonstante :f
  ja: '[真空の透磁率]<しんくうのとうじりつ>'
  ko: 진공 투자율
```
