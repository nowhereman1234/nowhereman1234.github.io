---
title: 常见泰勒展开速查表
date: 2026-12-28 13:21:41
updated: 2026-12-28 13:21:41
description: 常见幂级数展开速查：e^x、sin x、cos x、ln(1+x)、arctan x、二项式展开等，含收敛域、余项形式与推导方法。
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---
> 这里的展开都是**麦克劳林展开**（$x_0=0$）：
> $$f(x)=\sum_{n=0}^{\infty}\frac{f^{(n)}(0)}{n!}x^n .$$

## 一、必背的七个

| 函数 | 展开式 | 收敛域 |
| --- | --- | --- |
| $\mathrm{e}^{x}$ | $\displaystyle\sum_{n=0}^{\infty}\frac{x^{n}}{n!}=1+x+\frac{x^{2}}{2!}+\frac{x^{3}}{3!}+\cdots$ | $(-\infty,+\infty)$ |
| $\sin x$ | $\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^{n}x^{2n+1}}{(2n+1)!}=x-\frac{x^{3}}{3!}+\frac{x^{5}}{5!}-\cdots$ | $(-\infty,+\infty)$ |
| $\cos x$ | $\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^{n}x^{2n}}{(2n)!}=1-\frac{x^{2}}{2!}+\frac{x^{4}}{4!}-\cdots$ | $(-\infty,+\infty)$ |
| $\ln(1+x)$ | $\displaystyle\sum_{n=1}^{\infty}\frac{(-1)^{n+1}x^{n}}{n}=x-\frac{x^{2}}{2}+\frac{x^{3}}{3}-\cdots$ | $(-1,\ 1]$ |
| $\arctan x$ | $\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^{n}x^{2n+1}}{2n+1}=x-\frac{x^{3}}{3}+\frac{x^{5}}{5}-\cdots$ | $[-1,\ 1]$ |
| $\dfrac{1}{1-x}$ | $\displaystyle\sum_{n=0}^{\infty}x^{n}=1+x+x^{2}+\cdots$ | $(-1,\ 1)$ |
| $(1+x)^{\alpha}$ | $\displaystyle\sum_{n=0}^{\infty}\binom{\alpha}{n}x^{n}=1+\alpha x+\frac{\alpha(\alpha-1)}{2!}x^{2}+\cdots$ | $(-1,\ 1)$ |

其中 $\binom{\alpha}{n}=\dfrac{\alpha(\alpha-1)\cdots(\alpha-n+1)}{n!}$。

> 书上第十一章「函数的幂级数展开」里推的就是前五个：$\mathrm{e}^x$、$\sin x$、$\cos x$、$\ln(1+x)$、$\arctan x$。

## 二、由上面推出来的常用展开

| 函数 | 展开式 | 收敛域 |
| --- | --- | --- |
| $\dfrac{1}{1+x}$ | $\displaystyle\sum_{n=0}^{\infty}(-1)^{n}x^{n}$ | $(-1,1)$ |
| $\dfrac{1}{1+x^{2}}$ | $\displaystyle\sum_{n=0}^{\infty}(-1)^{n}x^{2n}$ | $(-1,1)$ |
| $\ln(1-x)$ | $\displaystyle-\sum_{n=1}^{\infty}\frac{x^{n}}{n}$ | $[-1,1)$ |
| $\ln\dfrac{1+x}{1-x}$ | $\displaystyle 2\sum_{n=0}^{\infty}\frac{x^{2n+1}}{2n+1}$ | $(-1,1)$ |
| $\arcsin x$ | $\displaystyle\sum_{n=0}^{\infty}\frac{(2n-1)!!}{(2n)!!}\cdot\frac{x^{2n+1}}{2n+1}$ | $[-1,1]$ |
| $\dfrac{1}{\sqrt{1-x^{2}}}$ | $\displaystyle\sum_{n=0}^{\infty}\frac{(2n-1)!!}{(2n)!!}x^{2n}$ | $(-1,1)$ |
| $\mathrm{e}^{-x^{2}}$ | $\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^{n}x^{2n}}{n!}$ | $(-\infty,+\infty)$ |
| $\sinh x$ | $\displaystyle\sum_{n=0}^{\infty}\frac{x^{2n+1}}{(2n+1)!}$ | $(-\infty,+\infty)$ |
| $\cosh x$ | $\displaystyle\sum_{n=0}^{\infty}\frac{x^{2n}}{(2n)!}$ | $(-\infty,+\infty)$ |
| $\tan x$ | $\displaystyle x+\frac{x^{3}}{3}+\frac{2x^{5}}{15}+\cdots$ | $(-\frac{\pi}{2},\frac{\pi}{2})$ |
| $(1+x)^{1/2}$ | $\displaystyle 1+\frac{x}{2}-\frac{x^{2}}{8}+\frac{x^{3}}{16}-\cdots$ | $(-1,1]$ |
| $(1+x)^{-1/2}$ | $\displaystyle 1-\frac{x}{2}+\frac{3x^{2}}{8}-\cdots$ | $(-1,1]$ |

