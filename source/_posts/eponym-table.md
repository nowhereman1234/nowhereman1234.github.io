---
title: 数分笔记 · 以人名命名的定理与公式
date: 2026-12-27 13:49:00
updated: 2026-12-27 13:49:00
description: 按章整理数学分析下册里以人名命名的定理和公式：柯西、阿贝尔、狄利克雷、莱布尼茨、黎曼、魏尔斯特拉斯、狄尼、利普希茨、傅里叶、欧拉……
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---
> 统计范围：第九、十、十一、十二、十七、十八章。只收**书上有专名**的定理和公式。

## 第九章 数项级数

| 名称 | 内容 |
| --- | --- |
| **柯西收敛原理** | $\sum u_n$ 收敛 $\iff$ $\forall\varepsilon>0\ \exists N$，$n>N$ 时对一切 $p$ 有 $\left\lvert u_{n+1}+\cdots+u_{n+p}\right\rvert<\varepsilon$ |
| **柯西判别法**（根值判别法） | 正项级数：$\sqrt[n]{u_n}\le q<1\Rightarrow$ 收敛；$\sqrt[n]{u_n}\ge1\Rightarrow$ 发散。极限形式：$r=\varlimsup\sqrt[n]{u_n}$，$r<1$ 收敛、$r>1$ 发散、$r=1$ 待定 |
| **达朗贝尔判别法**（比值判别法） | $\dfrac{u_n}{u_{n-1}}\le q<1\Rightarrow$ 收敛；$\ge1\Rightarrow$ 发散。极限形式同理 |
| **柯西积分判别法** | $f(n)=u_n$，$f$ 单调正，则 $\sum u_n$ 与 $\int_1^{+\infty}f(x)\,\mathrm{d}x$ 同敛散 |
| **莱布尼茨定理** | 交错级数 $\sum(-1)^{n+1}u_n$，若 $u_n\ge u_{n+1}\to0$，则收敛且 $\left\lvert r_n\right\rvert\le u_{n+1}$ |
| **阿贝尔变换** | $\sum\limits_{i=1}^{m}a_i b_i=\sum\limits_{i=1}^{m-1}(a_i-a_{i+1})B_i+a_m B_m$，其中 $B_i=\sum\limits_{k=1}^{i}b_k$ |
| **阿贝尔引理** | $\{a_i\}$ 单调、$\left\lvert B_i\right\rvert\le M\Rightarrow\left\lvert\sum a_i b_i\right\rvert\le M\left(\left\lvert a_1\right\rvert+2\left\lvert a_m\right\rvert\right)$ |
| **阿贝尔判别法** | $\sum b_n$ 收敛，$\{a_n\}$ 单调有界 $\Rightarrow\sum a_n b_n$ 收敛 |
| **狄利克雷判别法** | $\sum b_n$ 的部分和有界，$\{a_n\}$ 单调且 $\to0$ $\Rightarrow\sum a_n b_n$ 收敛 |
| **黎曼定理** | 条件收敛的级数，适当重排后可收敛于任意给定的数 $S$（包括 $\infty$） |
| **柯西乘积** | $c_n=u_1v_n+u_2v_{n-1}+\cdots+u_nv_1$ |
| **柯西定理** | $\sum u_n$、$\sum v_n$ 都绝对收敛 $\Rightarrow$ 一切乘积 $u_iv_k$ 按任意排列的级数绝对收敛，和为 $UV$ |
| **梅尔滕斯（Mertens）定理** | 一个绝对收敛、一个条件收敛时，柯西乘积仍收敛，和为 $AB$ |

## 第十章 反常积分

| 名称 | 内容 |
| --- | --- |
| **柯西收敛原理** | $\int_a^{+\infty}f\,\mathrm{d}x$ 收敛 $\iff\forall\varepsilon>0\ \exists A$，$A',A''>A\Rightarrow\left\lvert\int_{A'}^{A''}f\,\mathrm{d}x\right\rvert<\varepsilon$ |
| **柯西判别法** | 无穷限：$\left\lvert f(x)\right\rvert\le\dfrac{c}{x^p}\ (p>1)\Rightarrow$ 绝对收敛；奇点：$\left\lvert f(x)\right\rvert\le\dfrac{c}{(x-a)^p}\ (p<1)\Rightarrow$ 绝对收敛。均有极限形式 |
| **阿贝尔判别法** | $\int f$ 收敛，$g$ 单调有界 $\Rightarrow\int fg$ 收敛（§1 无穷限、§2 奇点两种形式） |
| **狄利克雷判别法** | $\left\lvert\int_a^A f\right\rvert$ 有界，$g$ 单调且 $\to0$ $\Rightarrow\int fg$ 收敛（同样有两种形式） |

> 注：**柯西主值**（奇点两侧对称取极限）也是以人名命名的概念，但它是定义，不是定理。

## 第十一章 函数项级数与幂级数

