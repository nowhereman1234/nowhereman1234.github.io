---
title: 常见级数速查表
date: 2026-12-27 14:09:35
updated: 2026-12-27 14:09:35
description: 常见数项级数的敛散性与求和速查：几何级数、p 级数、调和级数、交错级数、裂项级数、阶乘型级数，以及判别法的使用顺序。
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---
## 一、必背的四个

| 级数 | 敛散性 | 和 |
| --- | --- | --- |
| **几何级数** $\sum\limits_{n=0}^{\infty}q^{n}$ | $\lvert q\rvert<1$ 收敛；$\lvert q\rvert\ge1$ 发散 | $\dfrac{1}{1-q}$ |
| **$p$ 级数** $\sum\limits_{n=1}^{\infty}\dfrac{1}{n^{p}}$ | $p>1$ 收敛；$p\le1$ 发散 | $p=2$ 时为 $\dfrac{\pi^2}{6}$ |
| **调和级数** $\sum\limits_{n=1}^{\infty}\dfrac1n$ | **发散** | — |
| **交错调和级数** $\sum\limits_{n=1}^{\infty}\dfrac{(-1)^{n+1}}{n}$ | 条件收敛 | $\ln 2$ |

## 二、和可以求出来的级数

| 级数 | 和 |
| --- | --- |
| $\sum\limits_{n=1}^{\infty}\dfrac{1}{n^{2}}$ | $\dfrac{\pi^{2}}{6}$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{1}{n^{4}}$ | $\dfrac{\pi^{4}}{90}$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{(-1)^{n+1}}{n^{2}}$ | $\dfrac{\pi^{2}}{12}$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{1}{(2n-1)^{2}}$ | $\dfrac{\pi^{2}}{8}$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{(-1)^{n+1}}{2n-1}$ | $\dfrac{\pi}{4}$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{(-1)^{n+1}}{(2n-1)^{3}}$ | $\dfrac{\pi^{3}}{32}$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{1}{n(n+1)}$ | $1$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{1}{n(n+1)(n+2)}$ | $\dfrac14$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{1}{n(n+1)(n+2)(n+3)}$ | $\dfrac{1}{18}$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{1}{n(n+2)}$ | $\dfrac34$ |
| $\sum\limits_{n=2}^{\infty}\dfrac{1}{n^{2}-1}$ | $\dfrac34$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{n}{2^{n}}$ | $2$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{n^{2}}{2^{n}}$ | $6$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{1}{n\cdot 2^{n}}$ | $\ln 2$ |
| $\sum\limits_{n=0}^{\infty}\dfrac{x^{n}}{n!}$ | $\mathrm{e}^{x}$ |
| $\sum\limits_{n=0}^{\infty}\dfrac{(-1)^{n}}{n!}$ | $\mathrm{e}^{-1}$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{1}{n!}$ | $\mathrm{e}-1$ |
| $\sum\limits_{n=1}^{\infty}\dfrac{n}{n!}$ | $\mathrm{e}$ |

> 一般地，$\displaystyle\sum_{n=1}^{\infty}\frac{1}{n(n+1)\cdots(n+k)}=\frac{1}{k\cdot k!}$（裂项）。
> $\displaystyle\sum_{n=1}^{\infty}\frac{1}{n^{3}}=\zeta(3)$（无初等闭式），$\zeta(2)=\frac{\pi^2}{6}$。

## 三、常见的敛散性判断（考研例题型）

