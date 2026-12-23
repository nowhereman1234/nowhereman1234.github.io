---
title: 常见积分表 · 考研难度
date: 2026-12-23 19:04:49
updated: 2026-12-23 19:04:49
description: 考研数学常用的积分速查表：基本不定积分、分部积分结果、定积分常用结论、欧拉积分与积分技巧。
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---
## 一、基本不定积分（必须熟记）

| 积分 | 结果 | 条件 |
| --- | --- | --- |
| $\int k\,dx$ | $kx+C$ | $k$ 为常数 |
| $\int x^{\mu}\,dx$ | $\dfrac{x^{\mu+1}}{\mu+1}+C$ | $\mu\ne-1$ |
| $\int \dfrac{dx}{x}$ | $\ln\lvert x\rvert+C$ | |
| $\int a^{x}\,dx$ | $\dfrac{a^{x}}{\ln a}+C$ | $a>0,\ a\ne1$ |
| $\int e^{x}\,dx$ | $e^{x}+C$ | |
| $\int \sin x\,dx$ | $-\cos x+C$ | |
| $\int \cos x\,dx$ | $\sin x+C$ | |
| $\int \sec^{2}x\,dx$ | $\tan x+C$ | |
| $\int \csc^{2}x\,dx$ | $-\cot x+C$ | |
| $\int \sec x\tan x\,dx$ | $\sec x+C$ | |
| $\int \csc x\cot x\,dx$ | $-\csc x+C$ | |
| $\int \tan x\,dx$ | $-\ln\lvert\cos x\rvert+C$ | |
| $\int \cot x\,dx$ | $\ln\lvert\sin x\rvert+C$ | |
| $\int \sec x\,dx$ | $\ln\lvert\sec x+\tan x\rvert+C$ | |
| $\int \csc x\,dx$ | $\ln\lvert\csc x-\cot x\rvert+C$ | |
| $\int \dfrac{dx}{a^{2}+x^{2}}$ | $\dfrac{1}{a}\arctan\dfrac{x}{a}+C$ | $a>0$ |
| $\int \dfrac{dx}{x^{2}-a^{2}}$ | $\dfrac{1}{2a}\ln\left\lvert\dfrac{x-a}{x+a}\right\rvert+C$ | $a>0$ |
| $\int \dfrac{dx}{a^{2}-x^{2}}$ | $\dfrac{1}{2a}\ln\left\lvert\dfrac{a+x}{a-x}\right\rvert+C$ | $a>0$ |
| $\int \dfrac{dx}{\sqrt{a^{2}-x^{2}}}$ | $\arcsin\dfrac{x}{a}+C$ | $a>0$ |
| $\int \dfrac{dx}{\sqrt{x^{2}\pm a^{2}}}$ | $\ln\left\lvert x+\sqrt{x^{2}\pm a^{2}}\right\rvert+C$ | |
| $\int \sqrt{a^{2}-x^{2}}\,dx$ | $\dfrac{x}{2}\sqrt{a^{2}-x^{2}}+\dfrac{a^{2}}{2}\arcsin\dfrac{x}{a}+C$ | $a>0$ |
| $\int \sqrt{x^{2}\pm a^{2}}\,dx$ | $\dfrac{x}{2}\sqrt{x^{2}\pm a^{2}}\pm\dfrac{a^{2}}{2}\ln\left\lvert x+\sqrt{x^{2}\pm a^{2}}\right\rvert+C$ | |

## 二、分部积分常用结果

| 积分 | 结果 |
| --- | --- |
| $\int x e^{ax}\,dx$ | $e^{ax}\left(\dfrac{x}{a}-\dfrac{1}{a^{2}}\right)+C$ |
| $\int x^{2}e^{ax}\,dx$ | $e^{ax}\left(\dfrac{x^{2}}{a}-\dfrac{2x}{a^{2}}+\dfrac{2}{a^{3}}\right)+C$ |
| $\int x\sin x\,dx$ | $-x\cos x+\sin x+C$ |
| $\int x\cos x\,dx$ | $x\sin x+\cos x+C$ |
| $\int \ln x\,dx$ | $x\ln x-x+C$ |
| $\int x^{m}\ln x\,dx$ | $\dfrac{x^{m+1}}{m+1}\ln x-\dfrac{x^{m+1}}{(m+1)^{2}}+C$ |
| $\int \arctan x\,dx$ | $x\arctan x-\dfrac{1}{2}\ln(1+x^{2})+C$ |
| $\int \arcsin x\,dx$ | $x\arcsin x+\sqrt{1-x^{2}}+C$ |
| $\int e^{ax}\sin bx\,dx$ | $\dfrac{e^{ax}(a\sin bx-b\cos bx)}{a^{2}+b^{2}}+C$ |
| $\int e^{ax}\cos bx\,dx$ | $\dfrac{e^{ax}(a\cos bx+b\sin bx)}{a^{2}+b^{2}}+C$ |
| $\int \sin(\ln x)\,dx$ | $\dfrac{x}{2}\left(\sin\ln x-\cos\ln x\right)+C$ |
| $\int \cos(\ln x)\,dx$ | $\dfrac{x}{2}\left(\sin\ln x+\cos\ln x\right)+C$ |