| 名称 | 内容 |
| --- | --- |
| **魏尔斯特拉斯判别法** | $\left\lvert u_n(x)\right\rvert\le a_n$，$\sum a_n$ 收敛 $\Rightarrow\sum u_n(x)$ 一致收敛 |
| **阿贝尔判别法** | $\sum b_n(x)$ 一致收敛，$a_n(x)$ 对每个 $x$ 单调且一致有界 $\Rightarrow\sum a_n(x)b_n(x)$ 一致收敛 |
| **狄利克雷判别法** | $\sum b_n(x)$ 的部分和一致有界，$a_n(x)$ 对每个 $x$ 单调且一致 $\to0$ $\Rightarrow$ 一致收敛 |
| **柯西-阿达马（Hadamard）定理** | 收敛半径 $R=1/\rho$，$\rho=\varlimsup\sqrt[n]{\left\lvert a_n\right\rvert}$ |
| **阿贝尔第一定理** | 在 $x=\xi$ 收敛 $\Rightarrow$ 在 $\left\lvert x-x_0\right\rvert<\left\lvert\xi-x_0\right\rvert$ 内绝对收敛 |
| **阿贝尔第二定理** | 收敛半径 $R$ 内闭一致收敛；端点收敛则一致收敛可延拓到端点 |

## 第十二章 傅里叶级数和傅里叶变换

| 名称 | 内容 |
| --- | --- |
| **欧拉-傅里叶公式** | $a_n=\dfrac1\pi\int_{-\pi}^{\pi}f(x)\cos nx\,\mathrm{d}x$，$b_n=\dfrac1\pi\int_{-\pi}^{\pi}f(x)\sin nx\,\mathrm{d}x$ |
| **黎曼引理** | $\psi$ 在 $[a,b]$ 可积 $\Rightarrow\int_a^b\psi(u)\sin tu\,\mathrm{d}u\to0\ (t\to\infty)$ |
| **迪尼定理**（迪尼判别法） | 设 $\varphi(u)=f(x+u)+f(x-u)-2s$，若 $\dfrac{\varphi(u)}{u}$ 在 $[0,h]$ 可积，则傅里叶级数在 $x$ 收敛于 $s$ |
| **利普希茨判别法** | $f$ 在 $x$ 连续且 $\left\lvert f(x+u)-f(x)\right\rvert\le Lu^{\alpha}\ (0<\alpha\le1)\Rightarrow$ 收敛于 $f(x)$ |
| **狄利克雷积分** | $S_n[f(x)]$ 的积分表达式 |
| **傅里叶变换** | $F(f)(\omega)=\int_{-\infty}^{+\infty}f(x)\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x$ |
| **傅里叶逆变换 / 傅里叶积分公式** | $f(x)=\dfrac1{2\pi}\int_{-\infty}^{+\infty}F(f)(\omega)\mathrm{e}^{\mathrm{i}\omega x}\,\mathrm{d}\omega$ |
| **欧拉公式** | $\mathrm{e}^{\mathrm{i}\theta}=\cos\theta+\mathrm{i}\sin\theta$（傅里叶级数复数形式用的） |

## 第十七章 含参变量的积分

**这一章没有以人名命名的定理。**

> 变限积分求导 $\dfrac{\mathrm{d}}{\mathrm{d}y}\int_{a(y)}^{b(y)}f\,\mathrm{d}x=\int_{a(y)}^{b(y)}f_y\,\mathrm{d}x+f(b(y),y)b'(y)-f(a(y),y)a'(y)$ 在书上叫 **定理 4**，没有给名字（通常叫莱布尼茨积分法则）。

## 第十八章 含参变量的反常积分

| 名称 | 内容 |
| --- | --- |
| **魏尔斯特拉斯判别法** | $\left\lvert f(x,y)\right\rvert\le F(x)$，$\int F$ 收敛 $\Rightarrow\int f(x,y)\,\mathrm{d}x$ 关于 $y$ 一致收敛 |
| **阿贝尔判别法** | $\int f$ 一致收敛，$g$ 对 $x$ 单调且关于 $y$ 一致有界 $\Rightarrow\int fg$ 一致收敛 |
| **狄利克雷判别法** | $\left\lvert\int_a^A f\right\rvert$ 一致有界，$g$ 对 $x$ 单调且一致 $\to0$ $\Rightarrow\int fg$ 一致收敛 |
| **欧拉积分** | $\Gamma(x)=\int_0^{+\infty}t^{x-1}\mathrm{e}^{-t}\,\mathrm{d}t$，$B(x,y)=\int_0^1t^{x-1}(1-t)^{y-1}\,\mathrm{d}t$ |
| **狄利克雷积分** | $\int_0^{+\infty}\dfrac{\sin x}{x}\,\mathrm{d}x=\dfrac{\pi}{2}$ |

---

## 附：书上有结论但没给专名的两条

| 位置 | 通常的叫法 | 书上的叫法 |
| --- | --- | --- |
| 第十一章 定理 1 | 柯西一致收敛原理 | 一致收敛的柯西充要条件（未给专名） |
| 第十七章 定理 4 | 莱布尼茨积分法则 | 定理 4（未给专名） |
