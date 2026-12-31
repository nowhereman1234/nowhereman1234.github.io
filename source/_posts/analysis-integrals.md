---
title: 数学分析常考积分
date: 2026-12-31 17:00:07
updated: 2026-12-31 17:00:07
description: 数学分析课程里常考的定积分、反常积分、欧拉积分、含参变量积分，以及用级数求和的积分值速查。
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---
> 基础的不定积分见〈常见积分表 · 考研难度〉。这里偏**数学分析**的常考内容：定积分技巧、反常积分基准、欧拉积分、含参变量积分、用级数求和。

## 一、对称性与区间再现

| 积分 | 值 / 做法 |
| --- | --- |
| $\displaystyle\int_0^{\pi}x f(\sin x)\,\mathrm dx$ | $=\dfrac{\pi}{2}\displaystyle\int_0^{\pi}f(\sin x)\,\mathrm dx$ |
| $\displaystyle\int_0^{\pi-x}f$ | $\displaystyle\int_a^b f(x)\,\mathrm dx=\int_a^b f(a+b-x)\,\mathrm dx$（区间再现） |
| $\displaystyle\int_0^{\pi/2}\frac{\sin x}{\sin x+\cos x}\,\mathrm dx$ | $\dfrac{\pi}{4}$（令 $x\to\frac{\pi}{2}-x$） |
| $\displaystyle\int_0^{+\infty}\frac{\mathrm dx}{(1+x^{2})(1+x^{a})}$ | $\dfrac{\pi}{4}$（任意的 $a$，令 $x\to1/x$） |
| $\displaystyle\int_0^{1}\frac{\ln(1+x)}{1+x^{2}}\,\mathrm dx$ | $\dfrac{\pi}{8}\ln 2$（令 $x=\tan t$，再把 $t\to\frac{\pi}{4}-t$） |

## 二、Wallis 公式与递推

$$
I_n=\int_0^{\pi/2}\sin^{n}x\,\mathrm dx=\int_0^{\pi/2}\cos^{n}x\,\mathrm dx
=\begin{cases}
\dfrac{(n-1)!!}{n!!}\cdot\dfrac{\pi}{2}, & n\ \text{为偶数},\\[2mm]
\dfrac{(n-1)!!}{n!!}, & n\ \text{为奇数}.
\end{cases}
$$

**推广（欧拉积分形式）**：对 $m,n>-1$，

$$
\int_0^{\pi/2}\sin^{m}x\cos^{n}x\,\mathrm dx
=\frac12 B\!\left(\frac{m+1}{2},\frac{n+1}{2}\right).
$$

## 三、反常积分的“基准”

| 积分 | 收敛性 / 值 |
| --- | --- |
| $\displaystyle\int_1^{+\infty}\frac{\mathrm dx}{x^{p}}$ | 收敛 $\iff p>1$ |
| $\displaystyle\int_0^{1}\frac{\mathrm dx}{x^{p}}$ | 收敛 $\iff p<1$ |
| $\displaystyle\int_0^{+\infty}\mathrm e^{-x^{2}}\,\mathrm dx$ | $\dfrac{\sqrt{\pi}}{2}$ |
| $\displaystyle\int_0^{+\infty}\frac{\sin x}{x}\,\mathrm dx$ | $\dfrac{\pi}{2}$ |
| $\displaystyle\int_0^{+\infty}\sin x^{2}\,\mathrm dx=\int_0^{+\infty}\cos x^{2}\,\mathrm dx$ | $\dfrac{\sqrt{2\pi}}{4}$ |
| $\displaystyle\int_0^{+\infty}x^{n}\mathrm e^{-x}\,\mathrm dx$ | $n!$ |
| $\displaystyle\int_0^{+\infty}\frac{\mathrm dx}{1+x^{2}}$ | $\dfrac{\pi}{2}$ |
| $\displaystyle\int_0^{+\infty}\frac{\mathrm dx}{1+x^{4}}$ | $\dfrac{\pi}{2\sqrt 2}$ |
| $\displaystyle\int_0^{+\infty}\frac{\mathrm dx}{1+x^{3}}$ | $\dfrac{2\pi}{3\sqrt 3}$ |
| $\displaystyle\int_0^{+\infty}\mathrm e^{-ax}\cos bx\,\mathrm dx$ | $\dfrac{a}{a^{2}+b^{2}}\ (a>0)$ |
| $\displaystyle\int_0^{+\infty}\mathrm e^{-ax}\sin bx\,\mathrm dx$ | $\dfrac{b}{a^{2}+b^{2}}\ (a>0)$ |