## 三、带余项的泰勒公式（备考）

$$
f(x)=\sum_{k=0}^{n}\frac{f^{(k)}(x_0)}{k!}(x-x_0)^{k}+R_n(x)
$$

| 余项 | 形式 |
| --- | --- |
| **佩亚诺（Peano）余项** | $R_n(x)=o\big((x-x_0)^n\big)$（用于求极限） |
| **拉格朗日（Lagrange）余项** | $R_n(x)=\dfrac{f^{(n+1)}(\xi)}{(n+1)!}(x-x_0)^{n+1}$，$\xi$ 介于 $x_0$ 与 $x$ 之间 |
| 麦克劳林公式 | 取 $x_0=0$ 的泰勒公式 |

## 四、带 $o(x^n)$ 的常用形式（求极限用）

| 函数 | 展开 |
| --- | --- |
| $\mathrm{e}^{x}$ | $1+x+\dfrac{x^{2}}{2}+\dfrac{x^{3}}{6}+o(x^{3})$ |
| $\sin x$ | $x-\dfrac{x^{3}}{6}+o(x^{3})$ |
| $\cos x$ | $1-\dfrac{x^{2}}{2}+\dfrac{x^{4}}{24}+o(x^{4})$ |
| $\ln(1+x)$ | $x-\dfrac{x^{2}}{2}+\dfrac{x^{3}}{3}+o(x^{3})$ |
| $(1+x)^{\alpha}$ | $1+\alpha x+\dfrac{\alpha(\alpha-1)}{2}x^{2}+o(x^{2})$ |
| $\dfrac{1}{1-x}$ | $1+x+x^{2}+o(x^{2})$ |
| $\tan x$ | $x+\dfrac{x^{3}}{3}+o(x^{3})$ |
| $\arcsin x$ | $x+\dfrac{x^{3}}{6}+o(x^{3})$ |
| $\arctan x$ | $x-\dfrac{x^{3}}{3}+o(x^{3})$ |

## 五、怎么推（三条路）

**1. 直接算导数**：$a_n=\dfrac{f^{(n)}(0)}{n!}$，再找规律。适合 $\mathrm{e}^x$、$\sin x$、$\cos x$。

**2. 从已知展开变形**（逐项求导 / 逐项积分 / 代换）：

$$
\frac{1}{1+x^{2}}=1-x^{2}+x^{4}-\cdots
\quad\Longrightarrow\quad
\arctan x=\int_0^x\frac{\mathrm{d}t}{1+t^{2}}
=x-\frac{x^{3}}{3}+\frac{x^{5}}{5}-\cdots
$$

$$
\frac{1}{1-x}=1+x+x^{2}+\cdots
\quad\Longrightarrow\quad
-\ln(1-x)=\int_0^x\frac{\mathrm{d}t}{1-t}
=x+\frac{x^{2}}{2}+\frac{x^{3}}{3}+\cdots
$$

$$
\mathrm{e}^{x}=1+x+\frac{x^{2}}{2!}+\cdots
\quad\Longrightarrow\quad
\mathrm{e}^{-x^{2}}=\sum_{n=0}^{\infty}\frac{(-1)^{n}x^{2n}}{n!}
$$

**3. 二项式展开**：$(1+x)^{\alpha}$ 取 $\alpha=\frac12,-\frac12$ 等得到根式展开。

## 六、收敛域与端点（容易记错）

| 展开 | 收敛域 | 端点 |
| --- | --- | --- |
| $\mathrm{e}^{x}$、$\sin x$、$\cos x$ | $(-\infty,+\infty)$ | — |
| $\ln(1+x)$ | $(-1,1]$ | $x=1$ 收敛（莱布尼茨），$x=-1$ 发散 |
| $\ln(1-x)$ | $[-1,1)$ | $x=-1$ 收敛，$x=1$ 发散 |
| $\arctan x$ | $[-1,1]$ | 两端都收敛（$x=1$ 给出 $\frac\pi4$） |
| $\arcsin x$ | $[-1,1]$ | 两端都收敛 |
| $\dfrac{1}{1-x}$ | $(-1,1)$ | 两端都发散 |
| $(1+x)^{\alpha}$ | $(-1,1)$ | 看 $\alpha$（如 $\alpha=\frac12$ 时 $x=\pm1$ 都收敛） |

> **提醒**：收敛域是**逐点**的；幂级数在收敛域内不保证一致收敛（在 $\lvert x\rvert<R$ 内才内闭一致收敛），所以逐项积分/求导后要**重新检查端点**——上面的 $\arctan x$、$\ln(1+x)$ 就是这样把端点补上的（用阿贝尔第二定理）。
