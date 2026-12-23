---
title: 数分笔记 · 第十八章 含参变量的反常积分
date: 2026-12-21 15:42:00
updated: 2026-12-21 15:42:00
description: 第十八章含参变量反常积分的复习提纲：一致收敛的定义与判别法、阿贝尔与狄利克雷判别法、欧拉积分（B 函数与 Γ 函数），6 道例题。
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---

![第十八章 含参变量的反常积分 思维导图](/img/mindmap/ch18.png)

## 一、一致收敛的定义

### 定义与定理

形如 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 的积分，称为含参变量 $y$ 的反常积分，在数理方程和概率论中经常出现这种形式的积分。

和含参变量常义积分的情形一样，往往需要讨论这类积分的性质，如连续性、可微性等。但是这些性质的建立比含参变量的常义积分情形要复杂些。我们首先来定义积分的一致收敛性，它和函数项级数的一致收敛性的意义是相当的。设 $f(x,y)$ 在 $a\le x<+\infty$，$c\le y\le d$ 上有定义，并且对每一个 $y\in[c,d]$，无穷限积分 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 存在，也就是对任意给定的 $\varepsilon>0$，总存在 $A_0(\varepsilon,y)>a$，使得当 $A',A\ge A_0$ 时，成立

$$
\left|\int_A^{A'} f(x,y)\,\mathrm{d}x\right|<\varepsilon \quad \text{或}\quad \left|\int_A^{+\infty} f(x,y)\,\mathrm{d}x\right|<\varepsilon,
$$

注意，这里的 $A_0(\varepsilon,y)$ 不仅与 $\varepsilon$ 有关而且与 $y$ 有关。如果存在与 $y\in[c,d]$ 无关的 $A$，就获得一致收敛的定义如下：

**定义 1**　若对任意给定的 $\varepsilon>0$，存在 $A_0(\varepsilon)>a$（此 $A(\varepsilon)$ 仅与 $\varepsilon$ 有关），当 $A'$，$A\ge A_0$ 时，对一切 $y\in[c,d]$，成立

$$
\left|\int_A^{A'} f(x,y)\,\mathrm{d}x\right|<\varepsilon \quad \text{或}\quad \left|\int_A^{+\infty} f(x,y)\,\mathrm{d}x\right|<\varepsilon,
$$

就称 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 关于 $y\in[c,d]$ 为一致收敛。

这里的区间 $[c,d]$ 可以换为其他区间，如 $[c,d)$，$(c,d)$，$[c,+\infty)$ 等。对于无界函数的积分，也有类似的定义。

**定义 2**　设 $\int_a^b f(x,y)\,\mathrm{d}x$ 对于 $[c,d]$ 上的每一个 $y$ 值，有一个奇点 $x=b$，又设对每一个 $y$，这个有奇点的反常积分存在，如果对于任何 $\varepsilon>0$，存在与 $[c,d]$ 上的 $y$ 无关的 $\delta_0(\varepsilon)$，使当 $0<\eta,\eta'<\delta_0(\varepsilon)$ 时

$$
\left|\int_{b-\eta}^{b-\eta'} f(x,y)\,\mathrm{d}x\right|<\varepsilon \quad \text{或}\quad \left|\int_{b-\eta}^{b} f(x,y)\,\mathrm{d}x\right|<\varepsilon
$$

成立，就称 $\int_a^b f(x,y)\,\mathrm{d}x$ 关于 $y$ 在 $[c,d]$ 上一致收敛。

## 二、一致收敛积分的判别法

### 定义与定理

现在只对无穷限的积分 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 来讲述一个最常用的判别法，对于其他类型的含参变量反常积分 $\int_{-\infty}^b f(x,y)\,\mathrm{d}x$ 和无界函数的积分可以类似地叙述，这里就不一一说明。

以下常假定积分 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 已经收敛。

**魏尔斯特拉斯判别法**　设有函数 $F(x)$，使

$$
|f(x,y)|\le F(x),\quad a\le x<+\infty,\quad c\le y\le d,
$$

如果积分

$$
\int_a^{+\infty} F(x)\,\mathrm{d}x
$$

收敛，那么 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 关于 $y$ 在 $[c,d]$ 上一致收敛。

**证明**　由一致收敛性定义和不等式

$$
\left|\int_A^{A'} f(x,y)\,\mathrm{d}x\right|\le\int_A^{A'}|f(x,y)|\,\mathrm{d}x\le\left|\int_A^{A'} F(x)\,\mathrm{d}x\right|
$$

就可推出结论。因为这时对 $\varepsilon>0$，有 $A_0$，使当 $A',A\ge A_0$ 时

$$
\left|\int_A^{A'} F(x)\,\mathrm{d}x\right|<\varepsilon
$$

成立。

### 例题

**例 1**　$\int_0^{+\infty} e^{-\alpha x}\sin x\,\mathrm{d}x$ 在 $\alpha\in[\alpha_0,+\infty)$（$\alpha_0>0$）内是一致收敛的。

**解**　这是因为当 $\alpha\in[\alpha_0,+\infty)$ 时

$$
\left|e^{-\alpha x}\sin x\right|\le e^{-\alpha_0 x},
$$

而 $\int_0^{+\infty} e^{-\alpha_0 x}\,\mathrm{d}x$ 是收敛的，由魏尔斯特拉斯判别法得 $\int_0^{+\infty} e^{-\alpha x}\sin x\,\mathrm{d}x$ 在 $\alpha\in[\alpha_0,+\infty)$ 内一致收敛。

## 三、一致收敛积分的性质

### 定义与定理

这一节只对无穷限积分来讨论，对于无界函数的积分有类似的结论，就不一一叙述。还应该注意到，这些定理的条件和结论是和函数项级数中所讨论的完全一样。

**1. 连续性定理**

设 $f(x,y)$ 在 $[a,+\infty;c,d]$ 上连续，$\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 关于 $y$ 在 $[c,d]$ 上一致收敛，那么 $I(y)=\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 是 $y$ 在 $[c,d]$ 上的连续函数。

**证明**　因为 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 在 $[c,d]$ 上一致收敛，所以对于任意给定的 $\varepsilon>0$，常存在 $A_0(\varepsilon)$，使当 $A\ge A_0$ 时

$$
\left|\int_A^{+\infty} f(x,y)\,\mathrm{d}x\right|<\varepsilon
$$

对 $[c,d]$ 上一切 $y$ 成立，因此当 $y+\Delta y$ 在 $[c,d]$ 上时，也对一切 $\Delta y$ 成立

$$
\left|\int_A^{+\infty} f(x,y+\Delta y)\,\mathrm{d}x\right|<\varepsilon,
$$

又 $f(x,y)$ 在 $[a,A;c,d]$ 上连续，所以 $\int_a^A f(x,y)\,\mathrm{d}x$ 是 $y$ 在 $[c,d]$ 上的连续函数，对 $\varepsilon>0$，存在 $\delta>0$，使当 $|\Delta y|<\delta$ 时

$$
\left|\int_a^A f(x,y+\Delta y)\,\mathrm{d}x-\int_a^A f(x,y)\,\mathrm{d}x\right|<\varepsilon,
$$

因此，当 $|\Delta y|<\delta$ 时，有

$$
\begin{aligned}
|I(y+\Delta y)-I(y)|
&\le\left|\int_a^A f(x,y+\Delta y)\,\mathrm{d}x-\int_a^A f(x,y)\,\mathrm{d}x\right|\\
&\quad+\left|\int_A^{+\infty} f(x,y+\Delta y)\,\mathrm{d}x\right|+\left|\int_A^{+\infty} f(x,y)\,\mathrm{d}x\right|\\
&<3\varepsilon,
\end{aligned}
$$

即 $I(y)$ 是 $[c,d]$ 上的连续函数。

**2. 积分顺序交换定理**

设函数 $f(x,y)$ 在 $[a,+\infty;c,d]$ 上连续，$\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 关于 $y\in[c,d]$ 一致收敛，那么 $I(y)=\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 在 $[c,d]$ 上的积分可以在积分号下进行

$$
\int_c^d \mathrm{d}y\int_a^{+\infty} f(x,y)\,\mathrm{d}x=\int_a^{+\infty}\mathrm{d}x\int_c^d f(x,y)\,\mathrm{d}y,
$$

或者说，积分顺序可交换。

**证明**　利用含参变量积分与函数项级数的联系来证明定理。为此先说明一下它们之间的联系。

设积分 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 在 $[c,d]$ 上一致收敛，并设 $\{A_n\}$ 为一单调增加数列，$A_0=a$，$A_n\to+\infty\ (n\to+\infty)$。记

$$
u_n(y)=\int_{A_{n-1}}^{A_n} f(x,y)\,\mathrm{d}x,
$$

那么级数 $\sum\limits_{n=1}^{\infty} u_n(y)$ 在 $[c,d]$ 上是否也一致收敛？对于任意给定的 $\varepsilon>0$，由反常积分的一致收敛，总存在 $\overline{A}$，当 $A',A\ge\overline{A}$ 时，对一切 $y\in[c,d]$ 成立

$$
\left|\int_A^{A'} f(x,y)\,\mathrm{d}x\right|<\varepsilon,
$$

现在 $A_n\to+\infty$，故存在 $N$，当 $k>N$ 时成立

$$
A_k>\overline{A},
$$

因此，当 $m>n-1>N$ 时，对一切 $y\in[c,d]$ 有

$$
\left|u_n(y)+u_{n+1}(y)+\cdots+u_m(y)\right|<\left|\int_{A_{n-1}}^{A_m} f(x,y)\,\mathrm{d}x\right|<\varepsilon,
$$

这说明 $\sum\limits_{n=1}^{\infty} u_n(y)$ 在 $[c,d]$ 上一致收敛。

反过来，设对任何一列单调增加的数列 $A_n$，$A_0=a$，$A_n\to+\infty\ (n\to+\infty)$，记 $u_n(y)=\int_{A_{n-1}}^{A_n} f(x,y)\,\mathrm{d}y$，如果级数 $\sum\limits_{n=1}^{\infty} u_n(y)$ 在 $[c,d]$ 上一致收敛，则积分 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 关于 $y$ 在 $[c,d]$ 上也一致收敛。这是不难证明的，请读者考虑。

利用以上事实来证明积分顺序交换定理。

由假定，按以上所述可推知级数 $\sum\limits_{n=1}^{\infty} u_n(y)$ 在 $[c,d]$ 上一致收敛，并且 $\int_{A_{n-1}}^{A_n} f(x,y)\,\mathrm{d}x=u_n(y)$ 在 $[c,d]$ 上都连续。所以

$$
\int_c^d I(y)\,\mathrm{d}y=\int_c^d \sum_{n=1}^{\infty} u_n(y)\,\mathrm{d}y=\sum_{n=1}^{\infty}\int_c^d u_n(y)\,\mathrm{d}y
$$

$$
=\sum_{n=1}^{\infty}\int_c^d \mathrm{d}y\int_{A_{n-1}}^{A_n} f(x,y)\,\mathrm{d}x=\sum_{n=1}^{\infty}\int_{A_{n-1}}^{A_n}\mathrm{d}x\int_c^d f(x,y)\,\mathrm{d}y
$$

$$
=\int_a^{+\infty}\mathrm{d}x\int_c^d f(x,y)\,\mathrm{d}y.
$$

如果 $y$ 的变化范围也是无限区间 $[c,+\infty)$，就有下面的积分顺序交换定理：设 $f(x,y)$ 在 $[a,+\infty;c,+\infty)$ 连续，并且两个积分 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 和 $\int_c^{+\infty} f(x,y)\,\mathrm{d}y$ 分别关于 $y$ 在任何 $[c,C]$ 上和关于 $x$ 在任何 $[a,A]$ 上一致收敛，并且

$$
\int_a^{+\infty}\mathrm{d}x\int_c^{+\infty}|f(x,y)|\,\mathrm{d}y,\quad \int_c^{+\infty}\mathrm{d}y\int_a^{+\infty}|f(x,y)|\,\mathrm{d}x
$$

中有一个存在，那么

$$
\int_a^{+\infty}\mathrm{d}x\int_c^{+\infty} f(x,y)\,\mathrm{d}y=\int_c^{+\infty}\mathrm{d}y\int_a^{+\infty} f(x,y)\,\mathrm{d}x.
$$

这一定理的证明比较复杂。但在数学系的后继课程实函数论中，一旦把积分的概念加以必要的拓广以后，积分次序的交换问题将变得很容易解决。因此，这里不证明这个定理了。

**3. 积分号下求导的定理**

设 $f(x,y)$，$f_y(x,y)$ 在 $[a,+\infty;c,d]$ 上连续，$\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 存在，$\int_a^{+\infty} f_y(x,y)\,\mathrm{d}x$ 关于 $y$ 在 $[c,d]$ 上一致收敛，那么

$$
I(y)=\int_a^{+\infty} f(x,y)\,\mathrm{d}x
$$

的导数存在，且

$$
\frac{\mathrm{d}}{\mathrm{d}y}\int_a^{+\infty} f(x,y)\,\mathrm{d}x=\int_a^{+\infty}\frac{\partial f(x,y)}{\partial y}\,\mathrm{d}x.
$$

或者说，求导和积分可交换。

**证明**　记 $\varphi(y)=\int_a^{+\infty} f_y(x,y)\,\mathrm{d}x$，由连续性定理知 $\varphi(y)$ 是 $[c,d]$ 上的连续函数，沿区间 $[c,y]$（$c<y\le d$）积分 $\varphi(y)$，得到

$$
\int_c^y \varphi(y)\,\mathrm{d}y=\int_c^y \mathrm{d}y\int_a^{+\infty} f_y(x,y)\,\mathrm{d}x=\int_a^{+\infty}\mathrm{d}x\int_c^y f_y(x,y)\,\mathrm{d}y
$$

$$
=\int_a^{+\infty} f(x,y)\,\mathrm{d}x-\int_a^{+\infty} f(x,c)\,\mathrm{d}x=I(y)-I(c),
$$

对上式两边求导，由于 $\varphi(y)$ 连续，得到

$$
I'(y)=\varphi(y),
$$

这就是所要证明的。

### 例题

**例 2**　计算 $I(y)=\int_0^{+\infty} e^{-a^2x^2}\cos 2yx\,\mathrm{d}x\ (a>0)$ 之值。

**解**　记 $f(x,y)=e^{-a^2x^2}\cos 2yx$，考虑积分

$$
\int_0^{+\infty} f_y(x,y)\,\mathrm{d}x=-2\int_0^{+\infty} x e^{-a^2x^2}\sin 2yx\,\mathrm{d}x,
$$

由于 $|x e^{-a^2x^2}\sin 2yx|\le x e^{-a^2x^2}$，又 $\int_0^{+\infty} x e^{-a^2x^2}\,\mathrm{d}x$ 收敛，所以

$$
\int_0^{+\infty} f_y(x,y)\,\mathrm{d}x
$$

一致收敛。从而

$$
I'(y)=-2\int_0^{+\infty} x e^{-a^2x^2}\sin 2yx\,\mathrm{d}x,
$$

对右边分部积分，得到

$$
I'(y)=\left.\frac{1}{a^2}e^{-a^2x^2}\sin 2yx\right|_{x=0}^{x=+\infty}-\frac{2y}{a^2}\int_0^{+\infty} e^{-a^2x^2}\cos 2yx\,\mathrm{d}x
$$

$$
=-\frac{2y}{a^2}I(y),
$$

积分这个方程，得到 $I(y)=C e^{-\frac{y^2}{a^2}}$。常数 $C$ 的确定如下：令 $y=0$ 得

$$
C=I(0)=\int_0^{+\infty} e^{-a^2x^2}\,\mathrm{d}x=\frac{1}{a}\int_0^{+\infty} e^{-u^2}\,\mathrm{d}u,
$$

右端的 $\int_0^{+\infty} e^{-u^2}\,\mathrm{d}u$ 是一个著名的积分，它在概率论中有重要应用，其值 $\int_0^{+\infty} e^{-u^2}\,\mathrm{d}u=\frac{\sqrt{\pi}}{2}$，参见下面的例 6 或第二十章 §4 的例 2。

所以

$$
\int_0^{+\infty} e^{-a^2x^2}\cos 2yx\,\mathrm{d}x=\frac{\sqrt{\pi}}{2a}e^{-\frac{y^2}{a^2}}.
$$

## \*四、阿贝尔判别法、狄利克雷判别法

### 定义与定理

和级数相仿，含参变量反常积分也有阿贝尔判别法和狄利克雷判别法。

**1. 阿贝尔判别法**

设 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 关于 $y\in[c,d]$ 为一致收敛，$g(x,y)$ 对 $x$ 单调（即对每个固定的 $y\in[c,d]$，$g(x,y)$ 作为 $x$ 的函数是单调的），并且关于 $y$ 为一致有界，即存在正数 $L$，对所讨论范围内的一切 $x,y$ 成立 $|g(x,y)|<L$，那么积分

$$
\int_a^{+\infty} f(x,y)g(x,y)\,\mathrm{d}x
$$

关于 $y$ 在 $[c,d]$ 上一致收敛。

**证明**　根据 $\int_a^{+\infty} f(x,y)\,\mathrm{d}x$ 的一致收敛性，对任意正数 $\varepsilon>0$，都存在 $A_0\ge a$，使当 $A',A\ge A_0$ 时，成立

$$
\left|\int_A^{A'} f(x,y)\,\mathrm{d}x\right|<\varepsilon,
$$

因此，当 $A',A\ge A_0$ 时，按积分第二中值定理中的公式

$$
\begin{aligned}
\int_A^{A'} f(x,y)g(x,y)\,\mathrm{d}x
&=g(A,y)\int_A^{\xi(y)} f(x,y)\,\mathrm{d}x\\
&\quad+g(A',y)\int_{\xi(y)}^{A'} f(x,y)\,\mathrm{d}x,
\end{aligned}
$$

有

$$
\left|\int_A^{A'} f(x,y)g(x,y)\,\mathrm{d}x\right|\le 2L\varepsilon,
$$

所以 $\int_a^{+\infty} f(x,y)g(x,y)\,\mathrm{d}x$ 关于 $y$ 在 $[c,d]$ 上一致收敛。

**2. 狄利克雷判别法**

设积分 $\int_a^A f(x,y)\,\mathrm{d}x$ 对于 $A\ge a$ 和 $y\in[c,d]$ 一致有界，即存在正数 $K$，使对上述的 $A,y$ 成立

$$
\left|\int_a^A f(x,y)\,\mathrm{d}x\right|\le K.
$$

又 $g(x,y)$ 关于 $x$ 为单调，并且当 $x\to+\infty$ 时，$g(x,y)$ 关于 $[c,d]$ 上的 $y$ 一致趋于零，即对任意给定的正数 $\varepsilon$，有 $A_0$，当 $x\ge A_0$ 时，对一切 $y\in[c,d]$ 成立

$$
|g(x,y)|<\varepsilon,
$$

那么积分 $\int_a^{+\infty} f(x,y)g(x,y)\,\mathrm{d}x$ 关于 $y$ 在 $[c,d]$ 上一致收敛。

**证明**　由所设的条件可推出对任何 $A',A\ge a$，有

$$
\left|\int_A^{A'} f(x,y)\,\mathrm{d}x\right|\le\left|\int_a^A f(x,y)\,\mathrm{d}x\right|+\left|\int_a^{A'} f(x,y)\,\mathrm{d}x\right|\le 2K,
$$

由此及 $|g(x,y)|<\varepsilon$ 推知当 $A,A'\ge A_0$ 时

$$
\begin{aligned}
\left|\int_A^{A'} f(x,y)g(x,y)\,\mathrm{d}x\right|
&\le |g(A,y)|\left|\int_A^{\xi(y)} f(x,y)\,\mathrm{d}x\right|\\
&\quad+|g(A',y)|\left|\int_{\xi(y)}^{A'} f(x,y)\,\mathrm{d}x\right|\\
&<\varepsilon\cdot 2K+\varepsilon\cdot 2K=4K\varepsilon,
\end{aligned}
$$

所以 $\int_a^{+\infty} f(x,y)g(x,y)\,\mathrm{d}x$ 关于 $y$ 在 $[c,d]$ 上一致收敛。

注意：在以上两个判别法中，如果 $f(x,y)$ 或 $g(x,y)$ 中不含 $y$，有关的条件中的一致性自然就满足了。

### 例题

**例 3**　$\int_0^{+\infty} e^{-\alpha x}\dfrac{\sin x}{x}\,\mathrm{d}x$ 关于 $\alpha$ 在 $[0,+\infty)$ 内一致收敛。

**解**　因为 $\int_0^{+\infty}\dfrac{\sin x}{x}\,\mathrm{d}x$ 收敛，不含参数 $\alpha$，所以关于 $\alpha$ 一致收敛。$e^{-\alpha x}$ 关于 $x$ 是单调函数，关于 $\alpha$ 是 $x$ 的一致有界函数

$$
0\le e^{-\alpha x}\le 1\quad(\alpha\ge 0,\ x\ge 0).
$$

由阿贝尔判别法知道 $\int_0^{+\infty} e^{-\alpha x}\dfrac{\sin x}{x}\,\mathrm{d}x$ 关于 $\alpha$ 在 $[0,+\infty)$ 内一致收敛。

**例 4**　求狄利克雷积分

$$
I=\int_0^{+\infty}\frac{\sin x}{x}\,\mathrm{d}x.
$$

**解**　引入一个因子 $e^{-\alpha x}$ 到被积函数，而考虑积分

$$
I(\alpha)=\int_0^{+\infty} e^{-\alpha x}\frac{\sin x}{x}\,\mathrm{d}x\quad(\alpha\ge 0),
$$

这是含参变量 $\alpha$ 的积分。有了因子 $e^{-\alpha x}$，能保持积分有一致收敛性，这时 $I=I(0)$。

记

$$
f(x,\alpha)=
\begin{cases}
1, & x=0,\\
e^{-\alpha x}\dfrac{\sin x}{x}, & x\ne 0,
\end{cases}
$$

那么 $f_\alpha(x,\alpha)=-e^{-\alpha x}\sin x$，并且 $f(x,\alpha)$，$f_\alpha(x,\alpha)$ 是 $0\le x<+\infty$，$0\le\alpha<+\infty$ 上的连续函数，又

$$
\int_0^{+\infty} e^{-\alpha x}\frac{\sin x}{x}\,\mathrm{d}x
$$

由例 3 知道关于 $\alpha\ge 0$ 为一致收敛。所以 $I(\alpha)$ 是 $[0,+\infty)$ 上的连续函数，从而

$$
I=I(0)=\lim_{\alpha\to 0}I(\alpha).
$$

下面来求 $I(\alpha)$。为此考虑 $I'(\alpha)$（$\alpha>0$）。因为

$$
\int_0^{+\infty} f_\alpha(x,\alpha)\,\mathrm{d}x=-\int_0^{+\infty} e^{-\alpha x}\sin x\,\mathrm{d}x,
$$

这个积分关于 $\alpha$ 在任何区间 $[\varepsilon,+\infty)$（$\varepsilon>0$）上一致收敛，这是因为 $|e^{-\alpha x}\sin x|\le e^{-\varepsilon x}$，而 $\int_0^{+\infty} e^{-\varepsilon x}\,\mathrm{d}x$ 收敛。由积分号下求导的定理，得到在 $(\varepsilon,+\infty)$ 内成立

$$
I'(\alpha)=\int_0^{+\infty}-e^{-\alpha x}\sin x\,\mathrm{d}x=\left.\frac{e^{-\alpha x}(\alpha\sin x+\cos x)}{1+\alpha^2}\right|_{x=0}^{x=+\infty}
$$

$$
=-\frac{1}{1+\alpha^2}.
$$

但对任何 $\alpha>0$，可取 $\varepsilon>0$，使 $\varepsilon<\alpha$ 即 $[\varepsilon,+\infty)$ 中含有 $\alpha$。因此 $I'(\alpha)$ 存在，也就是

$$
I'(\alpha)=-\frac{1}{1+\alpha^2}
$$

对 $\alpha>0$ 成立。所以当 $\alpha>0$ 时

$$
I(\alpha)=-\arctan\alpha+C.
$$

另一方面

$$
|I(\alpha)|=\left|\int_0^{+\infty} e^{-\alpha x}\frac{\sin x}{x}\,\mathrm{d}x\right|\le\int_0^{+\infty} e^{-\alpha x}\,\mathrm{d}x=\frac{1}{\alpha},
$$

当 $\alpha\to+\infty$ 时，$I(\alpha)\to 0$。因此得到

$$
0=-\frac{\pi}{2}+C,
$$

即

$$
C=\frac{\pi}{2},
$$

所以

$$
I=I(0)=\lim_{\alpha\to 0}I(\alpha)=\lim_{\alpha\to 0}\left(-\arctan\alpha+\frac{\pi}{2}\right)=\frac{\pi}{2}.
$$

## 五、欧拉积分，B函数和Γ函数

### 定义与定理

在数理方程、概率论中会经常遇到以下的含参变量的积分

$$
\mathrm{B}(p,q)=\int_0^1 x^{p-1}(1-x)^{q-1}\,\mathrm{d}x,\quad \Gamma(s)=\int_0^{+\infty} x^{s-1}e^{-x}\,\mathrm{d}x,
$$

它们依次称为第一类和第二类欧拉积分，或依次称为 Beta 函数和 Gamma 函数，简记为 B 函数和 Γ 函数。不难知道，当 $p>0,q>0$ 时 $\mathrm{B}(p,q)$ 收敛；当 $s>0$ 时 $\Gamma(s)$ 收敛，其他情形发散。这表明 $\mathrm{B}(p,q)$ 的定义域是 $p>0,q>0$。$\Gamma(s)$ 的定义域是 $s>0$。下面讨论 B 函数和 Γ 函数的一些重要性质。

**1. B函数和Γ函数的连续性**

$1^\circ$ B函数的连续性。对任何 $p>0$，$q>0$，存在 $p_0,q_0$，使 $p\ge p_0>0$，$q\ge q_0>0$，因为 $x^{p-1}(1-x)^{q-1}\le x^{p_0-1}(1-x)^{q_0-1}$，而 $\int_0^1 x^{p_0-1}(1-x)^{q_0-1}\,\mathrm{d}x$ 收敛，所以 $\mathrm{B}(p,q)$ 在 $[p_0,+\infty;q_0,+\infty)$ 上一致收敛，从而 $\mathrm{B}(p,q)$ 在 $p>0,q>0$ 时连续。

$2^\circ$ Γ函数的连续性。$\Gamma(s)=\int_0^{+\infty} x^{s-1}e^{-x}\,\mathrm{d}x$ 在任何 $[s_0,S_0]$（$0<s_0<S_0$）上一致收敛。事实上，

$$
\Gamma(s)=\int_0^1 x^{s-1}e^{-x}\,\mathrm{d}x+\int_1^{+\infty} x^{s-1}e^{-x}\,\mathrm{d}x=I_1(s)+I_2(s).
$$

对 $I_1$，$x^{s-1}e^{-x}\le x^{s_0-1}e^{-x}$，而 $\int_0^1 x^{s_0-1}e^{-x}\,\mathrm{d}x$ 收敛，所以 $I_1$ 关于 $s$ 在 $[s_0,S_0]$ 上一致收敛。

对 $I_2$，$x^{s-1}e^{-x}\le x^{S_0-1}e^{-x}$，而 $\int_1^{+\infty} x^{S_0-1}e^{-x}\,\mathrm{d}x$ 收敛，所以 $I_2$ 关于 $s$ 在 $[s_0,S_0]$ 上一致收敛。因此 $\Gamma(s)$ 在 $s>0$ 的范围内连续。

可见 $\mathrm{B}(p,q)$，$\Gamma(s)$ 在它们的定义域内是连续函数。

**2. Γ函数的递推公式**

$$
\Gamma(s+1)=s\Gamma(s)\quad(s>0).
$$

这个公式由

$$
\Gamma(s+1)=\int_0^{+\infty} x^s e^{-x}\,\mathrm{d}x
$$

$$
=\left.-x^s e^{-x}\right|_0^{+\infty}+s\int_0^{+\infty} x^{s-1}e^{-x}\,\mathrm{d}x=s\Gamma(s)
$$

立即得到。

设 $n<s\le n+1$，即 $0<s-n\le 1$，应用这个公式 $n$ 次，得到

$$
\Gamma(s+1)=s\Gamma(s)=s(s-1)\Gamma(s-1)
$$

$$
=\cdots=s(s-1)\cdots(s-n)\Gamma(s-n),
$$

从这个公式知道，如果 $\Gamma(s)$ 在 $0<s\le 1$ 中之值已知，那么在其他范围的数值由乘法可以计算。

设 $s=n+1$ 为正整数，那么

$$
\Gamma(n+1)=n(n-1)\cdots 2\cdot 1\cdot\Gamma(1)
$$

$$
=n!\int_0^{+\infty} e^{-x}\,\mathrm{d}x=n!,
$$

即 $n!=\Gamma(n+1)=\int_0^{+\infty} x^n e^{-x}\,\mathrm{d}x$。因此 $\Gamma(s+1)$ 可以看成 $n!$ 的推广。

**3. B函数的另一表达式**

$$
\mathrm{B}(p,q)=2\int_0^{\pi/2}\cos^{2p-1}\theta\sin^{2q-1}\theta\,\mathrm{d}\theta.
$$

这只要在 $\mathrm{B}(p,q)=\int_0^1 x^{p-1}(1-x)^{q-1}\,\mathrm{d}x$ 中令 $x=\cos^2\theta$，那么 $x^{p-1}=\cos^{2p-2}\theta$，$(1-x)^{q-1}=\sin^{2q-2}\theta$，$\mathrm{d}x=-2\sin\theta\cos\theta\,\mathrm{d}\theta$，于是得到 $\mathrm{B}(p,q)=2\int_0^{\pi/2}\cos^{2p-1}\theta\sin^{2q-1}\theta\,\mathrm{d}\theta$。

**4. 写出（但略去证明）B函数和Γ函数的关系**

$$
\mathrm{B}(p,q)=\frac{\Gamma(p)\Gamma(q)}{\Gamma(p+q)}\quad(p>0,q>0).
$$

这一关系式表明，B函数可以用Γ函数表示，有了Γ函数值，就可以求得B函数的值。

### 例题

**例 5**　求二项式积分 $\int_0^1 x^{p-1}(1-x^m)^{q-1}\,\mathrm{d}x$（$p,q,m>0$）之值。

**解**　作代换 $x^m=t$，便有

$$
\int_0^1 x^{p-1}(1-x^m)^{q-1}\,\mathrm{d}x=\frac{1}{m}\int_0^1 t^{\frac{p}{m}-1}(1-t)^{q-1}\,\mathrm{d}t
$$

$$
=\frac{1}{m}\mathrm{B}\left(\frac{p}{m},q\right)=\frac{1}{m}\frac{\Gamma\left(\frac{p}{m}\right)\Gamma(q)}{\Gamma\left(\frac{p}{m}+q\right)}.
$$

**例 6**　求积分 $\int_0^{+\infty} e^{-x^2}\,\mathrm{d}x$ 的值。

**解**　令 $x^2=t$，则

$$
\int_0^{+\infty} e^{-x^2}\,\mathrm{d}x=\frac{1}{2}\int_0^{+\infty} t^{-\frac{1}{2}}e^{-t}\,\mathrm{d}t=\frac{1}{2}\Gamma\left(\frac{1}{2}\right).
$$

利用 B 函数与 Γ 函数的关系式得

$$
\mathrm{B}\left(\frac{1}{2},\frac{1}{2}\right)=\frac{\Gamma\left(\frac{1}{2}\right)\Gamma\left(\frac{1}{2}\right)}{\Gamma(1)}=\left(\Gamma\left(\frac{1}{2}\right)\right)^2,
$$

再利用 B 函数的另一表达式，得

$$
\mathrm{B}\left(\frac{1}{2},\frac{1}{2}\right)=2\int_0^{\pi/2}\mathrm{d}\theta=\pi,
$$

所以

$$
\Gamma\left(\frac{1}{2}\right)=\sqrt{\pi},\quad \int_0^{+\infty} e^{-x^2}\,\mathrm{d}x=\frac{\sqrt{\pi}}{2}.
$$
