---
title: 收敛判别法总表
date: 2026-12-28 11:55:30
updated: 2026-12-28 11:55:30
description: 数项级数、正项级数、任意项级数、反常积分、函数项级数的一致收敛、幂级数、傅里叶级数、含参变量反常积分的收敛判别方法与公式汇总。
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---
> 覆盖第九章（数项级数）、第十章（反常积分）、第十一章（函数项级数与幂级数）、第十二章（傅里叶级数）、第十八章（含参变量的反常积分）。

## 〇、总流程：拿到一个级数/积分先问三句

1. **是什么**：数项级数 / 反常积分 / 函数项级数 / 含参变量积分？
2. **先看必要条件**：数项级数看 $u_n\to0$；反常积分看被积函数是否趋于 $0$（并看奇点）。
3. **再分正项、任意项**：正项级数用比较、比值、根值、积分判别法；任意项先看**绝对收敛**。

---

## 一、数项级数（第九章）

### 1. 必要条件

$$
\sum u_n\ \text{收敛}\ \Rightarrow\ u_n\to0
$$

$u_n\not\to0$ 一定发散；但 $u_n\to0$ 只是**必要**条件（调和级数）。

### 2. 柯西收敛原理

$$
\sum u_n\ \text{收敛}\iff\forall\varepsilon>0\ \exists N,\ n>N\Rightarrow\left\lvert u_{n+1}+\cdots+u_{n+p}\right\rvert<\varepsilon\quad(\text{对一切 }p)
$$

### 3. 正项级数

| 判别法 | 条件 | 结论 |
| --- | --- | --- |
| **基本定理** | 部分和数列 $\{S_n\}$ 有上界 | 收敛；无上界则发散到 $+\infty$ |
| **比较判别法** | $0\le u_n\le cv_n$ | $\sum v_n$ 收敛 $\Rightarrow\sum u_n$ 收敛；$\sum v_n$ 发散 $\Rightarrow\sum u_n$ 发散 |
| **比较判别法（极限形式）** | $\lim\dfrac{u_n}{v_n}=l$ | $0<l<\infty$ 同敛散；$l=0$ 且 $\sum v_n$ 收敛 $\Rightarrow\sum u_n$ 收敛；$l=\infty$ 且 $\sum v_n$ 发散 $\Rightarrow\sum u_n$ 发散 |
| **比值判别法**（达朗贝尔） | $\varlimsup\dfrac{u_n}{u_{n-1}}<1$；$\varliminf\dfrac{u_n}{u_{n-1}}>1$ | 小于 1 收敛；大于 1 发散；等于 1 失效 |
| **根值判别法**（柯西） | $r=\varlimsup\sqrt[n]{u_n}$ | $r<1$ 收敛；$r>1$ 发散；$r=1$ 失效 |
| **积分判别法**（柯西） | $f$ 在 $[1,+\infty)$ 单调减且正，$f(n)=u_n$ | $\sum u_n$ 与 $\int_1^{+\infty}f\,\mathrm{d}x$ 同敛散 |

### 4. 任意项级数

| 判别法 | 条件 | 结论 |
| --- | --- | --- |
| **绝对收敛** | $\sum\left\lvert u_n\right\rvert$ 收敛 | $\sum u_n$ 收敛（反之不成立） |
| **莱布尼茨定理** | 交错，$u_n\ge u_{n+1}\to0$ | 收敛，$\left\lvert r_n\right\rvert\le u_{n+1}$ |
| **阿贝尔判别法** | $\sum b_n$ 收敛，$a_n$ 单调有界 | $\sum a_n b_n$ 收敛 |
| **狄利克雷判别法** | $\sum b_n$ 的部分和有界，$a_n$ 单调 $\to0$ | $\sum a_n b_n$ 收敛 |

> 判断**绝对收敛**：对 $\sum\lvert u_n\rvert$ 用正项级数的全部判别法。

---

## 二、反常积分（第十章）

### 1. 无穷限 $\int_a^{+\infty}f\,\mathrm{d}x$

