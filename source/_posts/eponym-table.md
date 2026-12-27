---
title: 数分笔记 · 核心定理与公式（按章）
date: 2026-12-27 13:49:00
updated: 2026-12-27 14:06:43
description: 按章整理数学分析下册的核心定理与公式，以及通常以人名命名的定理：柯西、阿贝尔、狄利克雷、莱布尼茨、黎曼、魏尔斯特拉斯、狄尼、利普希茨、傅里叶、欧拉……
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---
> 收录范围：第九、十、十一、十二、十七、十八章。
>
> 标 **◆** 的是**以人名命名**的定理或公式（书上有专名，或通常有人名）；其余是**核心定理**（书上可能只有编号，或根本没编号）。

## 第九章 数项级数

### 上极限与下极限

| 名称 | 内容 |
| --- | --- |
| 上极限、下极限的定义 | $\beta_k=\sup\limits_{n>k}\{a_n\}$，$\alpha_k=\inf\limits_{n>k}\{a_n\}$；$H=\lim\limits_{k\to\infty}\beta_k$，$h=\lim\limits_{k\to\infty}\alpha_k$，$h\le H$ |
| 定理 1（上极限的刻画） | $H$ 的任意 $\varepsilon$ 邻域内有无穷多项；$(H+\varepsilon,+\infty)$ 内至多有限项 |
| 定理 3（子列极限） | 存在子列收敛于 $H$，它是收敛子列极限的**最大值**；$h$ 为最小值 |
| 推论 | $\lim a_n=A\iff\varlimsup a_n=\varliminf a_n=A$ |

### 收敛性与基本性质

| 名称 | 内容 |
| --- | --- |
| 级数收敛的定义 | 部分和数列 $\{S_n\}$ 收敛于 $S$；否则发散 |
| 基本性质（线性） | 数乘、和差仍收敛 |
| 加括号 | 收敛级数任意加括号仍收敛且和不变（**反向不成立**：$1-1+1-\cdots$） |
| 性质 4（收敛的必要条件） | $\sum u_n$ 收敛 $\Rightarrow u_n\to0$（**不充分**：调和级数） |
| **◆ 柯西收敛原理** | $\sum u_n$ 收敛 $\iff\forall\varepsilon>0\ \exists N$，$n>N\Rightarrow\left\lvert u_{n+1}+\cdots+u_{n+p}\right\rvert<\varepsilon$ |
| 推论 | 去掉或添上有限项，不影响敛散性 |

### 正项级数

| 名称 | 内容 |
| --- | --- |
| 基本定理 | 部分和数列 $\{S_n\}$ 有上界 $\iff$ 级数收敛（无上界则发散到 $+\infty$） |
| 比较判别法 | $u_n\le cv_n$；极限形式 $\lim\dfrac{u_n}{v_n}=l\in(0,+\infty)$ |
| **◆ 柯西判别法**（根值判别法） | $\sqrt[n]{u_n}\le q<1$ 收敛；$\ge1$ 发散；极限形式 $r=\varlimsup\sqrt[n]{u_n}$ |
| **◆ 达朗贝尔判别法**（比值判别法） | $\dfrac{u_n}{u_{n-1}}\le q<1$ 收敛；$\ge1$ 发散；极限形式同理 |
| **◆ 柯西积分判别法** | $f(n)=u_n$，$f$ 单调正 $\Rightarrow\sum u_n$ 与 $\int_1^{+\infty}f\,\mathrm{d}x$ 同敛散 |

### 任意项级数

