---
title: 数分笔记 · 第十二章 傅里叶级数和傅里叶变换
date: 2026-12-21 15:40:00
updated: 2026-12-21 15:40:00
description: 第十二章傅里叶级数与傅里叶变换的复习提纲：傅里叶系数、收敛判别法（黎曼引理、迪尼定理、利普希茨判别法）、复数形式，以及傅里叶变换的定义与性质，7 道例题。
categories:
  - [Mathematics, 数学分析]
mathnotes: true
---

![第十二章 傅里叶级数和傅里叶变换 思维导图](/img/mindmap/ch12.png)

## §1 函数的傅里叶级数展开

### 定义与定理

**定义**　设 $c$ 是任意实数，$[c,c+2\pi]$ 是长度为 $2\pi$ 的区间，由于三角函数 $\cos kx$，$\sin kx$ 是周期为 $2\pi$ 的函数，经过简单计算，有

$$
\begin{aligned}
&\int_c^{c+2\pi}\cos kx\,\mathrm{d}x=\int_0^{2\pi}\cos kx\,\mathrm{d}x=0,\\
&\int_c^{c+2\pi}\sin kx\,\mathrm{d}x=\int_0^{2\pi}\sin kx\,\mathrm{d}x=0,
\end{aligned}\quad k=1,2,\cdots. \tag{1}
$$

$$
\begin{aligned}
&\int_c^{c+2\pi}\sin kx\cos lx\,\mathrm{d}x=0,\\
&\int_c^{c+2\pi}\sin kx\sin lx\,\mathrm{d}x=0,\quad k\ne l;\ k,l=1,2,\cdots,\\
&\int_c^{c+2\pi}\cos kx\cos lx\,\mathrm{d}x=0,
\end{aligned} \tag{2}
$$

还有

$$
\begin{aligned}
&\int_c^{c+2\pi}\cos^2 kx\,\mathrm{d}x=\int_0^{2\pi}\cos^2 kx\,\mathrm{d}x=\int_0^{2\pi}\frac{1+\cos 2kx}{2}\,\mathrm{d}x=\pi,\\
&\int_c^{c+2\pi}\sin^2 kx\,\mathrm{d}x=\pi,\quad k=1,2,\cdots,\\
&\int_c^{c+2\pi}1^2\,\mathrm{d}x=2\pi,
\end{aligned} \tag{3}
$$

现在考察三角函数系

$$
\{1,\cos x,\sin x,\cos 2x,\sin 2x,\cdots,\cos nx,\sin nx,\cdots\},
$$

其中每一个函数在长为 $2\pi$ 的区间上定义，其中任何两个不同的函数的乘积沿区间上的积分等于零（见(1),(2)），而每个函数自身平方的积分非零（见(3)）。称这个函数系在长为 $2\pi$ 的区间上具有正交性；以后为确定起见，长度为 $2\pi$ 的区间常取为 $[-\pi,\pi]$ 或 $[0,2\pi]$。

**定义**　设周期为 $2\pi$ 的函数 $f(x)$ 在区间 $[-\pi,\pi]$ 上可积和绝对可积。按欧拉-傅里叶公式

$$
a_k=\frac{1}{\pi}\int_{-\pi}^{\pi}f(x)\cos kx\,\mathrm{d}x\quad(k=0,1,2,\cdots),
$$

$$
b_k=\frac{1}{\pi}\int_{-\pi}^{\pi}f(x)\sin kx\,\mathrm{d}x\quad(k=1,2,\cdots)
$$

来确定所有的数 $a_k,b_k$，从而作出三角级数

$$
\frac{a_0}{2}+\sum_{k=1}^{\infty}(a_k\cos kx+b_k\sin kx),
$$

称这级数是 $f(x)$ 关于三角函数系 $\{1,\cos x,\sin x,\cdots\}$ 的傅里叶级数，而 $a_k,b_k$ 称为 $f(x)$ 的傅里叶系数，记为

$$
f(x)\sim\frac{a_0}{2}+\sum_{k=1}^{\infty}(a_k\cos kx+b_k\sin kx).
$$

**傅里叶级数的收敛判别法**　设函数 $f(x)$ 在 $[-\pi,\pi]$ 上可积和绝对可积

$$
f(x)\sim\frac{a_0}{2}+\sum_{n=1}^{\infty}(a_n\cos nx+b_n\sin nx).
$$

若 $f(x)$ 在 $x$ 点的左右极限 $f(x-0)$ 和 $f(x+0)$ 都存在，并且两个广义单侧导数

$$
\lim_{\Delta x\to+0}\frac{f(x+\Delta x)-f(x+0)}{\Delta x},\qquad
\lim_{\Delta x\to-0}\frac{f(x+\Delta x)-f(x-0)}{\Delta x}
$$

