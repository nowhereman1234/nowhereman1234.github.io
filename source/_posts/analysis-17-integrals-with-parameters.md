---
title: 数分笔记 · 第十七章 含参变量的积分
date: 2026-12-21 15:41:00
updated: 2026-12-21 15:41:00
description: 第十七章含参变量积分的复习提纲：含参变量积分的定义，以及三个求积/求导的例题。
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---

![第十七章 含参变量的积分 思维导图](/img/mindmap/ch17.png)

## 含参变量的积分

### 定义与定理

**定义**　设函数 $f(x,y)$ 在矩形 $[a,b;c,d]$（即 $a\le x\le b,\ c\le y\le d$）上连续。如果把 $y$ 固定为 $[c,d]$ 上的一点 $y_0$，函数 $f(x,y_0)$ 就成为一个变量 $x$ 的函数了。若这个函数在 $[a,b]$ 上可积，则 $\int_a^b f(x,y_0)\,\mathrm{d}x$ 就是一个唯一确定的数，这个数当然与 $y_0$ 有关。当 $y$ 在 $[c,d]$ 上变动时，所得到的积分值一般说来是不同的，记为

$$
I(y)=\int_a^b f(x,y)\,\mathrm{d}x,
$$

它是 $y$ 的函数，定义域为 $[c,d]$。称积分 $\int_a^b f(x,y)\,\mathrm{d}x$ 为含参变量的积分，参变量是 $y$。

### 例题

**例 1**　设 $F(y)=\int_y^{y^2}\dfrac{\sin yx}{x}\,\mathrm{d}x$，求 $F'(y)$。

**解**　容易知道定理 4 的条件是满足的，应用定理 4，有

$$
F'(y)=\int_y^{y^2}\cos yx\,\mathrm{d}x+2y\cdot\frac{\sin y^3}{y^2}-1\cdot\frac{\sin y^2}{y}
$$

$$
=\left.\frac{\sin yx}{y}\right|_y^{y^2}+\frac{2\sin y^3}{y}-\frac{\sin y^2}{y}=\frac{3\sin y^3-2\sin y^2}{y}.
$$

**例 2**　求 $I(\theta)=\int_0^\pi\ln(1+\theta\cos x)\,\mathrm{d}x$，其中 $|\theta|<1$。

**解**　利用积分号下求导数来求这个积分。对 $|\theta|<1$ 中任一定值 $\theta$，一定存在 $b$，使 $|\theta|\le b<1$。这时 $f(x,\theta)$ 和 $f_\theta(x,\theta)$ 是 $0\le x\le\pi$，$-b\le\theta\le b$ 上的连续函数，利用定理 2，有

$$
I'(\theta)=\int_0^\pi\frac{\cos x}{1+\theta\cos x}\,\mathrm{d}x=\frac{1}{\theta}\int_0^\pi\left(1-\frac{1}{1+\theta\cos x}\right)\mathrm{d}x
$$

$$
=\frac{\pi}{\theta}-\frac{1}{\theta}\int_0^\pi\frac{\mathrm{d}x}{1+\theta\cos x},
$$

对最后一个积分，作代换 $t=\tan\dfrac{x}{2}$，求得一个原函数

$$
\int\frac{\mathrm{d}x}{1+\theta\cos x}=\int\frac{\dfrac{2}{1+t^2}\,\mathrm{d}t}{1+\theta\dfrac{1-t^2}{1+t^2}}=\int\frac{2\,\mathrm{d}t}{(1+\theta)+(1-\theta)t^2}
$$

$$
=\frac{2}{\sqrt{1-\theta^2}}\arctan\left(\sqrt{\frac{1-\theta}{1+\theta}}\tan\frac{x}{2}\right),
$$

所以

$$
I'(\theta)=\frac{\pi}{\theta}-\frac{2}{\theta\sqrt{1-\theta^2}}\cdot\frac{\pi}{2}=\pi\left(\frac{1}{\theta}-\frac{1}{\theta\sqrt{1-\theta^2}}\right),
$$

这个结论对于 $-1<\theta<1$ 中一切 $\theta$ 是成立的。

再对 $\theta$ 积分，得

$$
I(\theta)=\pi\left(\ln\theta+\ln\frac{1+\sqrt{1-\theta^2}}{\theta}\right)+C=\pi\ln(1+\sqrt{1-\theta^2})+C,
$$

现在再来确定常数 $C$。由原来的定义知 $I(0)=0$，于是由上面的式子得

$$
C=-\pi\ln 2=\pi\ln\frac{1}{2},
$$

最后得

$$
I(\theta)=\pi\ln\frac{1+\sqrt{1-\theta^2}}{2}.
$$

**例 3**　求 $I=\int_0^1\dfrac{x^b-x^a}{\ln x}\,\mathrm{d}x$（$a>0,b>0$）。

**解**　已经知道

$$
\int_a^b x^y\,\mathrm{d}y=\frac{x^b-x^a}{\ln x},
$$

所以

$$
I=\int_0^1\mathrm{d}x\int_a^b x^y\,\mathrm{d}y,
$$

变换积分顺序得（定理 5 的条件是满足的）

$$
I=\int_a^b\mathrm{d}y\int_0^1 x^y\,\mathrm{d}x=\int_a^b\frac{1}{1+y}\,\mathrm{d}y=\ln\frac{1+b}{1+a}.
$$
