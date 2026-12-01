---
title: Numbers and Sets - Bonus Lecture Distribution of Primes
course: Part IA Numbers and Sets
material_type: lecture notes
chapter: bonus
source_file: Bonus Lecture.pdf
drive_file_id: 1gzn1O662jUaayZ5RGokuqdEpsV7K_CeD
source_url: https://drive.google.com/file/d/1gzn1O662jUaayZ5RGokuqdEpsV7K_CeD/view
source_pages: 4
tags: [lecture, numbers-and-sets]
---

# Numbers and Sets — Bonus Lecture: Distribution of Primes

> [!abstract] Overview
> How many primes are there up to $x$? The prime-counting function $\pi(x)$ grows like $x/\log x$ (Prime Number Theorem), and the Riemann Hypothesis is equivalent to a sharp error bound for its approximation by $\operatorname{Li}(x)$. Chebyshev's theorem proves the weaker statement that $\pi(x)$ lies between two constant multiples of $x/\log x$, using only the central binomial coefficient $\binom{2n}n$.
> Prerequisites: [[Numbers and Sets - Chapter 1 Elementary Number Theory]] (primes, unique factorisation); [[Binomial Coefficients]].

## Results index

| Result | Statement in brief | Page |
| --- | --- | --- |
| [[#The Riemann Hypothesis]] | $\lvert\pi(X)-\operatorname{Li}(X)\rvert\le\sqrt X\log X$; stronger than $\pi(X)\sim X/\log X$ | 1 |
| [[#Theorem — Chebyshev's theorem]] | $c_1\frac x{\log x}\le\pi(x)\le c_2\frac x{\log x}$ for $x\ge2$ | 2 |
| [[#Proof of the upper bound]] | $\pi(2^k)\le3\cdot2^k/k$ by induction; $c_2=6\log2$ | 2 |
| [[#Proof of the lower bound]] | $p^{v_p(N)}\le2n$; $c_1=\frac{\log2}2$ | 3–4 |

Throughout, $\log$ is the natural logarithm.

## The Riemann Hypothesis

The Riemann Hypothesis is usually stated in terms of the zeros of the **Riemann zeta function**
$$\zeta(s)=\sum_{n=1}^\infty\frac1{n^s},\qquad s\in\mathbb C,\ \operatorname{Re}(s)>1.$$
The series converges only for $\operatorname{Re}(s)>1$ (at $s=1$ it is the divergent harmonic series). Elsewhere $\zeta$ denotes the analytic continuation of this function to $\mathbb C\setminus\{1\}$, with a pole at $s=1$; the zeros in the Riemann Hypothesis lie in the strip $0<\operatorname{Re}(s)<1$, outside the region where the series converges.
It can also be phrased as a conjecture about the distribution of primes. Let
$$\pi(X)=\#\{1\le n\le X:\ n\text{ is prime}\}.$$
Then the Riemann Hypothesis is equivalent to
$$|\pi(X)-\operatorname{Li}(X)|\le\sqrt X\log X,\qquad\text{where}\qquad\operatorname{Li}(X)=\int_2^X\frac{dt}{\log t}\sim\frac X{\log X}+\cdots.$$
This is stronger than the **Prime Number Theorem**, which states that
$$\pi(X)\sim\frac X{\log X}.$$

> [!note] Explanation
> $f(X)\sim g(X)$ means $f(X)/g(X)\to1$ as $X\to\infty$. The Prime Number Theorem only says that the relative error of $X/\log X$ tends to $0$; the Riemann Hypothesis bounds the absolute error of $\operatorname{Li}(X)$ by about $\sqrt X\log X$, which is much smaller than $X/\log X$.

## Theorem — Chebyshev's theorem

There exist constants $c_2>c_1>0$ such that for all $x\ge2$,
$$c_1\frac x{\log x}\le\pi(x)\le c_2\frac x{\log x}.$$
We may take $c_1=\frac{\log2}2\approx0.346$ and $c_2=6\log2\approx4.158$ (for $x$ sufficiently large).

### Proof of the upper bound

We show by induction on $k$ that for all $k\ge1$,
$$\pi(2^k)\le3\cdot\frac{2^k}k.\tag{$*$}$$
Let $N=\binom{2n}n$. Then
$$2^{2n}>N=\binom{2n}n=\frac{2n(2n-1)(2n-2)\cdots(n+1)}{n(n-1)\cdots3\cdot2\cdot1}\ \ge\prod_{\substack{n<p\le2n\\p\text{ prime}}}p,$$
so
$$2^{2n}>N\ge n^{\pi(2n)-\pi(n)},$$
where $\pi(2n)-\pi(n)$ is the number of primes $p$ with $n<p\le2n$. Hence
$$\pi(2n)-\pi(n)\le2\log2\,\frac n{\log n}.$$
Therefore, assuming $(*)$ for $k$ and taking $n=2^k$,
$$\begin{aligned}
\pi(2^{k+1})&\le\pi(2^k)+2\log2\,\frac{2^k}{\log2^k}\\
&\le3\cdot\frac{2^k}k+\frac{2^{k+1}}k\\
&=5\cdot\frac{2^{k+1}}{2k}\\
&\le3\cdot\frac{2^{k+1}}{k+1}\qquad\text{for }k\ge5,
\end{aligned}$$
and $(*)$ is easy to check directly for $k\le5$.

Thus, if $2^k<x\le2^{k+1}$ for some integer $k$, then
$$\pi(x)\overset{(1)}\le\pi(2^{k+1})\overset{(*)}\le6\cdot\frac{2^k}{k+1}<6\cdot\frac{2^k}k=6\log2\,\frac{2^k}{\log2^k}\overset{(2)}<6\log2\,\frac x{\log x},$$
using in (1) that $x\le2^{k+1}$ and in (2) that $x>2^k$ and $x/\log x$ is increasing for $x\ge e$.

> [!note] Explanation
> Every prime $p$ with $n<p\le2n$ appears in the numerator $2n(2n-1)\cdots(n+1)$ but cannot be cancelled by the denominator $n!$, whose factors are all $\le n$; so the product of these primes divides $N$. Each such prime exceeds $n$, giving $N\ge n^{\pi(2n)-\pi(n)}$. Taking logs, $2n\log2>(\pi(2n)-\pi(n))\log n$. In the induction, $2\log2\cdot\frac{2^k}{\log2^k}=2\log2\cdot\frac{2^k}{k\log2}=\frac{2^{k+1}}k$, and $5\cdot\frac{2^{k+1}}{2k}\le3\cdot\frac{2^{k+1}}{k+1}\iff5(k+1)\le6k\iff k\ge5$. Directly: $\pi(2)=1$, $\pi(4)=2$, $\pi(8)=4$, $\pi(16)=6$, $\pi(32)=11$ are at most $6,\ 6,\ 8,\ 12,\ 19.2$.

### Proof of the lower bound

Again consider
$$N=\binom{2n}n=\prod_{p\le2n}p^{v_p(N)},\tag{$\dagger$}$$
where $v_p(t)$ is the exponent of $p$ in the prime factorisation of $t$.

**Observation.** Given $t\in\mathbb N$,
$$v_p(t!)=\Big\lfloor\frac tp\Big\rfloor+\Big\lfloor\frac t{p^2}\Big\rfloor+\Big\lfloor\frac t{p^3}\Big\rfloor+\cdots=\sum_{n=1}^\infty\Big\lfloor\frac t{p^n}\Big\rfloor.$$
In fact this is a finite sum.

We show that $p^{v_p(N)}\le2n$ for all primes $p$. Indeed,
$$v_p(N)=v_p\big((2n)!\big)-2v_p(n!)=\sum_{j=1}^\infty\Big(\Big\lfloor\frac{2n}{p^j}\Big\rfloor-2\Big\lfloor\frac n{p^j}\Big\rfloor\Big).$$
But if $x\ge0$, then $\lfloor2x\rfloor-2\lfloor x\rfloor\in\{0,1\}$. So if $p^k>2n$,
$$v_p(N)=\sum_{j=1}^{k-1}\Big(\Big\lfloor\frac{2n}{p^j}\Big\rfloor-2\Big\lfloor\frac n{p^j}\Big\rfloor\Big)\le k-1.$$
It follows from $(\dagger)$ that
$$\log N=\sum_{p\le2n}v_p(N)\log p\le\sum_{p\le2n}\frac{\log2n}{\log p}\log p\le\pi(2n)\log2n.$$
Moreover,
$$2^{2n}=(1+1)^{2n}=2+\sum_{j=1}^{2n-1}\binom{2n}j\le2+(2n-1)N\le2nN,$$
so $N\ge\dfrac{2^{2n}}{2n}$, or $\log N\ge2n\log2-\log2n$.

Putting everything together, for $2n\overset{(1)}\le x\overset{(2)}\le2n+2$,
$$\begin{aligned}
\pi(x)&\overset{(1)}\ge\pi(2n)\ge\frac1{\log2n}\log N\\
&\ge\frac1{\log2n}\big(2n\log2-\log2n\big)\\
&=\log2\cdot\frac{2n}{\log2n}-1\\
&\overset{(1)\,\&\,(2)}\ge\log2\cdot\frac{x-2}{\log x}-1\\
&\ge\frac{\log2}2\cdot\frac x{\log x}.
\end{aligned}$$

> [!note] Explanation
> The terms with $p^j>2n$ vanish because then $\lfloor2n/p^j\rfloor=\lfloor n/p^j\rfloor=0$. Choosing $k$ least with $p^k>2n$ gives $p^{k-1}\le2n$, so $p^{v_p(N)}\le p^{k-1}\le2n$, i.e. $v_p(N)\log p\le\log2n$. The bound $\binom{2n}j\le N$ holds because the central binomial coefficient is the largest in its row. In the last two steps, $2n\ge x-2$ by (2) and $\log2n\le\log x$ by (1); the final inequality, $\frac{\log2}2\,x-2\log2\ge\log x$ after rearranging, holds for $x$ sufficiently large.