都存在，则 $f(x)$ 的傅里叶级数在 $x$ 点收敛。当 $x$ 是 $f(x)$ 的连续点时它收敛于 $f(x)$，当 $x$ 是 $f(x)$ 的间断点（一定是第一类间断点）时收敛于 $\dfrac{1}{2}[f(x+0)+f(x-0)]$。

特别，若 $f(x)$ 在 $x$ 点可导或两个单侧导数 $f'_-(x)$ 和 $f'_+(x)$ 都存在，则 $f(x)$ 的傅里叶级数在 $x$ 点收敛于 $f(x)$。

**证明**　如果 $f(x)$ 在 $x$ 点有有限导数 $f'(x)$，或是有两个单侧的有限导数

$$
f'_+(x)=\lim_{u\to+0}\frac{f(x+u)-f(x)}{u},
$$

$$
f'_-(x)=\lim_{u\to+0}\frac{f(x-u)-f(x)}{-u},
$$

甚至只是有更一般的有限导数

$$
\lim_{u\to+0}\frac{f(x+u)-f(x+0)}{u},\qquad
\lim_{u\to+0}\frac{f(x-u)-f(x-0)}{-u},
$$

那么 $f(x)$ 的傅里叶级数在 $x$ 点收敛于 $f(x)$ 或

$$
\frac{f(x+0)+f(x-0)}{2}.
$$

因为这时对于函数 $f(x)$ 在 $x$ 点的 $\alpha=1$ 的利普希茨条件是成立的。

**傅里叶级数的复数形式**　由欧拉公式

$$
\cos\theta=\frac{1}{2}\left(\mathrm{e}^{\mathrm{i}\theta}+\mathrm{e}^{-\mathrm{i}\theta}\right),
$$

$$
\sin\theta=\frac{1}{2\mathrm{i}}\left(\mathrm{e}^{\mathrm{i}\theta}-\mathrm{e}^{-\mathrm{i}\theta}\right)=-\frac{\mathrm{i}}{2}\left(\mathrm{e}^{\mathrm{i}\theta}-\mathrm{e}^{-\mathrm{i}\theta}\right),
$$

得

$$
\begin{aligned}
&\frac{a_0}{2}+\sum_{n=1}^{\infty}(a_n\cos n\omega t+b_n\sin n\omega t)\\
&\quad=\frac{a_0}{2}+\sum_{n=1}^{\infty}\left(\frac{a_n-\mathrm{i}b_n}{2}\mathrm{e}^{\mathrm{i}n\omega t}+\frac{a_n+\mathrm{i}b_n}{2}\mathrm{e}^{-\mathrm{i}n\omega t}\right).
\end{aligned}
$$

如果记 $a_0=c_0$，$a_n-\mathrm{i}b_n=c_n$，$a_n+\mathrm{i}b_n=c_{-n}$ $(n=1,2,\cdots)$，那么上面的傅里叶级数就化成一个简洁的形式

$$
\frac{1}{2}\sum_{n=-\infty}^{+\infty}c_n\mathrm{e}^{\mathrm{i}n\omega t},
$$

这就是傅里叶级数的复数形式，$c_n$ 为复振幅，$c_n$ 与 $c_{-n}$ 是一对共轭复数。又

$$
\begin{aligned}
c_n&=a_n-\mathrm{i}b_n\\
&=\frac{2}{T}\int_{-T/2}^{T/2}f(t)\cos n\omega t\,\mathrm{d}t-\mathrm{i}\frac{2}{T}\int_{-T/2}^{T/2}f(t)\sin n\omega t\,\mathrm{d}t\\
&=\frac{2}{T}\int_{-T/2}^{T/2}f(t)\mathrm{e}^{-\mathrm{i}n\omega t}\,\mathrm{d}t\quad(n=1,2,\cdots),
\end{aligned}
$$

同样可得

$$
c_{-n}=a_n+\mathrm{i}b_n=\frac{2}{T}\int_{-T/2}^{T/2}f(t)\mathrm{e}^{\mathrm{i}n\omega t}\,\mathrm{d}t\quad(n=1,2,\cdots),
$$

$$
c_0=a_0=\frac{2}{T}\int_{-T/2}^{T/2}f(t)\,\mathrm{d}t,
$$

归结成一个形式，就有

$$
c_n=\frac{2}{T}\int_{-T/2}^{T/2}f(t)\mathrm{e}^{-\mathrm{i}n\omega t}\,\mathrm{d}t\qquad\left(\text{其中 }\omega=\frac{2\pi}{T},\ n=0,\pm 1,\pm 2,\cdots\right).
$$

**定义**　$S_n[f(x)]$ 的下列积分表达式都称为狄利克雷积分：

$$
S_n[f(x)]=\frac{1}{\pi}\int_{-\pi}^{\pi}f(x+u)\frac{\sin\frac{2n+1}{2}u}{2\sin\frac{u}{2}}\,\mathrm{d}u
$$