| 名称 | 内容 |
| --- | --- |
| 绝对收敛 / 条件收敛 | 定义 |
| 绝对收敛必收敛 | $\sum\left\lvert u_n\right\rvert$ 收敛 $\Rightarrow\sum u_n$ 收敛（反之不成立） |
| **◆ 莱布尼茨定理** | 交错级数 $u_n\ge u_{n+1}\to0$ $\Rightarrow$ 收敛，$\left\lvert r_n\right\rvert\le u_{n+1}$ |
| **◆ 阿贝尔变换** | $\sum\limits_{i=1}^{m}a_i b_i=\sum\limits_{i=1}^{m-1}(a_i-a_{i+1})B_i+a_mB_m$ |
| **◆ 阿贝尔引理** | $a_i$ 单调、$\left\lvert B_i\right\rvert\le M\Rightarrow\left\lvert\sum a_ib_i\right\rvert\le M\left(\left\lvert a_1\right\rvert+2\left\lvert a_m\right\rvert\right)$ |
| **◆ 阿贝尔判别法** | $\sum b_n$ 收敛，$a_n$ 单调有界 $\Rightarrow\sum a_nb_n$ 收敛 |
| **◆ 狄利克雷判别法** | $\sum b_n$ 部分和有界，$a_n$ 单调 $\to0$ $\Rightarrow\sum a_nb_n$ 收敛 |

### 绝对收敛与条件收敛的性质

| 名称 | 内容 |
| --- | --- |
| 更序级数 | 绝对收敛级数更序后仍绝对收敛，且和不变 |
| **◆ 黎曼定理** | 条件收敛的级数，适当重排可收敛于任意给定的数 $S$（包括 $\infty$） |
| **◆ 柯西乘积** | $c_n=u_1v_n+u_2v_{n-1}+\cdots+u_nv_1$ |
| **◆ 柯西定理** | $\sum u_n,\sum v_n$ 都绝对收敛 $\Rightarrow$ 乘积级数按任意排列绝对收敛，和为 $UV$ |
| **◆ 梅尔滕斯（Mertens）定理** | 一个绝对收敛、一个条件收敛 $\Rightarrow$ 柯西乘积收敛，和为 $AB$ |

## 第十章 反常积分

### §1 无穷限的反常积分

