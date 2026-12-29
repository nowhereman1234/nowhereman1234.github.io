---
title: 一致收敛：判别法与性质
date: 2026-12-29 13:24:26
updated: 2026-12-29 13:24:26
description: 函数项级数（含函数列）、幂级数、含参变量反常积分三种对象的一致收敛定义、判别法与性质汇总。
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---
> 三种对象：**函数项级数（含函数列）**、**幂级数**、**含参变量的反常积分**。每种都按「定义 → 判别法 → 性质」整理。

## 一、函数项级数（第十一章 §1）

### 定义

**定义 1**　设 $\{S_n(x)\}$ 是函数列（或 $\sum u_n(x)$ 的部分和序列）。若对任意 $\varepsilon>0$，存在**只依赖于 $\varepsilon$** 的正整数 $N(\varepsilon)$，使 $n>N(\varepsilon)$ 时

$$
\left\lvert S_n(x)-S(x)\right\rvert<\varepsilon
$$

对 $X$ 上**一切 $x$** 成立，则称 $\{S_n(x)\}$（$\sum u_n(x)$）在 $X$ 上**一致收敛**于 $S(x)$。

**定义 2**（$\sup$ 范数）：

$$
\left\|S_n-S\right\|=\sup_{x\in X}\left\lvert S_n(x)-S(x)\right\rvert\to0 .
$$

对函数项级数，也可写成余项形式：

$$
r_n(x)=\sum_{k=n+1}^{\infty}u_k(x),\qquad \sup_{x\in X}\left\lvert r_n(x)\right\rvert\to0 .
$$

### 判别法

| 名称 | 条件 | 结论 |
| --- | --- | --- |
| **一致收敛的柯西准则** | $\forall\varepsilon>0\ \exists N$，$n>N$ 时对一切 $p$ 和一切 $x$：$\left\lvert\sum\limits_{k=n+1}^{n+p}u_k(x)\right\rvert<\varepsilon$ | 一致收敛 |
| **魏尔斯特拉斯判别法**（M 判别法） | $\left\lvert u_n(x)\right\rvert\le a_n$（对一切 $x$），且 $\sum a_n$ 收敛 | 一致收敛（且绝对收敛） |
| **阿贝尔判别法** | $\sum b_n(x)$ 一致收敛；对每个 $x$，$\{a_n(x)\}$ 单调；$\left\lvert a_n(x)\right\rvert\le L$（$L$ 与 $n,x$ 无关） | $\sum a_n(x)b_n(x)$ 一致收敛 |
| **狄利克雷判别法** | $\sum b_n(x)$ 的部分和一致有界；对每个 $x$，$\{a_n(x)\}$ 单调；$a_n(x)$ 一致趋于 $0$ | $\sum a_n(x)b_n(x)$ 一致收敛 |

**必要条件**：一致收敛 $\Rightarrow$ $u_n(x)$ 在 $X$ 上一致趋于 $0$。

> 若只是**逐点收敛**，则没有“$u_n$ 一致趋于 0”这一必要条件的。

### 性质（一致收敛的意义）

| 性质 | 条件 | 结论 |
| --- | --- | --- |
| 和的连续性（定理 5） | 每项 $u_n(x)$ 连续，$\sum u_n(x)$ 一致收敛 | 和函数 $S(x)$ 连续 |
| 逐项求积（定理 6） | 每项连续、一致收敛 | $\displaystyle\int_a^b\sum u_n=\sum\int_a^b u_n$ |
| 逐项求导（定理 7） | 每项有连续导数，$\sum u_n'(x)$ 一致收敛，且 $\sum u_n(x)$ 收敛 | $\left(\sum u_n\right)'=\sum u_n'$ |

> 注意：**仅有一致收敛**不能推出可逐项求导（还需要 $\sum u_n'$ 一致收敛）。

## 二、幂级数（第十一章 §2）

### 收敛半径

$$
R=\frac1\rho,\qquad \rho=\varlimsup_{n\to\infty}\sqrt[n]{\left\lvert a_n\right\rvert}
$$

（若 $\lim\left\lvert a_{n+1}/a_n\right\rvert$ 存在，则 $R=\lim\left\lvert a_n/a_{n+1}\right\rvert$。）

| 区间 | 结论 |
| --- | --- |
| $\left\lvert x-x_0\right\rvert<R$ | 绝对收敛 |
| $\left\lvert x-x_0\right\rvert>R$ | 发散 |
| $x=x_0\pm R$ | 单独判别 |

### 两个阿贝尔定理

- **阿贝尔第一定理**：在 $x=\xi$ 收敛 $\Rightarrow\left\lvert x-x_0\right\rvert<\left\lvert\xi-x_0\right\rvert$ 内**绝对**收敛；若在 $\xi$ 发散，则 $\left\lvert x-x_0\right\rvert>\left\lvert\xi-x_0\right\rvert$ 内也发散。
- **阿贝尔第二定理**：收敛半径为 $R$ $\Rightarrow$ 在 $(x_0-R,x_0+R)$ 内**任一闭区间上一致收敛**（**内闭一致收敛**）；若在端点收敛，则一致收敛可延拓到端点。