$$
=\frac{1}{\pi}\int_0^{\pi}[f(x+u)+f(x-u)]\frac{\sin\frac{2n+1}{2}u}{2\sin\frac{u}{2}}\,\mathrm{d}u.
$$

又因为

$$
\frac{2}{\pi}\int_0^{\pi}\frac{\sin\frac{2n+1}{2}u}{2\sin\frac{u}{2}}\,\mathrm{d}u=\frac{2}{\pi}\int_0^{\pi}\left(\frac{1}{2}+\sum_{k=1}^{n}\cos ku\right)\mathrm{d}u=1,
$$

所以

$$
S_n[f(x)]-s=\frac{1}{\pi}\int_0^{\pi}[f(x+u)+f(x-u)-2s]\frac{\sin\frac{2n+1}{2}u}{2\sin\frac{u}{2}}\,\mathrm{d}u.
$$

**黎曼引理**　设函数 $\psi(u)$ 在区间 $[a,b]$ 上可积和绝对可积，那么以下的极限式成立

$$
\lim_{p\to+\infty}\int_a^b\psi(u)\sin pu\,\mathrm{d}u=0,\qquad
\lim_{p\to+\infty}\int_a^b\psi(u)\cos pu\,\mathrm{d}u=0.
$$

**证明**　$1^\circ$ 先设 $\psi(u)$ 在 $[a,b]$ 上有界可积。注意到对任意区间 $[a,b]$，有

$$
\left|\int_a^b\sin pu\,\mathrm{d}u\right|=\left|\frac{-\cos pb+\cos pa}{p}\right|\le\frac{2}{p}.
$$

现在把区间 $[a,b]$ 分为小区间：$a=u_0<u_1<\cdots<u_n=b$，$\Delta u_i=u_i-u_{i-1}$，$M_i,m_i$ 分别是 $\psi(u)$ 在 $[u_{i-1},u_i]$ 上的上、下确界，$\omega_i=M_i-m_i$，就有

$$
\begin{aligned}
\left|\int_a^b\psi(u)\sin pu\,\mathrm{d}u\right|
&=\left|\sum_{i=1}^{n}\int_{u_{i-1}}^{u_i}\psi(u)\sin pu\,\mathrm{d}u\right|\\
&=\left|\sum_{i=1}^{n}\int_{u_{i-1}}^{u_i}[\psi(u)-m_i]\sin pu\,\mathrm{d}u+\sum_{i=1}^{n}\int_{u_{i-1}}^{u_i}m_i\sin pu\,\mathrm{d}u\right|\\
&\le\sum_{i=1}^{n}\int_{u_{i-1}}^{u_i}|\psi(u)-m_i|\,\mathrm{d}u+\sum_{i=1}^{n}|m_i|\left|\int_{u_{i-1}}^{u_i}\sin pu\,\mathrm{d}u\right|\\
&\le\sum_{i=1}^{n}\omega_i\Delta u_i+\frac{2}{p}\sum_{i=1}^{n}|m_i|,
\end{aligned}
$$

由于 $\psi(u)$ 可积，对于任意正数 $\varepsilon$，存在划分，使

$$
\sum_{i=1}^{n}\omega_i\Delta u_i<\frac{\varepsilon}{2},
$$

这时 $\sum\limits_{i=1}^{n}|m_i|$ 已定，再取 $p$ 充分大 $p\ge p_0$，可使

$$
\frac{2}{p}\sum_{i=1}^{n}|m_i|<\frac{\varepsilon}{2},
$$

因此，只要 $p\ge p_0$，就有

$$
\left|\int_a^b\psi(u)\sin pu\,\mathrm{d}u\right|<\varepsilon,
$$

此即

$$
\lim_{p\to+\infty}\int_a^b\psi(u)\sin pu\,\mathrm{d}u=0.
$$

$2^\circ$ 设 $\psi(u)$ 是无界且绝对可积的，不妨设只有 $b$ 点是奇点。因为 $|\psi(u)|$ 可积，所以对 $\varepsilon>0$，存在 $\eta>0$，使

$$
\int_{b-\eta}^{b}|\psi(u)|\,\mathrm{d}u<\varepsilon,
$$

从而

$$
\left|\int_a^b\psi(u)\sin pu\,\mathrm{d}u\right|\le\left|\int_a^{b-\eta}\psi(u)\sin pu\,\mathrm{d}u\right|+\left|\int_{b-\eta}^{b}\psi(u)\sin pu\,\mathrm{d}u\right|,
$$

右边的第一项根据 $1^\circ$，当 $p$ 充分大，可使它小于 $\varepsilon$；而后一积分的绝对值小于 $\int_{b-\eta}^{b}|\psi(u)|\,\mathrm{d}u<\varepsilon$，所以当 $p$ 充分大时

$$
\left|\int_a^b\psi(u)\sin pu\,\mathrm{d}u\right|<2\varepsilon,
$$

即