## 三、定积分常用结论

### 1. 对称性与区间再现

$$
\int_{-a}^{a}f(x)\,\mathrm{d}x=
\begin{cases}
0, & f\ \text{为奇函数},\\[1mm]
2\displaystyle\int_0^{a}f(x)\,\mathrm{d}x, & f\ \text{为偶函数},
\end{cases}
$$

$$
\int_a^{b}f(x)\,\mathrm{d}x=\int_a^{b}f(a+b-x)\,\mathrm{d}x
$$

$$
\int_0^{\pi}x f(\sin x)\,\mathrm{d}x=\frac{\pi}{2}\int_0^{\pi}f(\sin x)\,\mathrm{d}x
$$

$$
\int_0^{\pi/2}f(\sin x)\,\mathrm{d}x=\int_0^{\pi/2}f(\cos x)\,\mathrm{d}x
$$

### 2. Wallis 公式

$$
\int_0^{\pi/2}\sin^{n}x\,\mathrm{d}x=\int_0^{\pi/2}\cos^{n}x\,\mathrm{d}x=
\begin{cases}
\dfrac{(n-1)!!}{n!!}\cdot\dfrac{\pi}{2}, & n\ \text{为偶数},\\[2mm]
\dfrac{(n-1)!!}{n!!}, & n\ \text{为奇数}.
\end{cases}
$$

### 3. 常见定积分值

| 积分 | 值 |
| --- | --- |
| $\int_0^{\pi/2}\ln\sin x\,\mathrm{d}x$ | $-\dfrac{\pi}{2}\ln 2$ |
| $\int_0^{1}\ln x\,\mathrm{d}x$ | $-1$ |
| $\int_0^{1}x^{m}(1-x)^{n}\,\mathrm{d}x$ | $\dfrac{m!\,n!}{(m+n+1)!}$ |
| $\int_0^{\pi}\dfrac{x\sin x}{1+\cos^{2}x}\,\mathrm{d}x$ | $\dfrac{\pi^{2}}{4}$ |
| $\int_0^{1}\dfrac{\ln x}{1-x}\,\mathrm{d}x$ | $-\dfrac{\pi^{2}}{6}$ |
| $\int_0^{+\infty}x^{n}e^{-x}\,\mathrm{d}x$ | $n!$ |
| $\int_0^{+\infty}e^{-x^{2}}\,\mathrm{d}x$ | $\dfrac{\sqrt{\pi}}{2}$ |
| $\int_0^{+\infty}\dfrac{\sin x}{x}\,\mathrm{d}x$ | $\dfrac{\pi}{2}$ |

### 4. 递推型

$$
\int\frac{\mathrm{d}x}{(x^{2}+a^{2})^{n}}
=\frac{x}{2(n-1)a^{2}(x^{2}+a^{2})^{n-1}}
+\frac{2n-3}{2(n-1)a^{2}}\int\frac{\mathrm{d}x}{(x^{2}+a^{2})^{n-1}}
$$

## 四、常用欧拉积分

$$
\Gamma(x)=\int_0^{+\infty}t^{x-1}e^{-t}\,\mathrm{d}t,\qquad
B(x,y)=\int_0^{1}t^{x-1}(1-t)^{y-1}\,\mathrm{d}t
$$

| 结论 | 值 |
| --- | --- |
| $\Gamma(n+1)$ | $n!$ |
| $\Gamma\left(\dfrac{1}{2}\right)$ | $\sqrt{\pi}$ |
| $\Gamma(x+1)$ | $x\Gamma(x)$ |
| $\Gamma(x)\Gamma(1-x)$ | $\dfrac{\pi}{\sin\pi x}$ |
| $B(x,y)$ | $\dfrac{\Gamma(x)\Gamma(y)}{\Gamma(x+y)}$ |

## 五、技巧清单

| 被积函数类型 | 处理办法 |
| --- | --- |
| 有理函数 $\dfrac{P(x)}{Q(x)}$ | 部分分式分解 |
| 三角有理式 $R(\sin x,\cos x)$ | 万能代换 $t=\tan\dfrac{x}{2}$；或 $\sin x,\cos x$ 同时变号时用 $t=\tan x$ |
| $\sin x,\cos x$ 的整数幂 | 奇次幂拆出一个凑微分；偶次幂降幂 |
| 含 $\sqrt{a^{2}-x^{2}}$ | 令 $x=a\sin t$ |
| 含 $\sqrt{x^{2}+a^{2}}$ | 令 $x=a\tan t$ |
| 含 $\sqrt{x^{2}-a^{2}}$ | 令 $x=a\sec t$ |
| 含 $\sqrt[n]{ax+b}$ | 令 $\sqrt[n]{ax+b}=t$（一次根式） |
| 含 $\ln x$、$\arctan x$、$\arcsin x$ | 分部积分时**留作 $u$** |
| 含 $e^{x}$、$\sin x$、$\cos x$ | 分部积分时**凑进 $\mathrm{d}v$** |
| 定积分算不出原函数 | 考虑**对称性**、**区间再现**、**周期性** |