| 判别法 | 条件 | 结论 |
| --- | --- | --- |
| **定义** | $\lim\limits_{A\to+\infty}\int_a^A f\,\mathrm{d}x$ 存在 | 收敛 |
| **柯西收敛原理** | $\forall\varepsilon>0\ \exists A$，$A',A''>A\Rightarrow\left\lvert\int_{A'}^{A''}f\right\rvert<\varepsilon$ | 收敛 |
| **绝对收敛** | $\int\left\lvert f\right\rvert$ 收敛 | $\int f$ 收敛 |
| **比较判别法** | $\left\lvert f\right\rvert\le\varphi$，$\int\varphi$ 收敛；或 $\left\lvert f\right\rvert\ge\varphi\ge0$，$\int\varphi$ 发散 | 收敛 / 发散 |
| **比较判别法（极限形式）** | $\lim\dfrac{\left\lvert f\right\rvert}{\varphi}=l$ | 同正项级数极限形式 |
| **柯西判别法** | $\left\lvert f\right\rvert\le\dfrac{c}{x^p}\ (p>1)$ | 绝对收敛（极限形式：$\lim x^p f=l$） |
| **阿贝尔判别法** | $\int f$ 收敛，$g$ 单调有界 | $\int fg$ 收敛 |
| **狄利克雷判别法** | $\left\lvert\int_a^A f\right\rvert\le K$，$g$ 单调 $\to0$ | $\int fg$ 收敛 |

**基准**：$\displaystyle\int_1^{+\infty}\frac{\mathrm{d}x}{x^p}$ 当且仅当 $p>1$ 收敛。

### 2. 无界函数 $\int_a^b f\,\mathrm{d}x$（奇点在 $a$）

| 判别法 | 条件 | 结论 |
| --- | --- | --- |
| **定义** | $\lim\limits_{\eta\to0^+}\int_{a+\eta}^b f\,\mathrm{d}x$ 存在 | 收敛 |
| **柯西收敛原理** | 奇点两侧的柯西条件 | 收敛 |
| **比较判别法** | 同无穷限 | 同无穷限 |
| **柯西判别法** | $\left\lvert f\right\rvert\le\dfrac{c}{(x-a)^p}\ (p<1)$ | 绝对收敛（极限形式） |
| **阿贝尔判别法** | $\int f$ 收敛，$g$ 单调有界 | $\int fg$ 收敛 |
| **狄利克雷判别法** | $\int_{a+\eta}^b f$ 对 $\eta$ 有界，$g$ 单调 $\to0$ | $\int fg$ 收敛 |

**基准**：$\displaystyle\int_a^{b}\frac{\mathrm{d}x}{(x-a)^p}$ 当且仅当 $p<1$ 收敛。

> **注意方向相反**：无穷限要求 $p>1$，奇点要求 $p<1$。
> **柯西主值**：奇点在 $c$ 内部时，$\lim_{\eta\to0}\left[\int_a^{c-\eta}f+\int_{c+\eta}^b f\right]$ 存在，称柯西主值存在（不保证积分收敛）。

---

## 三、函数项级数的一致收敛（第十一章）

### 1. 定义与柯西准则

| 名称 | 内容 |
| --- | --- |
| **一致收敛的定义** | $\left\|S_n-S\right\|=\sup\limits_{x\in X}\left\lvert S_n(x)-S(x)\right\rvert\to0$ |
| **柯西准则（一致）** | $\forall\varepsilon>0\ \exists N$，$n>N$ 时对一切 $p$ 和一切 $x\in X$：$\left\lvert u_{n+1}(x)+\cdots+u_{n+p}(x)\right\rvert<\varepsilon$ |
| **必要条件** | 一致收敛 $\Rightarrow u_n(x)$ 在 $X$ 上一致趋于 $0$ |

### 2. 判别法（一致收敛）