$$
\lim_{p\to+\infty}\int_a^b\psi(u)\sin pu\,\mathrm{d}u=0.
$$

同理可证

$$
\lim_{p\to+\infty}\int_a^b\psi(u)\cos pu\,\mathrm{d}u=0.
$$

**局部性定理**　函数 $f(x)$ 的傅里叶级数在 $x$ 点的收敛和发散情况，只和 $f(x)$ 在这一点 $x$ 的充分邻近区域的值有关。

**证明**　将 $S_n[f(x)]$ 的积分分成两部分

$$
\frac{1}{\pi}\int_0^{\pi}[f(x+u)+f(x-u)]\frac{\sin\frac{2n+1}{2}u}{2\sin\frac{u}{2}}\,\mathrm{d}u=\frac{1}{\pi}\left[\int_0^{\delta}+\int_{\delta}^{\pi}\right],
$$

这里 $0<\delta<\pi$。把第二个积分写为

$$
\frac{1}{\pi}\int_{\delta}^{\pi}\frac{f(x+u)+f(x-u)}{2\sin\frac{u}{2}}\cdot\sin\left(n+\frac{1}{2}\right)u\,\mathrm{d}u,
$$

积分号下的分式函数是可积和绝对可积的函数 $f(x+u)+f(x-u)$ 同有界连续函数 $\dfrac{1}{2\sin\frac{u}{2}}$ 的乘积，因此也是可积和绝对可积的。由黎曼引理推知，当 $n\to\infty$ 时，这一积分趋于零，所以 $S_n[f(x)]$ 的收敛问题就完全决定于积分

$$
\frac{1}{\pi}\int_0^{\delta}[f(x+u)+f(x-u)]\frac{\sin\frac{2n+1}{2}u}{2\sin\frac{u}{2}}\,\mathrm{d}u
$$

当 $n\to\infty$ 的极限情况。但在这积分中只涉及函数 $f(x)$ 在区间 $[x-\delta,x+\delta]$ 内的值，又 $\delta$ 是任意正数，这就证明了结论。

**迪尼定理（迪尼判别法）**　设能取到适当的 $s$，使由函数 $f(x)$ 以及 $x$ 点所作出的 $\varphi(u)=f(x+u)+f(x-u)-2s$ 满足条件：对某正数 $h$，使在 $[0,h]$ 上，$\dfrac{\varphi(u)}{u}$ 为可积和绝对可积，那么 $f(x)$ 的傅里叶级数在 $x$ 点收敛于 $s$。

**证明**　因为 $f$ 可积和绝对可积，所以

$$
\frac{\varphi(u)}{u}=\frac{f(x+u)+f(x-u)-2s}{u}
$$

在 $[h,\pi]$ 上可积和绝对可积，又由假定 $\dfrac{\varphi(u)}{u}$ 在 $[0,h]$ 上也是如此。由黎曼引理知道

$$
\lim_{n\to+\infty}\frac{1}{\pi}\int_0^{\pi}\frac{\varphi(u)}{u}\sin\frac{2n+1}{2}u\,\mathrm{d}u=0,
$$

这表示

$$
\lim_{n\to+\infty}S_n[f(x)]=s.
$$

通常遇到的函数中，在点 $x$ 连续或是有第一类间断的情形是常见的，这时 $f(x+0)$ 和 $f(x-0)$ 存在，以后只讨论这种函数的收敛性问题，而常假设

$$
s=\frac{f(x+0)+f(x-0)}{2}
$$

来进行讨论。特别当 $f(x)$ 在点 $x$ 连续时，取 $s=f(x)$。利用迪尼定理可以得到一些收敛的充分条件。

对于上面所说的点 $x$，在取了这样的 $s$ 以后，可写出

$$
\frac{\varphi(u)}{u}=\frac{f(x+u)+f(x-u)-f(x+0)-f(x-0)}{u}=\frac{f(x+u)-f(x+0)}{u}+\frac{f(x-u)-f(x-0)}{u},
$$

显然，如果 $\dfrac{f(x+u)-f(x+0)}{u}$ 和 $\dfrac{f(x-u)-f(x-0)}{u}$ 在 $[0,h]$ 上是可积和绝对可积的，$\dfrac{\varphi(u)}{u}$ 就能满足迪尼定理的条件，从而 $f(x)$ 的傅里叶级数在 $x$ 点收敛于 $\dfrac{f(x+0)+f(x-0)}{2}$。

**利普希茨（Lipschitz）判别法（迪尼判别法的一个推论）**　如果函数 $f(x)$ 在 $x$ 点连续，并且对于充分小的正数 $u$，在 $x$ 点的利普希茨条件

$$
|f(x\pm u)-f(x)|<Lu^{\alpha}\quad(0<u\le h)
$$