### 幂级数的性质

| 性质 | 内容 |
| --- | --- |
| 和函数连续 | 在 $(x_0-R,x_0+R)$ 内连续；端点收敛时也连续 |
| 逐项积分/逐项求导 | 在 $(x_0-R,x_0+R)$ 内可以逐项积分、逐项求导，且**收敛半径不变** |

$$
\sum_{n=0}^{\infty}\int_{x_0}^{x}a_n(t-x_0)^n\,\mathrm dt
=\sum_{n=0}^{\infty}\frac{a_n}{n+1}(x-x_0)^{n+1}
=\int_{x_0}^{x}S(t)\,\mathrm dt,
$$

$$
\sum_{n=0}^{\infty}\frac{\mathrm d}{\mathrm dx}\left[a_n(x-x_0)^n\right]
=\sum_{n=1}^{\infty}n a_n(x-x_0)^{n-1}
=\frac{\mathrm d}{\mathrm dx}S(x).
$$

## 三、含参变量的反常积分（第十八章）

### 定义

**定义 1**（无穷限）　对任意 $\varepsilon>0$，存在 $A_0(\varepsilon)>a$（**仅依赖 $\varepsilon$**），当 $A',A\ge A_0$ 时，对一切 $y\in[c,d]$ 有

$$
\left\lvert\int_A^{A'}f(x,y)\,\mathrm dx\right\rvert<\varepsilon
\quad(\text{或 }\left\lvert\int_A^{+\infty}f(x,y)\,\mathrm dx\right\rvert<\varepsilon),
$$

则称 $\int_a^{+\infty}f(x,y)\,\mathrm dx$ 关于 $y\in[c,d]$ **一致收敛**。

**定义 2**（无界函数，奇点 $x=b$）　对任意 $\varepsilon>0$，存在**与 $y$ 无关**的 $\delta_0(\varepsilon)$，当 $0<\eta,\eta'<\delta_0(\varepsilon)$ 时，对一切 $y$ 有

$$
\left\lvert\int_{b-\eta}^{b-\eta'}f(x,y)\,\mathrm dx\right\rvert<\varepsilon
\quad(\text{或 }\left\lvert\int_{b-\eta}^{b}f(x,y)\,\mathrm dx\right\rvert<\varepsilon),
$$

则称 $\int_a^{b}f(x,y)\,\mathrm dx$ 关于 $y\in[c,d]$ **一致收敛**。

### 判别法

| 判别法 | 条件 | 结论 |
| --- | --- | --- |
| **魏尔斯特拉斯判别法** | $\left\lvert f(x,y)\right\rvert\le F(x)$，$\int_a^{+\infty}F\,\mathrm dx$ 收敛 | $\int_a^{+\infty}f(x,y)\,\mathrm dx$ 一致收敛 |
| **阿贝尔判别法** | $\int f$ 一致收敛；$g$ 对 $x$ 单调且关于 $y$ 一致有界 | $\int fg$ 一致收敛 |
| **狄利克雷判别法** | $\left\lvert\int_a^A f\right\rvert\le K$（$K$ 与 $A,y$ 无关）；$g$ 对 $x$ 单调且一致趋于 $0$ | $\int fg$ 一致收敛 |

### 性质

| 性质 | 条件 | 结论 |
| --- | --- | --- |
| **连续性定理** | $f$ 在 $[a,+\infty;c,d]$ 连续，积分一致收敛 | $I(y)=\int_a^{+\infty}f(x,y)\,\mathrm dx$ 连续 |
| **积分顺序交换定理** | 同上 | $\displaystyle\int_c^d\mathrm dy\int_a^{+\infty}f\,\mathrm dx=\int_a^{+\infty}\mathrm dx\int_c^d f\,\mathrm dy$ |
| **积分号下求导** | $f,f_y$ 连续，$\int f$ 存在，$\int f_y$ 一致收敛 | $\dfrac{\mathrm d}{\mathrm dy}\int_a^{+\infty}f\,\mathrm dx=\int_a^{+\infty}f_y\,\mathrm dx$ |

> 对无界函数（奇点）情形的积分有完全类似的结论。

---

## 附：三者对照

| | 函数项级数 | 幂级数 | 含参变量反常积分 |
| --- | --- | --- | --- |
| “公共的东西” | $N(\varepsilon)$ 不依赖 $x$ | 闭区间 $[a,b]$ 上一致（内闭） | $A_0(\varepsilon)$、$\delta_0(\varepsilon)$ 不依赖 $y$ |
| 主判别法 | 魏尔斯特拉斯、阿贝尔、狄利克雷 | 阿贝尔第二定理（内闭一致） | 魏尔斯特拉斯、阿贝尔、狄利克雷 |
| 主要用途 | 连续性、逐项求积、逐项求导 | 逐项求导/求积、和函数连续 | 连续性、交换积分顺序、积分号下求导 |