| 级数 | 结论 | 依据 |
| --- | --- | --- |
| $\sum\dfrac{1}{\sqrt n}$ | 发散 | $p=\frac12\le1$ |
| $\sum\dfrac{1}{n^{3/2}}$ | 收敛 | $p=\frac32>1$ |
| $\sum\sin\dfrac1n$ | 发散 | $\sin\frac1n\sim\frac1n$ |
| $\sum\dfrac{1}{n^{1+1/n}}$ | 发散 | $n^{1+1/n}\sim n$ |
| $\sum\dfrac{1}{n\ln n}$ | 发散 | 柯西积分判别法 |
| $\sum\dfrac{1}{n(\ln n)^{2}}$ | 收敛 | 柯西积分判别法 |
| $\sum\dfrac{1}{n\ln n\ln\ln n}$ | 发散 | 柯西积分判别法 |
| $\sum\dfrac{1}{(\ln n)^{\ln n}}$ | 收敛 | $(\ln n)^{\ln n}>n^{2}$（$n$ 大时） |
| $\sum\dfrac{n!}{n^{n}}$ | 收敛 | 比值 $\to\frac1e<1$ |
| $\sum\dfrac{2^{n}n!}{n^{n}}$ | 收敛 | 比值 $\to\frac{2}{e}<1$ |
| $\sum\dfrac{n!}{2^{n}}$ | 发散 | 比值 $\to\infty$ |
| $\sum\dfrac{(n!)^{2}}{(2n)!}$ | 收敛 | 比值 $\to\frac14$ |
| $\sum\dfrac{1}{n^{2}+1}$ | 收敛 | $<\dfrac{1}{n^{2}}$ |
| $\sum\dfrac{n}{2^{n}}$ | 收敛 | 比值 $\to\frac12$ |
| $\sum\dfrac{(-1)^{n}}{\sqrt n}$ | 条件收敛 | 莱布尼茨；$\sum\frac1{\sqrt n}$ 发散 |
| $\sum\dfrac{(-1)^{n+1}}{n\ln n}$ | 条件收敛 | 莱布尼茨；取绝对值发散 |
| $\sum\dfrac{\sin n}{n}$ | 条件收敛 | 狄利克雷判别法 |
| $\sum\dfrac{\cos n}{n}$ | 条件收敛 | 狄利克雷判别法 |
| $\sum\dfrac{\sin n}{n^{2}}$ | 绝对收敛 | $\left\lvert\sin n\right\rvert\le1$ |
| $\sum(-1)^{n}\dfrac{n}{n+1}$ | 发散 | 一般项不趋于 $0$ |
| $\sum\left(\dfrac{n}{n+1}\right)^{n}$ | 发散 | 一般项 $\to\mathrm{e}^{-1}\ne0$ |
| $\sum\dfrac{1}{n\cdot 2^{n}}$ | 收敛 | 比值 / 比较 |
| $\sum\dfrac{1}{n!}$ | 收敛 | 比值 |

## 四、判别法怎么选（顺序）

| 先看什么 | 用什么 |
| --- | --- |
| $\lvert u_n\rvert$ **不趋于 $0$** | 直接判**发散**（性质 4） |
| 是正项级数 | ① 比较判别法（含极限形式）② 比值（达朗贝尔）③ 根值（柯西）④ 积分判别法 |
| 一般项含**阶乘、$n^n$、$a^n$** | 比值判别法（达朗贝尔） |
| 一般项含**$n$ 次方根** | 根值判别法（柯西） |
| 分母是 $\ln$ 型的乘积 | 柯西积分判别法 |
| 交错级数 | 莱布尼茨定理；再判绝对收敛 |
| $\sum\sin nx$、$\sum\cos nx$ 类 | 狄利克雷判别法 |
| 已知 $\sum b_n$ 收敛，再乘上单调有界因子 | 阿贝尔判别法 |

## 五、两个常用技巧

**裂项（telescoping）**

$$
\frac{1}{n(n+1)}=\frac1n-\frac{1}{n+1},
$$

这是求 $\sum\frac{1}{n(n+1)}$、$\sum\frac{1}{n(n+1)(n+2)}$ 这类和的关键。

**错位相减 / 幂级数**

对 $\sum nq^{n}$、$\sum n^{2}q^{n}$ 这类「等差 $\times$ 等比」的级数，用**错位相减法**（或对 $\frac1{1-q}=\sum q^n$ 求导）即可求和：

$$
\sum_{n=1}^{\infty}nq^{n}=\frac{q}{(1-q)^{2}},\qquad
\sum_{n=1}^{\infty}n^{2}q^{n}=\frac{q(1+q)}{(1-q)^{3}}\qquad(\lvert q\rvert<1).
$$