成立，其中 $L,\alpha$ 皆是正数，且 $\alpha\le 1$，那么 $f(x)$ 的傅里叶级数在 $x$ 点收敛于 $f(x)$。更一般地，如果对于充分小的 $u$ 成立，即

$$
|f(x\pm u)-f(x\pm 0)|<Lu^{\alpha},
$$

$L,\alpha$ 同前，那么 $f(x)$ 的傅里叶级数在 $x$ 点收敛于

$$
\frac{f(x+0)+f(x-0)}{2}.
$$

**证明**　设 $\alpha=1$，$\dfrac{f(x\pm u)-f(x\pm 0)}{u}$ 在 $[0,h]$ 上有界可积，所以适合迪尼定理的条件。

设 $\alpha<1$，$\left|\dfrac{f(x\pm u)-f(x\pm 0)}{u}\right|\le\dfrac{L}{u^{1-\alpha}}$。因为 $1-\alpha<1$，所以 $\dfrac{f(x\pm u)-f(x\pm 0)}{u}$ 在 $[0,h]$ 上可积和绝对可积，也适合迪尼定理的条件，从而结论成立。

在本节中，我们将不加证明地介绍傅里叶级数的几个重要性质。

**1. 一致收敛性**　（1）设周期为 $2\pi$ 的可积和绝对可积函数 $f(x)$ 在比 $[a,b]$ 更宽的区间 $[a-\delta,b+\delta]$（其中 $\delta>0$）上有有界导数 $f'(x)$，那么 $f(x)$ 的傅里叶级数在区间 $[a,b]$ 上一致收敛于 $f(x)$。

（2）设周期为 $2\pi$ 的可积和绝对可积函数 $f(x)$ 在比 $[a,b]$ 更宽的区间 $[a-\delta,b+\delta]$（其中 $\delta>0$）上连续且为分段单调函数，那么 $f(x)$ 的傅里叶级数在区间 $[a,b]$ 上一致收敛于 $f(x)$。

**2. 傅里叶级数的逐项求积和逐项求导**　设 $f(x)$ 是 $[-\pi,\pi]$ 上的分段连续函数，它的傅里叶级数是

$$
f(x)\sim\frac{a_0}{2}+\sum_{n=1}^{\infty}a_n\cos nx+b_n\sin nx.
$$

我们并不假定右端级数的和是 $f(x)$，甚至也不假定它收敛，然而它却可以逐项积分，设 $c$ 和 $x$ 是 $[-\pi,\pi]$ 上任意两点，则有

$$
\int_c^x f(t)\,\mathrm{d}t=\frac{a_0}{2}(x-c)+\sum_{n=1}^{\infty}\int_c^x(a_n\cos nt+b_n\sin nt)\,\mathrm{d}t.
$$

要留意的是，一般而言傅里叶级数不能逐项求导。

**3. 最佳平方平均逼近**　设 $T_n(x)$ 是任意一个 $n$ 次三角多项式

$$
T_n(x)=\frac{A_0}{2}+\sum_{k=1}^{n}A_k\cos kx+B_k\sin kx,
$$

其中 $A_0,A_k,B_k\ (k=1,2,\cdots)$ 都是常数。又设 $f(x)$ 是 $[-\pi,\pi]$ 上可积和平方可积函数，称

$$
\delta^2(f,T_n)=\frac{1}{2\pi}\int_{-\pi}^{\pi}(f(x)-T_n(x))^2\,\mathrm{d}x
$$

是用三角多项式 $T_n(x)$ 在平方平均意义下逼近 $f(x)$ 的偏差。我们问：选择怎样的三角多项式能够使这一偏差最小。

设 $f(x)$ 的傅里叶级数是

$$
f(x)\sim\frac{a_0}{2}+\sum_{n=1}^{\infty}a_n\cos nx+b_n\sin nx,
$$

我们并不假定右端的级数是否收敛以及是否收敛于 $f(x)$，但它的 $n$ 次部分和

$$
S_n(x)=\frac{a_0}{2}+\sum_{k=1}^{n}a_k\cos kx+b_k\sin kx
$$

是 $f(x)$ 的最佳平方平均逼近，亦即对任何 $n$ 次三角多项式 $T_n(x)$，都有

$$
\delta^2(f,S_n)\le\delta^2(f,T_n).
$$

### 例题

**例 1**　在 $[-\pi,\pi]$ 上展开函数 $f(x)=x$ 为傅里叶级数。

**解**　在 $[-\pi,\pi]$ 上，$x$ 是奇函数，所以 $a_k=0$；

$$
\begin{aligned}
b_k&=\frac{2}{\pi}\int_0^{\pi}x\sin kx\,\mathrm{d}x=\frac{2}{\pi}\left[-\frac{x\cos kx}{k}\Big|_0^{\pi}+\frac{1}{k}\int_0^{\pi}\cos kx\,\mathrm{d}x\right]\\
&=\frac{(-1)^{k-1}\cdot 2}{k},
\end{aligned}
$$