| 判别法 | 条件 | 结论 |
| --- | --- | --- |
| **魏尔斯特拉斯判别法**（M 判别法） | $\left\lvert u_n(x)\right\rvert\le a_n$，$\sum a_n$ 收敛 | $\sum u_n(x)$ 一致收敛 |
| **阿贝尔判别法** | $\sum b_n(x)$ 一致收敛，$a_n(x)$ 对每个 $x$ 单调且一致有界 | $\sum a_n(x)b_n(x)$ 一致收敛 |
| **狄利克雷判别法** | $\sum b_n(x)$ 部分和一致有界，$a_n(x)$ 单调且一致 $\to0$ | 一致收敛 |

### 3. 一致收敛的性质

| 性质 | 条件 |
| --- | --- |
| 和函数连续 | 每项连续 + 一致收敛 |
| 逐项求积 | 一致收敛 + 每项连续：$\int_a^b\sum u_n=\sum\int_a^b u_n$ |
| 逐项求导 | $\sum u_n'$ 一致收敛且 $\sum u_n$ 收敛，则 $\left(\sum u_n\right)'=\sum u_n'$ |

---

## 四、幂级数（第十一章 §2）

### 1. 收敛半径

$$
R=\frac{1}{\rho},\qquad \rho=\varlimsup_{n\to\infty}\sqrt[n]{\left\lvert a_n\right\rvert}
$$

若 $\lim\dfrac{\left\lvert a_{n+1}\right\rvert}{\left\lvert a_n\right\rvert}$ 存在，则 $R=\lim\dfrac{\left\lvert a_n\right\rvert}{\left\lvert a_{n+1}\right\rvert}$。

| 区间 | 结论 |
| --- | --- |
| $\left\lvert x\right\rvert<R$ | 绝对收敛 |
| $\left\lvert x\right\rvert>R$ | 发散 |
| $x=\pm R$ | **单独判断**（代入后变数项级数，用第九章的方法） |

### 2. 阿贝尔定理

- **阿贝尔第一定理**：在 $x=\xi$ 收敛 $\Rightarrow$ 在 $\left\lvert x\right\rvert<\left\lvert\xi\right\rvert$ 内绝对收敛；在 $\xi$ 发散 $\Rightarrow$ 在 $\left\lvert x\right\rvert>\left\lvert\xi\right\rvert$ 发散。
- **阿贝尔第二定理**：在收敛半径内**内闭一致收敛**；在端点收敛则和函数在该点**连续**（一致收敛可延拓到端点）。

### 3. 判别流程

1. 求收敛半径 $R$（柯西-阿达马定理）。
2. 开区间 $\left\lvert x\right\rvert<R$ 内绝对收敛，$\left\lvert x\right\rvert>R$ 发散。
3. 端点 $x=\pm R$ 代入，**逐个**判（莱布尼茨 / 比较 / p 级数 …）。

---

## 五、傅里叶级数（第十二章）

| 判别法 | 条件 | 结论 |
| --- | --- | --- |
| **傅里叶级数的收敛判别法** | $f$ 在 $[-\pi,\pi]$ 可积、绝对可积；$f(x\pm0)$ 存在，且两个**广义单侧导数** $\lim\limits_{\Delta x\to\pm0}\dfrac{f(x+\Delta x)-f(x\pm0)}{\Delta x}$ 都存在 | 收敛；连续点收敛于 $f(x)$，间断点收敛于 $\dfrac{f(x+0)+f(x-0)}{2}$ |
| **局部性定理** | 在 $x$ 点的敛散性只依赖于 $x$ 附近的值 | — |
| **迪尼定理（迪尼判别法）** | $\varphi(u)=f(x+u)+f(x-u)-2s$，$\dfrac{\varphi(u)}{u}$ 在 $[0,h]$ 可积 | 收敛于 $s$ |
| **利普希茨判别法** | $f$ 在 $x$ 连续且 $\left\lvert f(x\pm u)-f(x)\right\rvert\le Lu^{\alpha}\ (0<u\le h,\ 0<\alpha\le1)$ | 收敛于 $f(x)$ |
| **一致收敛性** | $f$ 在更宽区间 $[a-\delta,b+\delta]$ 上有**有界导数** | 傅里叶级数在 $[a,b]$ 上一致收敛于 $f$ |

