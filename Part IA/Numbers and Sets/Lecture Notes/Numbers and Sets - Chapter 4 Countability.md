---
title: Numbers and Sets - Chapter 4 Countability
course: Part IA Numbers and Sets
material_type: lecture notes
chapter: 4
source_file: Ch4. Countability.pdf
drive_file_id: 1BP8s-umleZR5F0W7zdTZInHoTPxS-Vfh
source_url: https://drive.google.com/file/d/1BP8s-umleZR5F0W7zdTZInHoTPxS-Vfh/view
source_pages: 11
tags: [lecture, numbers-and-sets]
---

# Numbers and Sets — Chapter 4: Countability

> [!abstract] Overview
> Comparing the sizes of infinite sets. A set is countable if it is finite or in bijection with $\mathbb N$, i.e. if its elements can be listed $x_1,x_2,\dots$. Finite sets, $\mathbb N$ and $\mathbb Z$ are countable, and so is every subset of $\mathbb N$. Equivalently, $X$ is countable if it injects into $\mathbb N$, or if it is empty or $\mathbb N$ maps onto it. Subsets of countable sets, $\mathbb N\times\mathbb N$, $\mathbb Z^k$, countable unions of countable sets, $\mathbb Q$ and the algebraic numbers are all countable. But $\mathbb R$ is uncountable (diagonal argument), so there are uncountably many transcendental numbers; $\mathcal P(\mathbb N)$ is uncountable, and no set is in bijection with its power set. Finally, sizes are compared by injections, and the Schröder–Bernstein theorem turns injections both ways into a bijection.
> Prerequisite: [[Numbers and Sets - Chapter 3 Sets, Functions and Relations]] (bijections, finite sets).

## Results index