于是

$$
f(x)\sim 2\left(\sin x-\frac{\sin 2x}{2}+\frac{\sin 3x}{3}-\cdots+(-1)^{k-1}\frac{\sin kx}{k}+\cdots\right).
$$

右边级数在 $[-\pi,\pi]$ 上的收敛情况根据收敛判别法知

$$
f(x)\sim 2\sum_{k=1}^{\infty}\frac{(-1)^{k-1}}{k}\sin kx=
\begin{cases}
x, & -\pi<x<\pi,\\
0, & x=\pm\pi,
\end{cases}
$$

而在其他区间上，例如在 $[\pi,3\pi]$ 上为

$$
2\sum_{k=1}^{\infty}\frac{(-1)^{k-1}}{k}\sin kx=
\begin{cases}
x-2\pi, & \pi<x<3\pi,\\
0, & x=\pi,3\pi,
\end{cases}
$$

其傅里叶级数的图形如图 12-1 所示。

**例 2**　在 $[-\pi,\pi]$ 上展开函数

$$
f(x)=\begin{cases}
c_1, & -\pi<x<0,\\
c_2, & 0<x<\pi
\end{cases}
$$

为傅里叶级数。

**解**

$$
a_0=\frac{1}{\pi}\int_{-\pi}^{\pi}f(x)\,\mathrm{d}x=\frac{1}{\pi}\left(\int_{-\pi}^0 c_1\,\mathrm{d}x+\int_0^{\pi}c_2\,\mathrm{d}x\right)=c_1+c_2,
$$

$$
a_k=\frac{1}{\pi}\left(\int_{-\pi}^0 c_1\cos kx\,\mathrm{d}x+\int_0^{\pi}c_2\cos kx\,\mathrm{d}x\right)=0,
$$

$$
\begin{aligned}
b_k&=\frac{1}{\pi}\left(\int_{-\pi}^0 c_1\sin kx\,\mathrm{d}x+\int_0^{\pi}c_2\sin kx\,\mathrm{d}x\right)\\
&=\frac{(-1)^k-1}{\pi k}(c_1-c_2)=
\begin{cases}
0, & k\text{ 为偶数},\\
\dfrac{2(c_2-c_1)}{\pi k}, & k\text{ 为奇数},
\end{cases}
\end{aligned}
$$

所以

$$
\begin{aligned}
f(x)&\sim\frac{c_1+c_2}{2}+\frac{2(c_2-c_1)}{\pi}\left[\sin x+\frac{\sin 3x}{3}+\cdots+\frac{\sin(2k+1)x}{2k+1}+\cdots\right]\\
&=\begin{cases}
c_1, & -\pi<x<0,\\
c_2, & 0<x<\pi,\\
\dfrac{c_1+c_2}{2}, & x=0,\pm\pi.
\end{cases}
\end{aligned}
$$

**例 3**　在 $[0,2\pi]$ 上展开 $f(x)=x$ 为傅里叶级数。

**解**

$$
a_0=\frac{1}{\pi}\int_0^{2\pi}x\,\mathrm{d}x=2\pi,
$$

$$
a_k=\frac{1}{\pi}\int_0^{2\pi}x\cos kx\,\mathrm{d}x=\frac{1}{k\pi}x\sin kx\Big|_0^{2\pi}-\frac{1}{k\pi}\int_0^{2\pi}\sin kx\,\mathrm{d}x=0,
$$

$$
b_k=\frac{1}{\pi}\int_0^{2\pi}x\sin kx\,\mathrm{d}x=-\frac{2}{k},
$$

$$
\begin{aligned}
f(x)&\sim\pi-2\left(\sin x+\frac{\sin 2x}{2}+\cdots+\frac{\sin kx}{k}+\cdots\right)\\
&=\begin{cases}
x, & 0<x<2\pi,\\
\pi, & x=0,2\pi,
\end{cases}
\end{aligned}
$$

从此得到

$$
\frac{\pi-x}{2}=\sin x+\frac{\sin 2x}{2}+\cdots+\frac{\sin kx}{k}+\cdots\quad(0<x<2\pi).
$$

其傅里叶级数的图形如图 12-2 所示。

**例 4**　将 $f(x)=x$ 在 $[0,\pi]$ 上展开为余弦级数。

**解**　这一函数只在 $[0,\pi]$ 上有定义，因此需要把它延拓为整个实轴上有定义的周期函数，再根据题意，还必须把它延拓为偶函数。图 12-3 是根据上述要求画出的延拓后的函数图形。

$$
a_0=\frac{2}{\pi}\int_0^{\pi}x\,\mathrm{d}x=\pi,
$$

$$
\begin{aligned}
a_k&=\frac{2}{\pi}\int_0^{\pi}x\cos kx\,\mathrm{d}x\\
&=\frac{2}{k^2\pi}\left[(-1)^k-1\right]=
\begin{cases}
0, & k\text{ 为偶数},\\
-\dfrac{4}{\pi k^2}, & k\text{ 为奇数},
\end{cases}
\end{aligned}
$$