> 辅助工具：**黎曼引理** $\int_a^b\psi(u)\sin tu\,\mathrm{d}u\to0\ (t\to\infty)$。

---

## 六、含参变量的反常积分（第十八章）

| 判别法 | 条件 | 结论 |
| --- | --- | --- |
| **一致收敛的定义** | $A_0(\varepsilon)$ 与 $y$ 无关（无穷限）；$\delta_0(\varepsilon)$ 与 $y$ 无关（奇点） | 一致收敛 |
| **魏尔斯特拉斯判别法** | $\left\lvert f(x,y)\right\rvert\le F(x)$，$\int F$ 收敛 | $\int f(x,y)\,\mathrm{d}x$ 一致收敛 |
| **阿贝尔判别法** | $\int f$ 一致收敛，$g$ 对 $x$ 单调且关于 $y$ 一致有界 | $\int fg$ 一致收敛 |
| **狄利克雷判别法** | $\left\lvert\int_a^A f\right\rvert$ 一致有界，$g$ 对 $x$ 单调且一致 $\to0$ | $\int fg$ 一致收敛 |

**一致收敛的用途**：连续性定理、积分顺序交换、积分号下求导。

---

## 七、常用比较基准（背下来）

| 级数 / 积分 | 收敛 | 发散 |
| --- | --- | --- |
| $\sum\dfrac{1}{n^p}$ | $p>1$ | $p\le1$ |
| $\sum q^n$ | $\left\lvert q\right\rvert<1$ | $\left\lvert q\right\rvert\ge1$ |
| $\sum\dfrac{1}{n(\ln n)^p}$ | $p>1$ | $p\le1$ |
| $\sum\dfrac{1}{n\ln n\ln\ln n}$ | — | 发散 |
| $\sum\dfrac{a^n}{n!}$ | 一切 $a$ | — |
| $\sum\dfrac{n!}{n^n}$ | 收敛 | — |
| $\sum\dfrac{n^k}{a^n}\ (a>1)$ | 收敛 | — |
| $\int_1^{+\infty}\dfrac{\mathrm{d}x}{x^p}$ | $p>1$ | $p\le1$ |
| $\int_a^{b}\dfrac{\mathrm{d}x}{(x-a)^p}$ | $p<1$ | $p\ge1$ |
| $\int_1^{+\infty}\dfrac{\mathrm{d}x}{x(\ln x)^p}$ | $p>1$ | $p\le1$ |
| $\int_0^{+\infty}\mathrm{e}^{-ax}\,\mathrm{d}x$ | $a>0$ | $a\le0$ |

---

## 八、一句话选法

| 看到什么 | 用什么 |
| --- | --- |
| $u_n\not\to0$ | 直接发散 |
| 正项级数，含阶乘 / $n^n$ / $a^n$ | 比值判别法（达朗贝尔） |
| 正项级数，含 $n$ 次方 / 幂指函数 | 根值判别法（柯西） |
| 分母有 $\ln n$ 因子 | 柯西积分判别法 |
| 各项与 $\frac1{n^p}$ 同阶 | 比较判别法（极限形式） |
| 交错级数 | 莱布尼茨 |
| $\sum\sin nx$、$\sum\cos nx$ | 狄利克雷 |
| 已知 $\sum b_n$ 收敛，再乘单调有界因子 | 阿贝尔 |
| 积分 $\int f$ 在 $(+\infty)$ 收敛，再乘单调有界 $g$ | 阿贝尔（积分版） |
| $\left\lvert\int_a^A f\right\rvert$ 有界，$g$ 单调 $\to0$ | 狄利克雷（积分版） |
| 函数项级数、幂级数、含参积分 | 先判**一致收敛**：M 判别法 / 阿贝尔 / 狄利克雷 |