| Result | Statement in brief | Page |
| --- | --- | --- |
| [[#Definition — Countable and countably infinite]] | finite, or a bijection $X\to\mathbb N$ | 1 |
| [[#Examples — countable sets]] | finite sets, $\mathbb N$, $\mathbb Z$ | 1 |
| [[#Lemma 1 — Subsets of N are countable]] | any $A\subseteq\mathbb N$ is countable | 1–2 |
| [[#Theorem 2 — Characterisations of countability]] | countable $\iff$ injection $X\to\mathbb N$ $\iff$ $X=\varnothing$ or surjection $\mathbb N\to X$ | 2 |
| [[#Corollary 3 — Subsets of countable sets]] | subsets of countable sets are countable | 3 |
| [[#Theorem 4 — N × N is countable]] | diagonal listing; or $(x,y)\mapsto2^x3^y$ | 3 |
| [[#Corollary 5 — Z × Z is countable]] | and $\mathbb Z^k$ by induction | 3 |
| [[#Theorem 6 — Countable unions of countable sets]] | $x=a_j^{(i)}\mapsto2^i3^j$; $\mathbb Q$ countable | 4 |
| [[#Theorem 7 — Algebraic numbers are countable]] | integer polynomials of degree $d$ inject into $\mathbb Z^{d+1}$ | 4 |
| [[#Theorem 8 — R is uncountable]] | diagonal argument on decimal expansions; $(0,1)$ uncountable | 5 |
| [[#Corollary 9 — Transcendental numbers]] | $\mathbb R\setminus\mathbb A$ is uncountable | 5 |
| [[#Theorem 10 — P(N) is uncountable]] | $S=\{n:n\notin S_n\}$; or inject $(0,1)$ via binary | 6 |
| [[#Theorem 11 — No bijection between X and P(X)]] | $S=\{x:x\notin f(x)\}$ is never hit; no universal set; disjoint open intervals | 6–7 |
| [[#Summary — proving (un)countability]] | list / inject / countable unions / use $\mathbb Q$; diagonalise / inject an uncountable set | 8 |
| [[#Lemma 12 — Injections and surjections]] | for non-empty $A,B$: injection $A\to B$ $\iff$ surjection $B\to A$ | 8–9 |
| [[#Theorem 13 — Schröder–Bernstein theorem]] | injections both ways $\Rightarrow$ a bijection; ancestor sequences; $[0,1]$ vs $[0,1]\cup[2,3]$ | 9–11 |

## 4.1 Countable sets

We would like to talk about sizes of infinite sets. E.g. $\mathbb N$ "looks smaller than" $\mathbb Z$, and "a lot smaller than" $\mathbb Q$, which in turn looks "much smaller than" $\mathbb R$.

### Definition — Countable and countably infinite

A set $X$ is **countable** if $X$ is finite or there is a bijection $X\to\mathbb N$. That is, $X$ is countable if and only if we can list the elements of $X$ as $x_1,x_2,\dots$ (the list might terminate).

If $X$ is countable but not finite, it is said to be **countably infinite**.

### Examples — countable sets

1. Any finite set is countable.
2. $\mathbb N$ is countable.
3. $\mathbb Z$ is countable, as we may list the elements of $\mathbb Z$ as $0,1,-1,2,-2,\dots$, i.e.
$$x_n=\begin{cases}\dfrac n2&\text{if }n\text{ is even},\\[2mm]-\dfrac{n-1}2&\text{if }n\text{ is odd}.\end{cases}$$

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex]
  \draw[->] (-3,0) -- (3,0) node[right] {$Z$};
  \foreach \x in {-2,-1,0,1,2} {\draw (\x,0.08) -- (\x,-0.08) node[below] {\small$\x$};}
  \draw[red,->] (0,0) to[bend left=70] (1,0);
  \draw[red,->] (1,0) to[bend right=70] (-1,0);
  \draw[red,->] (-1,0) to[bend left=70] (2,0);
  \draw[red,->] (2,0) to[bend right=70] (-2,0);
\end{tikzpicture}
\end{document}
```
*Listing $\mathbb Z$ by zig-zagging out from $0$: $x_1=0$, $x_2=1$, $x_3=-1$, $x_4=2$, $x_5=-2,\dots$; every integer appears exactly once.*

### Lemma 1 — Subsets of N are countable

Any subset of $\mathbb N$ is countable.

**Proof.** If $S\subseteq\mathbb N$ is non-empty, by the well-ordering principle there is a least element $s_1\in S$. If $S\setminus\{s_1\}\ne\varnothing$, by WOP there is a least element $s_2\in S\setminus\{s_1\}$. If $S\setminus\{s_1,s_2\}\ne\varnothing$, and so on.

If at some point this process ends, then $S=\{s_1,s_2,\dots,s_m\}$ is finite. If it goes on forever, then the map
$$g:\mathbb N\to S,\qquad n\mapsto s_n$$
is well defined (for every $n$ there is a unique $s_n$) and is injective. It is also surjective: if $k\in S$, then $k\in\mathbb N$, and there are fewer than $k$ elements of $S$ less than $k$, so $k=s_n$ for some $n\le k$.

> [!note] Explanation
> The listing is increasing, $s_1<s_2<\cdots$, so if $k$ has exactly $r$ elements of $S$ below it (with $r<k$, since they all lie in $\{1,\dots,k-1\}$), then $k$ is chosen at step $r+1$: $k=s_{r+1}$. (If $S=\varnothing$, it is finite.)

**Warning.** In $\mathbb R$, let $S=\{\frac12,\frac23,\frac34,\dots\}\cup\{1\}$. Then $S$ is countable, as we can list it as $1,\frac12,\frac23,\dots$. But if we had tried to list the elements in increasing order (as in the proof of Lemma 1), then $1$ would not be in the list.

### Theorem 2 — Characterisations of countability

The following statements are equivalent:
1. $X$ is countable;
2. there is an injection $X\to\mathbb N$;
3. $X=\varnothing$ or there is a surjection $\mathbb N\to X$.

**Proof.** (1) $\Rightarrow$ (2): if $X$ is finite, it obviously injects into $\mathbb N$, and if $X$ bijects with $\mathbb N$, then it certainly injects into $\mathbb N$.

(2) $\Rightarrow$ (1): if there is an injection $f:X\to\mathbb N$, then $f$ is a bijection between $X$ and $S=f(X)$. If $S$ is finite, then so is $X$. If $S$ is infinite, then by Lemma 1 there is a bijection $g:S\to\mathbb N$, and thus
$$X\xrightarrow{\ f\ }S\xrightarrow{\ g\ }\mathbb N$$
is a bijection.

Plainly (1) $\Rightarrow$ (3). Finally, (3) $\Rightarrow$ (2): suppose $X\ne\varnothing$ and there is a surjection $f:\mathbb N\to X$. Define $g:X\to\mathbb N$ by
$$g(a)=\min f^{-1}(\{a\}),$$
which exists by WOP. By construction $g$ is injective.

> [!note] Explanation
> "Plainly (1) $\Rightarrow$ (3)": a bijection $X\to\mathbb N$ has an inverse $\mathbb N\to X$, which is a surjection. If $X=\{x_1,\dots,x_m\}$ is finite and non-empty, $n\mapsto x_{\min(n,m)}$ is a surjection. In (3) $\Rightarrow$ (2), $f^{-1}(\{a\})$ is non-empty because $f$ is surjective; $g$ is injective because $f(g(a))=a$, so $g(a)=g(b)$ forces $a=b$.

### Corollary 3 — Subsets of countable sets

Any subset of a countable set is countable.

**Proof.** If $Y\subseteq X$ and $X$ is countable, take the injection $X\to\mathbb N$ (Theorem 2) restricted to $Y$.

We may thus view "countable" as saying that a set is "at most as big as $\mathbb N$".

### Theorem 4 — N × N is countable

$\mathbb N\times\mathbb N$ is countable.

**Proof 1.** Define $a_1=(1,1)$ and, inductively, given $a_{n-1}=(p,q)$,
$$a_n=\begin{cases}(p-1,\,q+1)&\text{if }p\ne1,\\(p+q,\,1)&\text{otherwise.}\end{cases}$$
This list includes every point $(x,y)\in\mathbb N\times\mathbb N$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,scale=0.8]
  \draw[->] (0.3,0.3) -- (5,0.3) node[right] {$p$};
  \draw[->] (0.3,0.3) -- (0.3,5) node[above] {$q$};
  \foreach \p in {1,...,4} {\foreach \q in {1,...,4} {\fill[blue] (\p,\q) circle (1.6pt);}}
  \draw[red,->,shorten <=2pt,shorten >=2pt] (1,1) -- (2,1);
  \draw[red,->,shorten <=2pt,shorten >=2pt] (2,1) -- (1,2);
  \draw[red,->,shorten <=2pt,shorten >=2pt] (1,2) -- (3,1);
  \draw[red,->,shorten <=2pt,shorten >=2pt] (3,1) -- (2,2);
  \draw[red,->,shorten <=2pt,shorten >=2pt] (2,2) -- (1,3);
  \draw[red,->,shorten <=2pt,shorten >=2pt] (1,3) -- (4,1);
  \draw[red,->,shorten <=2pt,shorten >=2pt] (4,1) -- (3,2);
  \draw[red,->,shorten <=2pt,shorten >=2pt] (3,2) -- (2,3);
  \draw[red,->,shorten <=2pt,shorten >=2pt] (2,3) -- (1,4);
  \node[below] at (1,0.3) {\small$1$}; \node[left] at (0.3,1) {\small$1$};
\end{tikzpicture}
\end{document}
```
*The list $a_1,a_2,\dots$ runs up each diagonal $p+q=\text{const}$ from bottom right to top left, then jumps to the start of the next diagonal.*

**Proof 2.** Define
$$f:\mathbb N\times\mathbb N\to\mathbb N,\qquad(x,y)\mapsto2^x3^y.$$
Then $f$ is injective by the [[Numbers and Sets - Chapter 1 Elementary Number Theory|Fundamental Theorem of Arithmetic]], so $\mathbb N\times\mathbb N$ is countable by Theorem 2.

> [!note] Explanation
> In Proof 1, the diagonal $p+q=k$ holds $k-1$ points, and the list visits them in turn: $(k-1,1),(k-2,2),\dots,(1,k-1)$. Then it moves to $(k,1)$, the first point of the next diagonal. So every $(x,y)$ appears, on diagonal $x+y$.

### Corollary 5 — Z × Z is countable

$\mathbb Z\times\mathbb Z$ is countable.

**Proof.** Since $\mathbb Z$ is countable, there is an injection $f:\mathbb Z\to\mathbb N$; since $\mathbb N\times\mathbb N$ is countable, there is an injection $g:\mathbb N\times\mathbb N\to\mathbb N$. Hence we have an injection
$$\mathbb Z\times\mathbb Z\xrightarrow{\ (f,f)\ }\mathbb N\times\mathbb N\xrightarrow{\ g\ }\mathbb N.$$

By induction, $\mathbb Z^k$ is countable for any $k\in\mathbb N$.

### Theorem 6 — Countable unions of countable sets

A countable union of countable sets is countable.

**Proof.** We may assume that our countable sets are indexed by $\mathbb N$, so given countable sets $A_1,A_2,\dots$, we wish to show $\bigcup_{n\in\mathbb N}A_n$ is countable. For each $i\in\mathbb N$, since $A_i$ is countable, we may list its elements as $a_1^{(i)},a_2^{(i)},\dots$ (the list might terminate). Define
$$f:\bigcup_{n\in\mathbb N}A_n\to\mathbb N,\qquad x\mapsto2^i3^j,$$
where $x=a_j^{(i)}$ for the least $i$ such that $x\in A_i$ (as $x$ could be in more than one of the $A_i$). This is an injection.

> [!note] Explanation
> A finite union is covered too, by taking the remaining $A_i$ to be empty. $f$ is injective because $2^i3^j$ determines $i$ and $j$ (Fundamental Theorem of Arithmetic), and $(i,j)$ determines $x=a_j^{(i)}$.

**Example.**
$$\mathbb Q=\bigcup_{n\in\mathbb N}\tfrac1n\mathbb Z=\bigcup_{n\in\mathbb N}\Big\{\frac mn:m\in\mathbb Z\Big\},$$
so $\mathbb Q$ is a countable union of countable sets, hence countable.

### Theorem 7 — Algebraic numbers are countable

The set $\mathbb A$ of [[Numbers and Sets - Chapter 2 The Reals|algebraic numbers]] is countable.

**Proof.** It suffices to show that the set of all (non-zero) polynomials with integer coefficients is countable: then $\mathbb A$ is a countable union of finite sets (the root sets of these polynomials), so by Theorem 6 it is countable.

In fact, it suffices to show that for each $d\in\mathbb N$ the set $P_d$ of all integer polynomials of degree $d$ is countable, again by Theorem 6. But the map $P_d\to\mathbb Z^{d+1}$,
$$p(x)=a_dx^d+a_{d-1}x^{d-1}+\dots+a_1x+a_0\ \longmapsto\ (a_d,\dots,a_0),$$
is an injection, so since $\mathbb Z^{d+1}$ is countable (Corollary 5), $P_d$ is also countable.

## 4.2 Uncountable sets

A set is **uncountable** if it is not countable. Do uncountable sets exist?

### Theorem 8 — R is uncountable

$\mathbb R$ is uncountable.

**Proof.** If $\mathbb R$ were countable, we would be able to list all the reals as $r_1,r_2,r_3,\dots$. Write each $r_n$ in [[Numbers and Sets - Chapter 2 The Reals#Definition — Decimal expansion|decimal form]] in some way:
$$\begin{aligned}
r_1&=n_1.d_{11}d_{12}d_{13}\cdots\\
r_2&=n_2.d_{21}d_{22}d_{23}\cdots\\
r_3&=n_3.d_{31}d_{32}d_{33}\cdots\\
&\ \,\vdots
\end{aligned}$$
Define $r=0.d_1d_2d_3\cdots$ by
$$d_n=\begin{cases}1&\text{if }d_{nn}\ne1,\\2&\text{if }d_{nn}=1.\end{cases}$$
This $r$ has only one decimal expansion, and is not on the list, because for all $n\in\mathbb N$, $r\ne r_n$. This contradicts the assumption that $\mathbb R$ is countable.

This is known as a **diagonal argument**. Note that it in fact shows that $(0,1)$ is uncountable.

> [!note] Explanation
> $r$ differs from $r_n$ in the $n$th decimal place. That alone would not be enough if $r$ had a second expansion (like $0.1999\ldots=0.2$), but [[Numbers and Sets - Chapter 2 The Reals#Non-uniqueness of decimal expansions|non-unique expansions]] end in repeated $0$s or $9$s, and $r$ uses only the digits $1$ and $2$. Since $r\in(0,1)$, the same argument rules out any list of $(0,1)$.

### Corollary 9 — Transcendental numbers

There are uncountably many [[Numbers and Sets - Chapter 2 The Reals#Definition — Algebraic and transcendental numbers|transcendental numbers]].

**Proof.** If $\mathbb R\setminus\mathbb A$ were countable, then since $\mathbb A$ is countable by [[#Theorem 7 — Algebraic numbers are countable|Theorem 7]], $\mathbb R=(\mathbb R\setminus\mathbb A)\cup\mathbb A$ would be countable (Theorem 6), a contradiction.

### Theorem 10 — P(N) is uncountable

The power set $\mathcal P(\mathbb N)$ is uncountable.

**Proof 1.** If $\mathcal P(\mathbb N)$ were countable, we could list it as $S_1,S_2,S_3,\dots$. Let
$$S=\{n\in\mathbb N:n\notin S_n\}.$$
Then $S$ is not on our list, since for all $n\in\mathbb N$, $S\ne S_n$ ($S$ and $S_n$ differ in the element $n$). Hence $\mathcal P(\mathbb N)$ is uncountable. Note that this again is a diagonal argument.

**Proof 2.** There is an injection from $(0,1)$ into $\mathcal P(\mathbb N)$: write $x\in(0,1)$ in binary as $0.x_1x_2x_3\cdots$ with $x_i\in\{0,1\}$ (not ending in an infinite string of $1$s), and set
$$f(x)=\{n\in\mathbb N:x_n=1\}.$$
E.g. $0.11101000\cdots\mapsto\{1,2,3,5\}$. This is an injection.

> [!note] Explanation
> Proof 2 finishes like this: if $\mathcal P(\mathbb N)$ were countable, then by Theorem 2 it would inject into $\mathbb N$, and composing with $f$ would give an injection $(0,1)\to\mathbb N$, so $(0,1)$ would be countable, contradicting Theorem 8. Forbidding endless $1$s makes the binary expansion unique, so $f$ is well defined, and different $x$ give different digit sets.

### Theorem 11 — No bijection between X and P(X)

For any set $X$, there is no bijection between $X$ and its power set $\mathcal P(X)$.

**Proof.** Given any $f:X\to\mathcal P(X)$, we show that it is not a surjection. Indeed, let
$$S=\{x\in X:x\notin f(x)\}.$$
Then $S$ does not belong to the image of $f$, since for all $x\in X$, $S$ and $f(x)$ differ in the element $x$. Thus $S\ne f(x)$ for every $x\in X$.

**Remarks.**
1. This is reminiscent of [[Numbers and Sets - Chapter 3 Sets, Functions and Relations#Russell's paradox|Russell's paradox]].
2. In fact it gives another proof that there is no universal set. For suppose we had such a universal set $V$. Then we would have $\mathcal P(V)\subseteq V$, in which case there would be a surjection from $V$ to $\mathcal P(V)$.

> [!note] Explanation
> The surjection in Remark 2: send $x\in V$ to $x$ itself if $x\in\mathcal P(V)$ (i.e. $x$ is a subset of $V$), and to $\varnothing$ otherwise. Every element of $\mathcal P(V)$ is hit, which contradicts the proof of Theorem 11.

**Example.** Let $\{A_i:i\in I\}$ be a family of open, pairwise disjoint intervals of $\mathbb R$. Must the family $I$ be countable? In fact, $\{A_i:i\in I\}$ is countable.

**Proof 1.** Each interval $A_i$ contains a rational, and $\mathbb Q$ is countable. So, since the intervals are disjoint, we have an injection from $I$ into $\mathbb Q$. Hence $\{A_i:i\in I\}$ is countable.

**Proof 2.** The set $\{i\in I:A_i\text{ has length}\ge1\}$ is countable, as it injects into $\mathbb Z$. Similarly, the set $\{i\in I:A_i\text{ has length}\ge\frac12\}$ is countable, as it injects into $\frac12\mathbb Z$. More generally, for each $n\in\mathbb N$, $\{i\in I:A_i\text{ has length}\ge\frac1n\}$ is countable. Thus $\{A_i:i\in I\}$ is a countable union of countable sets, so it is countable.

> [!note] Explanation
> One injection for Proof 2: send $A_i=(a_i,b_i)$ to the integer $\lfloor a_i\rfloor$. Two disjoint intervals of length $\ge1$ have left endpoints at least $1$ apart, so their values differ. Likewise $\lfloor na_i\rfloor/n\in\frac1n\mathbb Z$ works for length $\ge\frac1n$. Every interval has length $\ge\frac1n$ for some $n$, so the union over $n$ is the whole family. (Nondegenerate intervals are assumed, i.e. $a_i<b_i$.)

## 4.3 Comparing sizes

### Summary — proving (un)countability

To show that a set $X$ is countable:
1. list its elements;
2. inject it into $\mathbb N$;
3. use "a countable union of countable sets is countable";
4. if it is "in / near" $\mathbb R$, consider $\mathbb Q$.

To show that $X$ is not countable:
1. run a diagonal argument on $X$;
2. inject your favourite uncountable set into $X$.

Intuitively, we think of "$A$ bijects with $B$" as saying that "$A$ and $B$ are of the same size", "$A$ injects into $B$" as saying that "$A$ is at most as big as $B$", and "$A$ surjects onto $B$" as saying that "$A$ is at least as big as $B$" (for $B\ne\varnothing$). For these interpretations to make sense, we need that if "$A$ is at most as big as $B$", then "$B$ is at least as big as $A$", and conversely.

### Lemma 12 — Injections and surjections

Given non-empty sets $A$ and $B$, there is an injection $f:A\to B$ if and only if there is a surjection $g:B\to A$.

**Proof.** Suppose $f:A\to B$ is injective. Fix $a_0\in A$. Define $g:B\to A$ by
$$b\longmapsto\begin{cases}\text{the unique }a\in A\text{ with }f(a)=b,&\text{if it exists},\\a_0&\text{otherwise.}\end{cases}$$
Then $g$ is surjective.

Conversely, suppose $g:B\to A$ is surjective. Let $f:A\to B$ send $a\mapsto$ some $b\in B$ with $g(b)=a$. Then $f$ is injective.

> [!note] Explanation
> This is [[Numbers and Sets - Chapter 3 Sets, Functions and Relations#Theorem — Left and right inverses|left and right inverses]] again: the $g$ built from $f$ satisfies $g\circ f=\mathrm{id}_A$, and the $f$ built from $g$ satisfies $g\circ f=\mathrm{id}_A$. In both directions $f$ is injective and $g$ is surjective.

We also need that if "$A$ is at most as big as $B$" and "$B$ is at most as big as $A$", then "$A$ and $B$ have the same size".

### Theorem 13 — Schröder–Bernstein theorem

If $f:A\to B$ and $g:B\to A$ are injections, then there is a bijection $h:A\to B$.

**Proof.** For $a\in A$, write $g^{-1}(a)$ for the $b\in B$ (if it exists) such that $g(b)=a$. Similarly, for $b\in B$, write $f^{-1}(b)$ for the $a\in A$ (if it exists) such that $f(a)=b$. We call
$$g^{-1}(a),\quad f^{-1}(g^{-1}(a)),\quad g^{-1}(f^{-1}(g^{-1}(a))),\quad\dots$$
the **ancestor sequence** of $a\in A$ (it might terminate). Similarly, define the ancestor sequence of $b\in B$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex]
  \draw[blue] (0,0) ellipse (0.8 and 1.3); \draw[blue] (4.4,0) ellipse (0.8 and 1.3);
  \node[blue] at (0,-1.6) {$A$}; \node[blue] at (4.4,-1.6) {$B$};
  \fill[red] (0.1,-0.6) circle (1.4pt) node[below left] {\small$a$};
  \fill[red] (4.2,-0.2) circle (1.4pt) node[right] {\small$g^{-1}(a)$};
  \fill[red] (0.2,0.4) circle (1.4pt) node[left] {\small$f^{-1}(g^{-1}(a))$};
  \fill[red] (4.3,0.7) circle (1.4pt) node[right] {\small$g^{-1}(f^{-1}(g^{-1}(a)))$};
  \draw[->,gray] (4.2,-0.2) -- (0.18,-0.58) node[pos=0.5,below] {\scriptsize$g$};
  \draw[->,gray] (0.2,0.4) -- (4.12,-0.18) node[pos=0.55,above] {\scriptsize$f$};
  \draw[->,gray] (4.3,0.7) -- (0.28,0.42) node[pos=0.5,above] {\scriptsize$g$};
\end{tikzpicture}
\end{document}
```
*Tracing back the ancestors of $a$: alternately undo $g$ and $f$, as long as a preimage exists.*

Let
- $A_0=\{a\in A:\text{the ancestor sequence of }a\text{ stops at an even time, i.e. the last point is in }A\}$;
- $A_1=\{a\in A:\text{the ancestor sequence of }a\text{ stops at an odd time, i.e. the last point is in }B\}$;
- $A_\infty=\{a\in A:\text{the ancestor sequence of }a\text{ does not stop}\}$.

Similarly, define $B_0$, $B_1$, $B_\infty$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex]
  \draw[blue] (0,0) ellipse (0.9 and 1.4); \draw[blue] (4,0) ellipse (0.9 and 1.4);
  \draw[blue] (-0.82,0.55) -- (0.82,0.55); \draw[blue] (-0.82,-0.55) -- (0.82,-0.55);
  \draw[blue] (3.18,0.55) -- (4.82,0.55); \draw[blue] (3.18,-0.55) -- (4.82,-0.55);
  \node at (0,0.95) {$A_0$}; \node at (0,0) {$A_1$}; \node at (0,-0.95) {$A_\infty$};
  \node at (4,0.95) {$B_0$}; \node at (4,0) {$B_1$}; \node at (4,-0.95) {$B_\infty$};
  \draw[red,->] (0.45,0.95) -- node[pos=0.25,above] {\small$f$} (3.6,0.05);
  \draw[red,->] (3.55,0.95) -- node[pos=0.25,above] {\small$g$} (0.4,0.05);
  \draw[red,<->] (0.55,-0.95) -- node[below] {\small$f,\ g$} (3.45,-0.95);
\end{tikzpicture}
\end{document}
```
*The pieces are matched up: $f$ takes $A_0$ onto $B_1$, $g$ takes $B_0$ onto $A_1$, and $f$ (or $g$) matches $A_\infty$ with $B_\infty$.*

Note that $f$ bijects $A_0$ with $B_1$ (observing that every $b\in B_1$ has at least one ancestor, so it is equal to $f(a)$ for some $a\in A_0$), and similarly $g$ bijects $B_0$ with $A_1$, and $f$ (or $g$) bijects $A_\infty$ with $B_\infty$. Then the function
$$h:A\to B,\qquad a\longmapsto\begin{cases}f(a)&\text{if }a\in A_0,\\g^{-1}(a)&\text{if }a\in A_1,\\f(a)&\text{if }a\in A_\infty\end{cases}$$
is a bijection.

> [!note] Explanation
> The ancestor sequence of $f(a)$ is $a$ followed by the ancestors of $a$. So it stops at the same last point and has one more step: $f$ sends $A_0\to B_1$ and $A_\infty\to B_\infty$. Conversely, every $b$ in $B_1$ or $B_\infty$ has a first ancestor $f^{-1}(b)$, which lies in $A_0$ or $A_\infty$. So $f$ is onto these pieces, and it is injective anyway. For $a\in A_1$, the sequence is at least one step long, so $g^{-1}(a)$ exists and lies in $B_0$, and $g$ undoes it. The three pieces of $A$ and of $B$ partition the sets, so $h$ is a bijection.

**Example.** Is there a bijection from $[0,1]$ to $[0,1]\cup[2,3]$? We have an injection
$$f:[0,1]\to[0,1]\cup[2,3],\qquad x\mapsto x,$$
and an injection
$$g:[0,1]\cup[2,3]\to[0,1],\qquad x\mapsto\frac x3,$$
so by Schröder–Bernstein there is a bijection between $[0,1]$ and $[0,1]\cup[2,3]$.

**Remarks.**
1. It would be nice to be able to say that for any two sets $A$ and $B$, either $A$ injects into $B$ or $B$ injects into $A$. This is true but harder to prove (see Part II).
2. **Continuum hypothesis:** any subset of $\mathbb R$ is either finite, countably infinite, or in bijection with $\mathbb R$, i.e. there does not exist a set whose size lies strictly between $\mathbb N$ and $\mathbb R$.