$$
b_k=0\quad(\text{因为延拓后的函数为偶函数}),
$$

故有

$$
x=\frac{\pi}{2}-\frac{4}{\pi}\left(\cos x+\frac{\cos 3x}{3^2}+\cdots+\frac{\cos(2k-1)x}{(2k-1)^2}+\cdots\right)\quad(0\le x\le\pi),
$$

在 $[-\pi,0]$ 上，右边的级数之和为 $-x$。

**例 5**　将以下函数展开为正弦级数

$$
f(x)=\begin{cases}
\sin\dfrac{\pi x}{l}, & 0<x<\dfrac{l}{2},\\[2mm]
0, & \dfrac{l}{2}<x<l.
\end{cases}
$$

**解**　与例 4 相仿，必须先将 $f(x)$ 作奇函数延拓，延拓后得

$$
a_k=0\quad(k=0,1,2,\cdots),
$$

$$
b_1=\frac{2}{l}\int_0^{l/2}\sin^2\frac{\pi x}{l}\,\mathrm{d}x=\frac{2}{\pi}\int_0^{\pi/2}\sin^2 t\,\mathrm{d}t=\frac{1}{2},
$$

$$
\begin{aligned}
b_k&=\frac{2}{l}\int_0^{l/2}\sin\frac{\pi x}{l}\sin\frac{k\pi x}{l}\,\mathrm{d}x\\
&=\begin{cases}
0, & k>1,\ k\text{ 为奇数},\\
-\dfrac{(-1)^{\frac{k}{2}}2k}{\pi(k^2-1)}, & k\text{ 为偶数},
\end{cases}
\end{aligned}
$$

$$
\begin{aligned}
f(x)&\sim\frac{1}{2}\sin\frac{\pi x}{l}-\frac{4}{\pi}\sum_{n=1}^{\infty}\frac{(-1)^n n}{4n^2-1}\sin\frac{2n\pi x}{l}\\
&=\begin{cases}
\sin\dfrac{\pi x}{l}, & 0<x<\dfrac{l}{2},\\[2mm]
0, & \dfrac{l}{2}<x<l,\\[2mm]
\dfrac{1}{2}, & x=\dfrac{l}{2},\\[2mm]
0, & x=0,l.
\end{cases}
\end{aligned}
$$

其傅里叶级数的图形如图 12-4 所示。

## §2 傅里叶变换

### 定义与定理

**定义**　称

$$
\int_{-\infty}^{+\infty}f(x)\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x
$$

是 $f(x)$ 的傅里叶变换，并把它记为 $F(f)$ 或 $\hat f(\omega)$。即

$$
F(f)=\hat f(\omega)=\int_{-\infty}^{+\infty}f(x)\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x.
$$

由 $f(x)$ 的绝对可积性以及 $|\mathrm{e}^{-\mathrm{i}\omega x}|=1$，可以证明（见习题 1,2）：

（1）$\hat f(\omega)$ 是 $\omega\in(-\infty,+\infty)$ 内的连续函数；

（2）黎曼引理：$\lim\limits_{\omega\to\infty}\hat f(\omega)=0$。

并称

$$
f(x)=\frac{1}{2\pi}\int_{-\infty}^{+\infty}\hat f(\omega)\mathrm{e}^{\mathrm{i}\omega x}\,\mathrm{d}\omega
$$

是 $\hat f(\omega)$ 的傅里叶逆变换，又称

$$
f(x)=\frac{1}{2\pi}\int_{-\infty}^{+\infty}\left[\int_{-\infty}^{+\infty}f(x)\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x\right]\mathrm{e}^{\mathrm{i}\omega x}\,\mathrm{d}x
$$

是 $f(x)$ 的傅里叶积分公式。

**傅里叶积分的三角形式**　

$$
\begin{aligned}
f(x)&=\frac{1}{2\pi}\int_{-\infty}^{+\infty}\left[\int_{-\infty}^{+\infty}f(\tau)\mathrm{e}^{-\mathrm{i}\omega\tau}\,\mathrm{d}\tau\right]\mathrm{e}^{\mathrm{i}\omega x}\,\mathrm{d}\omega\\
&=\frac{1}{2\pi}\int_{-\infty}^{+\infty}\left[\int_{-\infty}^{+\infty}f(\tau)\mathrm{e}^{\mathrm{i}\omega(x-\tau)}\,\mathrm{d}\tau\right]\mathrm{d}\omega\\
&=\frac{1}{2\pi}\int_{-\infty}^{+\infty}\left[\int_{-\infty}^{+\infty}f(\tau)\cos\omega(x-\tau)\,\mathrm{d}\tau+\mathrm{i}\int_{-\infty}^{+\infty}f(\tau)\sin\omega(x-\tau)\,\mathrm{d}\tau\right]\mathrm{d}\omega,
\end{aligned}
$$