| 名称 | 内容 |
| --- | --- |
| 定义 | $\int_a^{+\infty}f\,\mathrm{d}x=\lim\limits_{A\to+\infty}\int_a^A f\,\mathrm{d}x$ |
| 绝对收敛 / 条件收敛 | 定义 |
| **◆ 柯西收敛原理** | $\forall\varepsilon>0\ \exists A$，$A',A''>A\Rightarrow\left\lvert\int_{A'}^{A''}f\,\mathrm{d}x\right\rvert<\varepsilon$ |
| 比较判别法 | $\left\lvert f\right\rvert\le\varphi$；极限形式 |
| **◆ 柯西判别法** | $\left\lvert f(x)\right\rvert\le\dfrac{c}{x^p}\ (p>1)\Rightarrow$ 绝对收敛；极限形式 |
| 第二中值定理 | $g$ 单调时 $\int_A^{A'}fg=g(A)\int_A^{\xi}f+g(A')\int_{\xi}^{A'}f$ |
| **◆ 阿贝尔判别法** | $\int f$ 收敛，$g$ 单调有界 $\Rightarrow\int fg$ 收敛 |
| **◆ 狄利克雷判别法** | $\left\lvert\int_a^A f\right\rvert\le K$，$g$ 单调且 $\to0\ (x\to+\infty)$ |

### §2 无界函数的反常积分

| 名称 | 内容 |
| --- | --- |
| 定义 | 奇点在 $x=b$：$\int_a^b f=\lim\limits_{\eta\to0^+}\int_a^{b-\eta}f\,\mathrm{d}x$ |
| **◆ 柯西收敛原理** | 奇点在 $a$ 时的柯西型条件 |
| **◆ 柯西判别法** | $\left\lvert f(x)\right\rvert\le\dfrac{c}{(x-a)^p}\ (p<1)\Rightarrow$ 绝对收敛；极限形式 |
| **◆ 阿贝尔判别法** | $\int_a^b f$ 收敛，$g$ 单调有界 $\Rightarrow\int_a^b fg$ 收敛 |
| **◆ 狄利克雷判别法** | $\int_{a+\eta}^b f$ 是 $\eta$ 的有界函数，$g$ 单调且 $\to0\ (x\to a)$ |
| **◆ 柯西主值** | $\lim\limits_{\eta\to0}\left[\int_a^{c-\eta}f+\int_{c+\eta}^b f\right]$ |

## 第十一章 函数项级数与幂级数

### §1 函数项级数的一致收敛

| 名称 | 内容 |
| --- | --- |
| 定义 1 | $\forall\varepsilon>0\ \exists N(\varepsilon)$，$n>N\Rightarrow\left\lvert S_n(x)-S(x)\right\rvert<\varepsilon$ 对一切 $x\in X$ |
| 定义 2 | $\left\|S_n-S\right\|=\sup\limits_{x\in X}\left\lvert S_n(x)-S(x)\right\rvert\to0$ |
| 一致收敛的柯西充要条件（柯西一致收敛原理） | 书上称「定理 1」，未给专名 |
| 定理 5（和的连续性） | 每项连续 + 一致收敛 $\Rightarrow$ 和函数连续 |
| 定理 6（逐项求积） | 一致收敛 + 每项连续 $\Rightarrow\int_a^b\sum u_n=\sum\int_a^b u_n$ |
| 定理 7（逐项求导） | $\sum u_n'$ 一致收敛且 $\sum u_n$ 收敛 $\Rightarrow$ 可逐项求导 |
| **◆ 魏尔斯特拉斯判别法** | $\left\lvert u_n(x)\right\rvert\le a_n$，$\sum a_n$ 收敛 $\Rightarrow$ 一致收敛 |
| **◆ 阿贝尔判别法** | $\sum b_n(x)$ 一致收敛，$a_n(x)$ 单调且一致有界 |
| **◆ 狄利克雷判别法** | $\sum b_n(x)$ 部分和一致有界，$a_n(x)$ 单调且一致 $\to0$ |

### §2 幂级数

| 名称 | 内容 |
| --- | --- |
| **◆ 柯西-阿达马（Hadamard）定理** | 收敛半径 $R=1/\rho$，$\rho=\varlimsup\sqrt[n]{\left\lvert a_n\right\rvert}$ |
| **◆ 阿贝尔第一定理** | 在 $x=\xi$ 收敛 $\Rightarrow\left\lvert x-x_0\right\rvert<\left\lvert\xi-x_0\right\rvert$ 内绝对收敛 |
| **◆ 阿贝尔第二定理** | 收敛半径内闭一致收敛；端点收敛则一致收敛可延拓到端点 |
| 幂级数的性质 | 内闭一致收敛，可逐项求导、逐项求积 |
| 泰勒级数 | 函数的幂级数展开 |

## 第十二章 傅里叶级数和傅里叶变换

### §1 函数的傅里叶级数展开

| 名称 | 内容 |
| --- | --- |
| 三角函数系的正交性 | $\int_{-\pi}^{\pi}\cos kx\sin lx\,\mathrm{d}x=0$ 等 |
| **◆ 欧拉-傅里叶公式** | $a_n=\dfrac1\pi\int_{-\pi}^{\pi}f\cos nx\,\mathrm{d}x$，$b_n=\dfrac1\pi\int_{-\pi}^{\pi}f\sin nx\,\mathrm{d}x$ |
| 傅里叶级数的收敛判别法 | 左右极限 + 两个广义单侧导数存在 $\Rightarrow$ 收敛 |
| **◆ 黎曼引理** | $\psi$ 可积 $\Rightarrow\int_a^b\psi(u)\sin tu\,\mathrm{d}u\to0\ (t\to\infty)$ |
| 局部性定理 | 在 $x$ 点的敛散性只依赖于 $x$ 附近的值 |
| **◆ 迪尼定理**（迪尼判别法） | $\varphi(u)=f(x+u)+f(x-u)-2s$，$\varphi(u)/u$ 可积 $\Rightarrow$ 收敛于 $s$ |
| **◆ 利普希茨判别法** | $\left\lvert f(x+u)-f(x)\right\rvert\le Lu^{\alpha}\Rightarrow$ 收敛于 $f(x)$ |
| 最佳平方平均逼近 | 傅里叶级数的部分和是 $n$ 次三角多项式中的最佳平方平均逼近 |
| 傅里叶级数的复数形式 | 用**欧拉公式** $\mathrm{e}^{\mathrm{i}\theta}=\cos\theta+\mathrm{i}\sin\theta$ 改写 |
| 傅里叶级数的性质 | 一致收敛性；逐项求积、逐项求导 |

### §2 傅里叶变换

| 名称 | 内容 |
| --- | --- |
| **◆ 傅里叶变换** | $F(f)(\omega)=\int_{-\infty}^{+\infty}f(x)\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x$ |
| **◆ 傅里叶逆变换 / 傅里叶积分公式** | $f(x)=\dfrac1{2\pi}\int_{-\infty}^{+\infty}F(f)(\omega)\mathrm{e}^{\mathrm{i}\omega x}\,\mathrm{d}\omega$ |
| 傅里叶积分的三角形式 | $\int_0^{+\infty}\left[A(\omega)\cos\omega x+B(\omega)\sin\omega x\right]\mathrm{d}\omega$ |
| 性质 1（线性） | $F(a_1f_1+a_2f_2)=a_1F(f_1)+a_2F(f_2)$ |
| 性质 2（平移） | $F(\tau_sf)=\mathrm{e}^{-\mathrm{i}s\omega}F(f)$ |
| 性质 3（导数） | $F(f')=\mathrm{i}\omega F(f)$ |

## 第十七章 含参变量的积分

| 名称 | 内容 |
| --- | --- |
| 定义 | $I(y)=\int_a^b f(x,y)\,\mathrm{d}x$，$y\in[c,d]$ |
| 定理 1（连续性） | $f$ 在矩形上连续 $\Rightarrow I(y)$ 连续 |
| 可微性 | $I'(y)=\int_a^b f_y(x,y)\,\mathrm{d}x$（积分号下求导） |
| 可积性（定理 5） | 积分顺序可交换：$\int_c^d\mathrm{d}y\int_a^b f\,\mathrm{d}x=\int_a^b\mathrm{d}x\int_c^d f\,\mathrm{d}y$ |
| 定理 4（变限积分求导） | $\dfrac{\mathrm{d}}{\mathrm{d}y}\int_{a(y)}^{b(y)}f\,\mathrm{d}x=\int_{a(y)}^{b(y)}f_y\,\mathrm{d}x+f(b(y),y)b'(y)-f(a(y),y)a'(y)$；**通常称莱布尼茨积分法则**，书上未给专名 |

## 第十八章 含参变量的反常积分

| 名称 | 内容 |
| --- | --- |
| 定义 1、定义 2 | 一致收敛的定义（无穷限 / 无界函数） |
| **◆ 魏尔斯特拉斯判别法** | $\left\lvert f(x,y)\right\rvert\le F(x)$，$\int F$ 收敛 $\Rightarrow$ 一致收敛 |
| 连续性定理 | 一致收敛 $\Rightarrow\int_a^{+\infty}f(x,y)\,\mathrm{d}x$ 关于 $y$ 连续 |
| 积分顺序交换定理 | $\int_c^d\mathrm{d}y\int_a^{+\infty}f\,\mathrm{d}x=\int_a^{+\infty}\mathrm{d}x\int_c^d f\,\mathrm{d}y$ |
| 积分号下求导的定理 | $I'(y)=\int_a^{+\infty}f_y(x,y)\,\mathrm{d}x$ |
| **◆ 阿贝尔判别法** | $\int f$ 一致收敛，$g$ 对 $x$ 单调且关于 $y$ 一致有界 |
| **◆ 狄利克雷判别法** | $\left\lvert\int_a^A f\right\rvert$ 一致有界，$g$ 对 $x$ 单调且一致 $\to0$ |
| **◆ 欧拉积分** | $\Gamma(x)$、$B(x,y)$ 的定义与性质 |
| **◆ 狄利克雷积分** | $\int_0^{+\infty}\dfrac{\sin x}{x}\,\mathrm{d}x=\dfrac{\pi}{2}$ |

---

## 附：书上有结论但没给专名的两条

| 位置 | 通常的叫法 | 书上的叫法 |
| --- | --- | --- |
| 第十一章 定理 1 | 柯西一致收敛原理 | 「一致收敛的柯西充要条件」，未给专名 |
| 第十七章 定理 4 | 莱布尼茨积分法则 | 「定理 4」，未给专名 |