## 四、欧拉积分（$B$ 函数与 $\Gamma$ 函数）

$$
\Gamma(s)=\int_0^{+\infty}x^{s-1}\mathrm e^{-x}\,\mathrm dx\ (s>0),\qquad
B(p,q)=\int_0^{1}x^{p-1}(1-x)^{q-1}\,\mathrm dx\ (p,q>0).
$$

| 结论 | 值 / 关系 |
| --- | --- |
| $\Gamma(n+1)$ | $n!$ |
| $\Gamma\!\left(\frac12\right)$ | $\sqrt{\pi}$ |
| 递推 | $\Gamma(s+1)=s\Gamma(s)$ |
| 余元公式 | $\Gamma(s)\Gamma(1-s)=\dfrac{\pi}{\sin\pi s}$ |
| $B$ 与 $\Gamma$ | $B(p,q)=\dfrac{\Gamma(p)\Gamma(q)}{\Gamma(p+q)}$ |

**两个常用积分**：

$$
\int_0^{\pi/2}\sin^{2a-1}x\cos^{2b-1}x\,\mathrm dx=\frac12 B(a,b),
$$

$$
\int_0^{+\infty}\frac{x^{a-1}}{1+x}\,\mathrm dx=\frac{\pi}{\sin\pi a}\qquad(0<a<1).
$$

## 五、含参变量积分（积分号下求导）

| 积分 | 值 |
| --- | --- |
| $\displaystyle\int_0^{1}\frac{x^{b}-x^{a}}{\ln x}\,\mathrm dx$ | $\ln\dfrac{b+1}{a+1}\ (a,b>-1)$ |
| $\displaystyle\int_0^{+\infty}\frac{\mathrm e^{-ax}-\mathrm e^{-bx}}{x}\,\mathrm dx$ | $\ln\dfrac ba\ (a,b>0)$ |
| $\displaystyle\int_0^{+\infty}\mathrm e^{-x^{2}}\cos(2yx)\,\mathrm dx$ | $\dfrac{\sqrt\pi}{2}\mathrm e^{-y^{2}}$ |
| $\displaystyle\int_0^{\pi}\ln(1+\theta\cos x)\,\mathrm dx$ | $\pi\ln\dfrac{1+\sqrt{1-\theta^{2}}}{2}\ (\lvert\theta\rvert\le1)$ |

**做法**：把 $\alpha$ 当参数，先对 $\alpha$ 求导（积分号下求导），算出对 $\alpha$ 的积分再积回去。

## 六、用级数 / 傅里叶级数求的积分

| 积分 | 值 |
| --- | --- |
| $\displaystyle\int_0^{\pi/2}\ln\sin x\,\mathrm dx$ | $-\dfrac{\pi}{2}\ln 2$ |
| $\displaystyle\int_0^{1}\frac{\ln x}{1-x}\,\mathrm dx$ | $-\dfrac{\pi^{2}}{6}$ |
| $\displaystyle\int_0^{1}\frac{\ln(1+x)}{x}\,\mathrm dx$ | $\dfrac{\pi^{2}}{12}$ |
| $\displaystyle\int_0^{+\infty}\frac{x}{\mathrm e^{x}-1}\,\mathrm dx$ | $\dfrac{\pi^{2}}{6}$ |

> 例如 $\dfrac{\ln(1+x)}{x}=\sum\limits_{n=1}^{\infty}\dfrac{(-1)^{n+1}x^{n-1}}{n}$，逐项积分得 $\sum\dfrac{(-1)^{n+1}}{n^{2}}=\dfrac{\pi^{2}}{12}$。

## 七、三个使用提醒

1. **先看对称性再动手**：$\int_{-a}^{a}$ 用奇偶性；$\int_0^{\pi}$、$\int_0^{\pi/2}$ 考虑区间再现。
2. **反常积分先判敛散**，再算值；$\int_0^{+\infty}$ 要在 $x=0$ 与 $x=+\infty$ **两处**都检查。
3. **含参变量积分**求值，一定要交代**一致收敛**或**积分号下求导**的条件。