记

$$
G(\omega)=\int_{-\infty}^{+\infty}f(\tau)\sin\omega(x-\tau)\,\mathrm{d}\tau,
$$

它是一个奇函数，因此 $\int_{-\infty}^{+\infty}G(\omega)\,\mathrm{d}\omega=0$，于是

$$
f(x)=\frac{1}{2\pi}\int_{-\infty}^{+\infty}\left[\int_{-\infty}^{+\infty}f(\tau)\cos\omega(x-\tau)\,\mathrm{d}\tau\right]\mathrm{d}\omega,
$$

这就是傅里叶积分的三角形式。或者，由于 $\int_{-\infty}^{+\infty}f(\tau)\cos\omega(x-\tau)\,\mathrm{d}\tau$ 是 $\omega$ 的偶函数，上述公式又可写为

$$
f(x)=\frac{1}{\pi}\int_0^{+\infty}\left[\int_{-\infty}^{+\infty}f(\tau)\cos\omega(x-\tau)\,\mathrm{d}\tau\right]\mathrm{d}\omega.
$$

**性质 1（线性）**　$F(a_1f_1+a_2f_2)=a_1F(f_1)+a_2F(f_2)$，其中 $a_1,a_2$ 是两个任意给定的常数。

**证明**　根据傅里叶变换的定义，证明是很明显的。

**性质 2（平移）**　对任何函数 $f(x)$，设 $\tau_sf(x)=f(x-s)$（即 $f(x)$ 的平移），那么 $F(\tau_sf)=\mathrm{e}^{-\mathrm{i}s\omega}F(f)$。这个性质表明平移后的傅里叶变换等于未作平移的傅里叶变换乘 $\mathrm{e}^{-\mathrm{i}s\omega}$。

**证明**

$$
\begin{aligned}
F(\tau_sf)&=\int_{-\infty}^{+\infty}f(x-s)\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x=\int_{-\infty}^{+\infty}f(t)\mathrm{e}^{-\mathrm{i}\omega(t+s)}\,\mathrm{d}t\\
&=\mathrm{e}^{-\mathrm{i}s\omega}\int_{-\infty}^{+\infty}f(t)\mathrm{e}^{-\mathrm{i}\omega t}\,\mathrm{d}t=\mathrm{e}^{-\mathrm{i}s\omega}F(f).
\end{aligned}
$$

**性质 3（导数）**　设 $f(x)\to 0\ (x\to\pm\infty)$，则

$$
F\left(\frac{\mathrm{d}}{\mathrm{d}x}f\right)=\mathrm{i}\omega F(f)
\quad\text{或}\quad
\hat f'=\mathrm{i}\omega\hat f.
$$

这一性质告诉我们，求导运算在傅里叶变换下成为乘积运算。

**证明**　利用分部积分公式，有

$$
\begin{aligned}
\hat f'(\omega)&=\int_{-\infty}^{+\infty}f'(x)\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x\\
&=f(x)\mathrm{e}^{-\mathrm{i}\omega x}\Big|_{-\infty}^{+\infty}+\mathrm{i}\omega\int_{-\infty}^{+\infty}f(x)\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x\\
&=\mathrm{i}\omega\hat f(\omega).
\end{aligned}
$$

### 例题

**例 1**　求单个矩形脉冲

$$
f(x)=\begin{cases}
h, & |x|<\dfrac{\tau}{2},\\[2mm]
0, & |x|>\dfrac{\tau}{2}
\end{cases}
$$

的傅里叶变换和傅里叶积分公式。

**解**

$$
\begin{aligned}
\hat f(\omega)&=\int_{-\infty}^{+\infty}f(x)\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x=\int_{-\tau/2}^{\tau/2}h\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x\\
&=\frac{2h}{\omega}\sin\frac{\omega\tau}{2}\quad(\omega\ne 0),
\end{aligned}
$$

$$
\hat f(0)=\int_{-\infty}^{+\infty}f(x)\,\mathrm{d}x=h\tau.
$$

傅里叶积分公式为

$$
f(x)=\frac{1}{2\pi}\int_{-\infty}^{+\infty}\frac{2h}{\omega}\sin\frac{\omega\tau}{2}\mathrm{e}^{\mathrm{i}\omega x}\,\mathrm{d}\omega.
$$

**例 2**　求衰减函数

$$
f(x)=\begin{cases}
\mathrm{e}^{-ax}, & x>0,\\
0, & x\le 0
\end{cases}
$$

的傅里叶变换。

**解**

$$
\hat f(\omega)=\int_0^{+\infty}\mathrm{e}^{-ax}\mathrm{e}^{-\mathrm{i}\omega x}\,\mathrm{d}x=\frac{1}{a+\mathrm{i}\omega}.
$$
