---
title: Differential Equations - Chapter 6 Multivariate Functions Applications
course: Part IA Differential Equations
material_type: lecture notes
chapter: 6
source_file: Ch.6 Multivariate Functions Application.pdf
drive_file_id: 19RlohvUsewtUnZL3-iyPLwzOtwX2UmAi
source_url: https://drive.google.com/file/d/19RlohvUsewtUnZL3-iyPLwzOtwX2UmAi/view
source_pages: 23
lecturer_notes: typeset Topic V (LN)
tags: [lecture, differential-equations]
---

# Differential Equations — Chapter 6: Multivariate Functions — Applications

> [!abstract] Overview
> For $f(x,y)$, the gradient $\nabla f=(f_x,f_y)$ gives the change of $f$ along any displacement, $df=d\mathbf s\cdot\nabla f$. The directional derivative is $\hat{\mathbf s}\cdot\nabla f$. $\nabla f$ points the way $f$ increases fastest, its length is that fastest rate, and it is perpendicular to the contours. Stationary points are where $\nabla f=\mathbf 0$: local maxima, local minima and saddle points, told apart by their contours. To classify them, expand $f$ by Taylor's theorem; the second-order term is a quadratic form in the Hessian matrix $H$. Positive definite $H$ (all eigenvalues positive, or all leading minors positive by Sylvester's criterion) gives a minimum, negative definite a maximum, mixed signs a saddle, and zero eigenvalues need higher-order terms. Finally, systems of linear ODEs $\dot{\mathbf Y}=M\mathbf Y+\mathbf F$ are solved with the eigenvectors of $M$, and the eigenvalues determine the phase portrait near the fixed point (saddle, node, spiral, centre). Nonlinear systems are linearised about their fixed points. Last, partial differential equations: first-order wave equations are solved along characteristics, the second-order wave equation has general solution $f(x+ct)+g(x-ct)$, and the diffusion equation has similarity solutions built from the error function.
> Prerequisite: [[Differential Equations - Chapter 3 Partial Differentiation]] (partial derivatives, chain rule).
> Page numbers refer to the handwritten notes; "LN" pages (topic.page) refer to the lecturer's typeset notes, which were used to complete this note.

## Results index

| Result | Statement in brief | Page |
| --- | --- | --- |
| [[#Gradient]] | $df=d\mathbf s\cdot\nabla f$, $\nabla f=(f_x,f_y)$ | 1 |
| [[#Definition — Directional derivative]] | $\frac{df}{ds}=\hat{\mathbf s}\cdot\nabla f=\cos\theta\,\lvert\nabla f\rvert$ | 2 |
| [[#Properties of the gradient]] | steepest ascent; $\lvert\nabla f\rvert=\max\frac{df}{ds}$; $\nabla f\perp$ contours | 2 |
| [[#Definition — Stationary point]] | $\nabla f=\mathbf 0$ | 2 |
| [[#Types of stationary points]] | maximum, minimum (elliptical contours), saddle (hyperbolic) | 3–4 |
| [[#Taylor series for multivariate functions]] | $f(\mathbf x_0+\delta\mathbf x)\approx f(\mathbf x_0)+\delta\mathbf x\cdot\nabla f+\frac12\delta\mathbf x^{\mathsf T}H\delta\mathbf x$ | 4–5 |
| [[#Definition — Hessian matrix]] | $H=\nabla\nabla f=\begin{pmatrix}f_{xx}&f_{xy}\\f_{yx}&f_{yy}\end{pmatrix}$, symmetric | 5 |
| [[#Definition — Positive and negative definite]] | $\mathbf x^{\mathsf T}H\mathbf x>0$ (min) / $<0$ (max) for $\mathbf x\ne\mathbf 0$ | 5–6 |
| [[#Definiteness and eigenvalues]] | all $\lambda_i>0$ min, all $<0$ max, mixed saddle, a zero needs higher terms | 6–7 |
| [[#Definition — Signature of H]] | signs of the leading principal minors $\lvert H_1\rvert,\dots,\lvert H_N\rvert$ | 7 |
| [[#Sylvester's criterion]] | $+,+,\dots$ positive definite; $-,+,-,\dots$ negative definite | 7 |
| [[#Contours near a stationary point]] | $\lambda_1\xi^2+\lambda_2\eta^2=$ const: elliptical or hyperbolic; worked example | 8–9 |
| [[#4. Systems of linear ODEs]] | $\dot{\mathbf Y}=M\mathbf Y+\mathbf F$; reduce to one 2nd-order ODE, or the reverse | 10–11 |
| [[#4.1 Matrix methods]] | $\mathbf Y_c=\mathbf ve^{\lambda t}$ with $M\mathbf v=\lambda\mathbf v$; worked example | 11–13 |
| [[#Definition — Phase space and phase portrait]] | trajectories of $\dot{\mathbf Y}=M\mathbf Y$ | 13 |
| [[#Classification of the fixed point]] | saddle, unstable/stable node; spirals and centre for complex eigenvalues | 13–15 |
| [[#Definition — Equilibrium point]] | $f(x_0,y_0)=0=g(x_0,y_0)$ | 16 |
| [[#Linearisation about a fixed point]] | $(\dot\xi,\dot\eta)^{\mathsf T}=M(\xi,\eta)^{\mathsf T}$, $M$ the Jacobian; predator–prey example | 16–19 |
| [[#Method of characteristics]] | $\psi_t-c\psi_x=0$: $\psi$ constant along $x=x_0-ct$, $\psi=f(x+ct)$; unforced and forced examples | 19–21 |
| [[#6.2 Second-order wave equation]] | $\psi_{tt}-c^2\psi_{xx}=0$ factorises; waves on a string | 21 |
| [[#General solution of the wave equation]] | $\psi=f(x+ct)+g(x-ct)$ via $\xi=x+ct$, $\eta=x-ct$; released-bump example | 22–23 |
| [[#6.3 The diffusion equation]] | $T_t=\kappa T_{xx}$; similarity solution $1-\operatorname{erf}\big(x/2\sqrt{\kappa t}\big)$ | LN V.30–32 |

**Outline of the chapter:** directional derivatives; stationary points; coupled systems of first-order ODEs; partial differential equations.

## 1. Directional derivative

### Gradient

Consider $f(x,y)$ and a vector displacement $d\mathbf s=(dx,dy)$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex]
  \draw[->] (-0.2,0) -- (4.6,0) node[right] {$x$};
  \draw[->] (0,-0.2) -- (0,2.8) node[above] {$y$};
  \draw[rotate around={-15:(2.3,1.4)}] (2.3,1.4) ellipse (1.8 and 1.0);
  \draw[rotate around={-15:(2.3,1.4)}] (2.3,1.4) ellipse (1.1 and 0.6);
  \draw[rotate around={-15:(2.3,1.4)}] (2.3,1.4) ellipse (0.4 and 0.25);
  \draw[blue,<-] (3.7,2.05) -- (4.2,2.5) node[above right] {\small$f$ const.};
  \draw[red,->,thick] (1.9,0.95) -- (2.15,1.25) node[left=1pt,pos=0.4] {\small$d\mathbf{s}$};
\end{tikzpicture}
\end{document}
```
*Contours of $f$ (curves on which $f$ is constant) and a small displacement $d\mathbf s$.*

The infinitesimal change in $f$ along $d\mathbf s$ is, by the [[Differential Equations - Chapter 3 Partial Differentiation#Theorem — Chain rule for partial derivatives|multivariate chain rule]],
$$df=\frac{\partial f}{\partial x}dx+\frac{\partial f}{\partial y}dy=(dx,dy)\cdot\Big(\frac{\partial f}{\partial x},\frac{\partial f}{\partial y}\Big)=d\mathbf s\cdot\nabla f,$$
where
$$\nabla f=\Big(\frac{\partial f}{\partial x},\frac{\partial f}{\partial y}\Big)\qquad(\text{in Cartesian coordinates})$$
is the **gradient** of $f$, sometimes written $\operatorname{grad}(f)$. If we write $d\mathbf s=ds\,\hat{\mathbf s}$ with $\hat{\mathbf s}$ a unit vector, then
$$df=ds\,(\hat{\mathbf s}\cdot\nabla f).$$

### Definition — Directional derivative

The **directional derivative** of $f$ in the direction of $\hat{\mathbf s}$ is
$$\frac{df}{ds}=\hat{\mathbf s}\cdot\nabla f=\cos\theta\,|\nabla f|,$$
the rate of change of $f$ in the direction $\hat{\mathbf s}$; here $\theta$ is the angle between $\hat{\mathbf s}$ and $\nabla f$. (One can define the gradient vector $\nabla f$ geometrically as the vector such that $\frac{df}{ds}=\hat{\mathbf s}\cdot\nabla f$ for all $\hat{\mathbf s}$.)

### Properties of the gradient

1. The **direction** of $\nabla f$ is that in which $f$ **increases** most rapidly.
2. The **magnitude** of $\nabla f$ is the maximum rate of change of $f$: $|\nabla f|=\max_{\theta}\Big(\dfrac{df}{ds}\Big)$.
3. If $\hat{\mathbf s}$ is parallel to the **contours of $f$** (curves of constant $f$), then
$$0=\frac{df}{ds}=\hat{\mathbf s}\cdot\nabla f.$$
Therefore $\nabla f$ is perpendicular to the contours of $f$.

> [!note] Explanation
> Properties 1 and 2 come from $\frac{df}{ds}=\cos\theta\,|\nabla f|$: as the direction $\hat{\mathbf s}$ varies, this is largest when $\cos\theta=1$, i.e. when $\hat{\mathbf s}$ points along $\nabla f$, and then it equals $|\nabla f|$.

## 2. Stationary points

There is always at least one direction in which $\frac{df}{ds}=0$, namely parallel to the contours of $f$.

### Definition — Stationary point

A **stationary point** is a point where $\frac{df}{ds}=0$ for all $\hat{\mathbf s}$. Since $\frac{df}{ds}=\hat{\mathbf s}\cdot\nabla f$, this means
$$\nabla f=\mathbf 0\qquad\text{at stationary points.}$$

### Types of stationary points

- **Local maximum:** contours are usually locally elliptical around the maximum.
- **Local minimum:** again, contours are usually elliptical around a minimum.
- **Saddle point** (not a local extremum): contours are usually locally hyperbolic. Contours cross at (and only at) saddle points.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex]
  % maximum
  \foreach \r in {0.3,0.6,0.9} {\draw[blue] (0,0) circle (\r);}
  \fill[red] (0,0) circle (1.2pt);
  \foreach \a in {45,135,225,315} {\draw[red,->] (\a:0.95) -- (\a:0.65);}
  \node at (0,-1.3) {\small local maximum};
  % minimum
  \begin{scope}[xshift=3cm]
  \foreach \r in {0.3,0.6,0.9} {\draw[blue] (0,0) circle (\r);}
  \fill[red] (0,0) circle (1.2pt);
  \foreach \a in {45,135,225,315} {\draw[red,->] (\a:0.6) -- (\a:0.9);}
  \node at (0,-1.3) {\small local minimum};
  \end{scope}
  % saddle
  \begin{scope}[xshift=6cm]
  \draw[blue] (-0.9,-0.9) -- (0.9,0.9); \draw[blue] (-0.9,0.9) -- (0.9,-0.9);
  \foreach \c in {0.35,0.6} {
    \draw[blue,domain=-1.1:1.1,samples=40] plot ({\c*sinh(\x)},{\c*cosh(\x)});
    \draw[blue,domain=-1.1:1.1,samples=40] plot ({\c*sinh(\x)},{-\c*cosh(\x)});
    \draw[blue,domain=-1.1:1.1,samples=40] plot ({\c*cosh(\x)},{\c*sinh(\x)});
    \draw[blue,domain=-1.1:1.1,samples=40] plot ({-\c*cosh(\x)},{\c*sinh(\x)});
  }
  \fill[red] (0,0) circle (1.2pt);
  \draw[red,->] (0,0.12) -- (0,0.3); \draw[red,->] (0,-0.12) -- (0,-0.3);
  \draw[red,->] (-0.32,0) -- (-0.14,0); \draw[red,->] (0.32,0) -- (0.14,0);
  \node at (0,-1.3) {\small saddle point};
  \end{scope}
\end{tikzpicture}
\end{document}
```
*Contours (blue) and $\nabla f$ (red) near each type of stationary point. At a maximum $\nabla f$ points inwards, at a minimum outwards; at a saddle $f$ increases away from the point in one pair of directions and decreases in the other, and two contours cross there.*

## 3. Classification of stationary points

How does $f$ change in the vicinity of a stationary point?

### Taylor series for multivariate functions

Consider how $f(x,y)$ varies along the line $\mathbf x(s)=\mathbf x_0+s\hat{\mathbf s}$ (we will think of $s$ as small).

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex]
  \draw[->] (-0.2,0) -- (4.6,0); \draw[->] (0,-0.2) -- (0,2.8);
  \draw (2.3,1.3) ellipse (1.9 and 1.1); \draw (2.3,1.3) ellipse (1.1 and 0.65); \draw (2.3,1.3) ellipse (0.45 and 0.3);
  \fill[blue] (2.6,0.2) circle (1.3pt) node[below right] {\small$\mathbf{x}_0$};
  \draw[blue,->] (2.6,0.2) -- (3.8,2.7) node[right] {\small$s\hat{\mathbf{s}}$};
\end{tikzpicture}
\end{document}
```
*The line through $\mathbf x_0$ in direction $\hat{\mathbf s}$; along it, $f$ is a function of the single variable $s$.*

Along the line, $f(x(s),y(s))$ is a function of $s$, so use the usual [[Taylor Series and Taylor's Theorem|Taylor series]]:
$$\begin{aligned}
f(\mathbf x_0+s\hat{\mathbf s})&=f(\mathbf x_0)+s\frac{df}{ds}\Big|_{\mathbf x_0}+\frac12s^2\frac{d^2f}{ds^2}\Big|_{\mathbf x_0}+\cdots\\
&=f(\mathbf x_0)+\underbrace{s\,\hat{\mathbf s}\cdot\nabla f\big|_{\mathbf x_0}}_{①}+\underbrace{\tfrac12s^2(\hat{\mathbf s}\cdot\nabla)(\hat{\mathbf s}\cdot\nabla f)\big|_{\mathbf x_0}}_{②}+\cdots
\end{aligned}$$

① With $\delta\mathbf x=(\delta x,\delta y)=s\hat{\mathbf s}$, i.e. $\delta x=x(s)-x_0$, $\delta y=y(s)-y_0$:
$$s\,\hat{\mathbf s}\cdot\nabla f=\delta x\frac{\partial f}{\partial x}+\delta y\frac{\partial f}{\partial y}.$$

② Writing $\hat{\mathbf s}=(\hat s_x,\hat s_y)$,
$$\begin{aligned}
s^2(\hat{\mathbf s}\cdot\nabla)(\hat{\mathbf s}\cdot\nabla f)&=s^2\Big(\hat s_x\frac{\partial}{\partial x}+\hat s_y\frac{\partial}{\partial y}\Big)\Big(\hat s_x\frac{\partial f}{\partial x}+\hat s_y\frac{\partial f}{\partial y}\Big)\\
&=(\delta x)^2\frac{\partial^2f}{\partial x^2}+(\delta y)^2\frac{\partial^2f}{\partial y^2}+\underbrace{(\delta x)(\delta y)\frac{\partial^2f}{\partial x\partial y}+(\delta y)(\delta x)\frac{\partial^2f}{\partial y\partial x}}_{\text{equal}}\\
&=(\delta x,\delta y)\begin{pmatrix}f_{xx}&f_{xy}\\f_{yx}&f_{yy}\end{pmatrix}\begin{pmatrix}\delta x\\\delta y\end{pmatrix}.
\end{aligned}$$

> [!note] Explanation
> The two mixed terms are equal by [[Differential Equations - Chapter 3 Partial Differentiation#Theorem — Schwarz's theorem|Schwarz's theorem]], which is why they combine into $2\,\delta x\,\delta y\,f_{xy}$ below.

### Definition — Hessian matrix

The **Hessian matrix** of $f$ is
$$H=\nabla\nabla f=\begin{pmatrix}f_{xx}&f_{xy}\\f_{yx}&f_{yy}\end{pmatrix},$$
which is symmetric since $f_{xy}=f_{yx}$.

**Multivariate Taylor series.**
$$\begin{aligned}
f(x_0+\delta x,\,y_0+\delta y)={}&f(x_0,y_0)+\Big(\delta x\frac{\partial f}{\partial x}+\delta y\frac{\partial f}{\partial y}\Big)\Big|_{(x_0,y_0)}\\
&+\frac12\Big[(\delta x)^2\frac{\partial^2f}{\partial x^2}+2\,\delta x\,\delta y\frac{\partial^2f}{\partial x\partial y}+(\delta y)^2\frac{\partial^2f}{\partial y^2}\Big]\Big|_{(x_0,y_0)}+\cdots
\end{aligned}$$
In coordinate-independent form,
$$f(\mathbf x_0+\delta\mathbf x)=f(\mathbf x_0)+\delta\mathbf x\cdot(\nabla f)\big|_{\mathbf x_0}+\tfrac12\,\delta\mathbf x^{\mathsf T}H\big|_{\mathbf x_0}\delta\mathbf x+\cdots$$

## 3.2 Classification of stationary points

Suppose $\mathbf x_0$ is a stationary point ($\nabla f|_{\mathbf x_0}=\mathbf 0$). Around $\mathbf x_0$,
$$f(\mathbf x)\approx f(\mathbf x_0)+\tfrac12\,\delta\mathbf x^{\mathsf T}H\,\delta\mathbf x,\qquad\delta\mathbf x=\mathbf x-\mathbf x_0.$$

### Definition — Positive and negative definite

A (real) symmetric matrix $H$ is **positive definite** if
$$\mathbf x^{\mathsf T}H\mathbf x>0\quad\text{for all real }\mathbf x\ne\mathbf 0.$$
It is **negative definite** if $\mathbf x^{\mathsf T}H\mathbf x<0$ for all real $\mathbf x\ne\mathbf 0$. Otherwise it is **indefinite**.

- $H$ positive definite at $\mathbf x_0$ $\Rightarrow$ local minimum ($f(\mathbf x)>f(\mathbf x_0)$ close to $\mathbf x_0$).
- $H$ negative definite at $\mathbf x_0$ $\Rightarrow$ local maximum.
- $H$ indefinite $\Rightarrow$ may be a maximum, a minimum or a saddle.

> [!note] Explanation
> "Indefinite" here means everything else, including the cases where some $\mathbf x\ne\mathbf 0$ has $\mathbf x^{\mathsf T}H\mathbf x=0$. If $H$ takes both signs, the point is a saddle. Only when $H$ is singular can it still be a maximum or a minimum; the eigenvalue test below makes this precise.

### Definiteness and eigenvalues

$H$ is a real symmetric matrix, so it can be diagonalised by an orthogonal transformation. This corresponds to using coordinates along the principal axes (the eigenvectors). In $N$ dimensions, with real eigenvalues $\lambda_1,\dots,\lambda_N$,
$$\delta\mathbf x^{\mathsf T}H\,\delta\mathbf x=(\delta x_1,\delta x_2,\dots,\delta x_N)\begin{pmatrix}\lambda_1&&&0\\&\lambda_2&&\\&&\ddots&\\0&&&\lambda_N\end{pmatrix}\begin{pmatrix}\delta x_1\\\delta x_2\\\vdots\\\delta x_N\end{pmatrix}=\lambda_1(\delta x_1)^2+\lambda_2(\delta x_2)^2+\dots+\lambda_N(\delta x_N)^2.$$
- $H$ positive definite $\iff$ all $\lambda_i>0$ (minimum).
- $H$ negative definite $\iff$ all $\lambda_i<0$ (maximum).
- If there are eigenvalues of both signs $\Rightarrow$ saddle point (in particular, all eigenvalues non-zero but of mixed signs).
- If some eigenvalues are zero and all the others have the same sign, we need higher terms in the Taylor series to classify the stationary point.

> [!note] Explanation
> In these coordinates $\delta x_i$ means the component along the $i$th eigenvector. One positive and one negative eigenvalue already give a direction in which $f$ rises and one in which it falls, so a zero eigenvalue elsewhere does not matter: e.g. $x^2-y^2+z^4$ has $H=\operatorname{diag}(2,-2,0)$ at the origin and is a saddle there. The real eigenvalues and the orthogonal diagonalisation come from the [[Vectors and Matrices - Chapter 4 Eigenvalues and Eigenvectors#Theorem 4.6.1 — Eigenvalues of Hermitian matrices|theorem on Hermitian and symmetric matrices]].

**Example.** $f(x,y)=x^2+y^4$ has a (global) minimum at $(x,y)=(0,0)$. Here $\nabla f=(2x,4y^3)$ and
$$H=\begin{pmatrix}2&0\\0&12y^2\end{pmatrix}=\begin{pmatrix}2&0\\0&0\end{pmatrix}\ \text{at }(0,0)\ \Rightarrow\ \lambda_1=2,\ \lambda_2=0.$$
So the Hessian alone cannot classify this minimum.

### Definition — Signature of H

The signature gives an alternative method, without having to find the eigenvalues. The **signature** of $H$ is the pattern of signs of the ordered determinants of the leading principal minors of $H$. E.g. for $f(x_1,x_2,\dots,x_N)$:
$$\underbrace{\big|f_{x_1x_1}\big|}_{|H_1|},\qquad\underbrace{\begin{vmatrix}f_{x_1x_1}&f_{x_1x_2}\\f_{x_2x_1}&f_{x_2x_2}\end{vmatrix}}_{|H_2|},\qquad\dots,\qquad\underbrace{\begin{vmatrix}f_{x_1x_1}&\cdots&f_{x_1x_N}\\\vdots&&\vdots\\f_{x_Nx_1}&\cdots&f_{x_Nx_N}\end{vmatrix}}_{|H_N|=|H|}.$$

### Sylvester's criterion

- $H$ is positive definite $\iff$ the signature is $+,+,+,\dots,+$.
- $H$ is negative definite $\iff$ the signature is $-,+,-,+,\dots$ (N.B. the order).

> [!note] Explanation
> For negative definite $H$, a leading minor with an odd number of rows has negative determinant: it is itself negative definite, so its eigenvalues are all negative, and an odd number of negative factors gives a negative product. With an even number of rows the determinant is positive.

**Proof of the converse (non-examinable)** *(LN V.10)*. Suppose $|H_1|,\dots,|H_n|>0$. $H_1=(h_{11})$ with $h_{11}>0$ is positive definite. Suppose $H_k$ is positive definite and $|H_{k+1}|>0$. Then $H_{k+1}$ has either no negative eigenvalues or an even number ($\ge2$) of them. In the latter case take orthogonal eigenvectors $\mathbf u,\mathbf v$ with negative eigenvalues and put $\mathbf w=v_{k+1}\mathbf u-u_{k+1}\mathbf v$, which has no $(k+1)$th component. Then
$$\mathbf wH_{k+1}\mathbf w^{\mathsf T}=v_{k+1}^2\,\mathbf uH_{k+1}\mathbf u^{\mathsf T}+u_{k+1}^2\,\mathbf vH_{k+1}\mathbf v^{\mathsf T}<0,$$
but this quadratic form only involves $H_k$, which is positive definite: a contradiction. So $H_{k+1}$ is positive definite, and by induction so is $H=H_n$. For the negative case, apply this to $-H$, whose signature is $+,+,\dots,+$ (multiplying a $k\times k$ matrix by $-1$ multiplies its determinant by $(-1)^k$).

## 3.3 Contours near stationary points

### Contours near a stationary point

Suppose $f(x,y)$ has a stationary point at $\mathbf x_0=(x_0,y_0)$. Use coordinates aligned with the principal axes of $H(\mathbf x_0)$:
$$H(\mathbf x_0)=\begin{pmatrix}\lambda_1&0\\0&\lambda_2\end{pmatrix}\qquad(\text{assume the eigenvalues are non-zero}),$$
and write $\mathbf x=\mathbf x_0+(\xi,\eta)$ around $\mathbf x_0$. Then
$$f(\mathbf x)\approx f(\mathbf x_0)+\tfrac12(\lambda_1\xi^2+\lambda_2\eta^2),$$
so the contours close to $\mathbf x_0$ are $\lambda_1\xi^2+\lambda_2\eta^2=\text{const}$.
- Maximum or minimum: $\lambda_1,\lambda_2$ of the same sign $\Rightarrow$ elliptical contours.
- Saddle: $\lambda_1,\lambda_2$ of opposite sign $\Rightarrow$ hyperbolic contours.

**Example.** Find and classify the stationary points of
$$f(x,y)=4x^3-12xy+y^2+10y+6.$$
We have $f_x=12x^2-12y$ and $f_y=-12x+2y+10$. Stationary points: $f_x=0$ gives $y=x^2$, and then $f_y=0$ gives
$$-12x+2x^2+10=0\iff x=1\text{ or }5.$$
So the stationary points are $(1,1)$ and $(5,25)$. Also $f_{xx}=24x$, $f_{xy}=-12$, $f_{yy}=2$.
- At $(1,1)$: $H=\begin{pmatrix}24&-12\\-12&2\end{pmatrix}$, $|H_1|=24$, $|H_2|=|H|=2\times24-12^2=-96$. The signature is $+,-$, so $H$ is indefinite. Note $|H|\ne0$, so all eigenvalues are non-zero $\Rightarrow$ **saddle point**.
- At $(5,25)$: $H=\begin{pmatrix}120&-12\\-12&2\end{pmatrix}$, $|H_1|=120$, $|H_2|=|H|=96$. The signature is $+,+$ $\Rightarrow$ positive definite $\Rightarrow$ **local minimum**.

Near the saddle point the contours are
$$24(\delta x)^2-24(\delta x)(\delta y)+2(\delta y)^2=\text{const}.$$
The two straight-line contours through the saddle (the asymptotes of the nearby hyperbolic contours) have $12(\delta x)^2-12\,\delta x\,\delta y+(\delta y)^2=0$, i.e. $\delta y=(6\pm2\sqrt6)\,\delta x$ *(LN V.12)*. Contours cross only at saddle points, which helps to join up the local pictures.

> [!note] Explanation
> For a $2\times2$ Hessian, $|H|=\lambda_1\lambda_2$. At $(1,1)$, $|H|<0$, so the eigenvalues have opposite signs: a saddle with hyperbolic contours. At $(5,25)$, $|H|>0$ and $|H_1|>0$, so both eigenvalues are positive.

## 4. Systems of linear ODEs

Consider $y_1(t)$ and $y_2(t)$ with
$$\dot y_1=ay_1+by_2+f_1(t),\qquad\dot y_2=cy_1+dy_2+f_2(t)\qquad(a,b,c,d\text{ constants}).$$
In vector form,
$$\dot{\mathbf Y}=M\mathbf Y+\mathbf F,\qquad M=\begin{pmatrix}a&b\\c&d\end{pmatrix},\quad\mathbf Y=\begin{pmatrix}y_1\\y_2\end{pmatrix},\quad\mathbf F=\begin{pmatrix}f_1(t)\\f_2(t)\end{pmatrix}.$$

There are two ways to solve it.

1. **Convert to a higher-order ODE for one variable:**
$$\begin{aligned}
\ddot y_1&=a\dot y_1+b\dot y_2+\dot f_1\\
&=a\dot y_1+b(cy_1+dy_2+f_2)+\dot f_1\\
&=a\dot y_1+bcy_1+d(\dot y_1-ay_1-f_1)+bf_2+\dot f_1,
\end{aligned}$$
so
$$\ddot y_1-(a+d)\dot y_1+(ad-bc)y_1=bf_2-df_1+\dot f_1,$$
a linear second-order ODE with constant coefficients (see [[Differential Equations - Chapter 5 Higher Order Linear ODEs|Chapter 5]]).
2. **Solve directly with matrix methods**, which may be more convenient.

> [!note] Explanation
> In the last step of 1, $by_2$ was replaced using the first equation: $by_2=\dot y_1-ay_1-f_1$. The coefficients $a+d=\operatorname{tr}M$ and $ad-bc=\det M$ appear, so the characteristic equation is $\lambda^2-(\operatorname{tr}M)\lambda+\det M=0$, the same as that of $M$.

Conversely, we sometimes write a higher-order ODE as a set of first-order ODEs. E.g. for $\ddot y+a\dot y+by=f$, let $y_1=y$, $y_2=\dot y$, $\mathbf Y=\begin{pmatrix}y_1\\y_2\end{pmatrix}$. Then $\dot y_1=y_2$ and $\dot y_2=\ddot y=-ay_2-by_1+f$, i.e.
$$\dot{\mathbf Y}=\begin{pmatrix}0&1\\-b&-a\end{pmatrix}\mathbf Y+\begin{pmatrix}0\\f\end{pmatrix}.$$

### 4.1 Matrix methods

For
$$\dot{\mathbf Y}=M\mathbf Y+\mathbf F(t),\tag{$*$}$$
1. write $\mathbf Y=\mathbf Y_c+\mathbf Y_p$ (complementary function plus particular integral), where $\dot{\mathbf Y}_c=M\mathbf Y_c$;
2. look for $\mathbf Y_c$ of the form $\mathbf Y_c=\mathbf v e^{\lambda t}$ with $\mathbf v$ a constant vector. Then
$$M\mathbf Y_c=\dot{\mathbf Y}_c=\lambda\mathbf ve^{\lambda t}=\lambda\mathbf Y_c\ \Rightarrow\ M\mathbf v=\lambda\mathbf v,$$
so $\mathbf v$ is an [[Eigenvalues and Eigenvectors|eigenvector]] of $M$ with corresponding eigenvalue $\lambda$. For a system of $n$ equations there are $n$ such $\mathbf Y_c$ if the eigenvalues are distinct;
3. find a $\mathbf Y_p$ that satisfies $(*)$.

**Example.**
$$\dot{\mathbf Y}=\underbrace{\begin{pmatrix}-4&24\\1&-2\end{pmatrix}}_{M}\mathbf Y+\underbrace{\begin{pmatrix}4\\1\end{pmatrix}e^t}_{\mathbf F}.$$
For $\mathbf Y_c=\mathbf ve^{\lambda t}$: $M\mathbf v=\lambda\mathbf v\Rightarrow\det(M-\lambda I)=0$:
$$(-4-\lambda)(-2-\lambda)-24=0\iff\lambda^2+6\lambda-16=0\iff\lambda_1=2\ \text{or}\ \lambda_2=-8,$$
with
$$\mathbf v_1=\begin{pmatrix}4\\1\end{pmatrix},\qquad\mathbf v_2=\begin{pmatrix}-6\\1\end{pmatrix},\qquad\mathbf Y_c=A\begin{pmatrix}4\\1\end{pmatrix}e^{2t}+B\begin{pmatrix}-6\\1\end{pmatrix}e^{-8t}\quad(A,B\text{ constants}).$$
Try $\mathbf Y_p=\mathbf ue^t$ with $\mathbf u$ a constant vector:
$$\mathbf u=M\mathbf u+\begin{pmatrix}4\\1\end{pmatrix}\iff(I-M)\mathbf u=\begin{pmatrix}4\\1\end{pmatrix}\iff\mathbf u=(I-M)^{-1}\begin{pmatrix}4\\1\end{pmatrix}=\begin{pmatrix}-4\\-1\end{pmatrix}$$
(the inverse exists because $1$ is not an eigenvalue of $M$). General solution:
$$\mathbf Y(t)=A\begin{pmatrix}4\\1\end{pmatrix}e^{2t}+B\begin{pmatrix}-6\\1\end{pmatrix}e^{-8t}-\begin{pmatrix}4\\1\end{pmatrix}e^t.$$

**Note.** If $\mathbf F\propto e^{\lambda t}$ with $\lambda$ an eigenvalue of $M$, try $\mathbf Y_p=(\mathbf a+\mathbf bt)e^{\lambda t}$.

> [!note] Explanation
> Check: $M\begin{pmatrix}4\\1\end{pmatrix}=\begin{pmatrix}8\\2\end{pmatrix}=2\begin{pmatrix}4\\1\end{pmatrix}$ and $M\begin{pmatrix}-6\\1\end{pmatrix}=\begin{pmatrix}48\\-8\end{pmatrix}=-8\begin{pmatrix}-6\\1\end{pmatrix}$. The Note is the matrix version of [[Differential Equations - Chapter 5 Higher Order Linear ODEs|resonance]]. For $\mathbf F=\mathbf fe^{\lambda t}$, the trial $\mathbf ue^{\lambda t}$ needs $(\lambda I-M)\mathbf u=\mathbf f$. When $\lambda$ is an eigenvalue, $\lambda I-M$ is not invertible, so this has a solution only if $\mathbf f$ lies in the image of $\lambda I-M$. If it does not, the $t$ factor is needed. E.g. $M=\operatorname{diag}(1,2)$ with $\mathbf F=(0,1)^{\mathsf T}e^t$ still has $\mathbf Y_p=(0,-1)^{\mathsf T}e^t$, but $\mathbf F=(1,0)^{\mathsf T}e^t$ needs $\mathbf Y_p=(t,0)^{\mathsf T}e^t$.

**Resonant forcing in general** *(LN V.17, aside)*. If $\mathbf F=\mathbf we^{\lambda_1t}$ with $\lambda_1$ an eigenvalue of $M$ (distinct eigenvalues), try $\mathbf Y_p=(\mathbf a+\mathbf bt)e^{\lambda_1t}$ with $M\mathbf b=\lambda_1\mathbf b$ and $\mathbf b-(M-\lambda_1I)\mathbf a=\mathbf w$. Expanding in the eigenbasis $\mathbf w=\sum w_i\mathbf v_i$: $\mathbf b=w_1\mathbf v_1$ (the component of $\mathbf w$ in $E_{\lambda_1}$) and $a_i=w_i/(\lambda_1-\lambda_i)$ for $i\ne1$.

### 4.2 Non-degenerate phase portraits

### Definition — Phase space and phase portrait

The **phase space** of $n$ first-order ODEs has points $\mathbf Y=(y_1,y_2,\dots,y_n)^{\mathsf T}$. A **phase portrait** shows solution trajectories in phase space. For autonomous systems there is one trajectory through each point of phase space, except at fixed points.

Consider the homogeneous system $\dot{\mathbf Y}=M\mathbf Y$, with a fixed point at $\mathbf Y=\mathbf 0$. For $n=2$ and $\lambda_1\ne\lambda_2$ (non-degenerate), the general solution is
$$\mathbf Y(t)=A\mathbf v_1e^{\lambda_1t}+B\mathbf v_2e^{\lambda_2t},$$
with eigenvalues $\lambda_1,\lambda_2$ and eigenvectors $\mathbf v_1,\mathbf v_2$. Take $\lambda_1\ne0$, $\lambda_2\ne0$, $\lambda_1\ne\lambda_2$.

### Classification of the fixed point

1. **$\lambda_1,\lambda_2$ real, opposite signs** — without loss of generality $\lambda_1>0$, $\lambda_2<0$ ($\mathbf v_1,\mathbf v_2$ can be chosen real): a **saddle**.
2. **$\lambda_1,\lambda_2$ real, same sign** — without loss of generality $|\lambda_1|>|\lambda_2|$ (choose $\mathbf v_1,\mathbf v_2$ real).
   - (a) $\lambda_1,\lambda_2>0$: **unstable node**.
   - (b) $\lambda_1,\lambda_2<0$: **stable node** (reverse the directions of the arrows).
3. **$\lambda_1,\lambda_2$ a complex conjugate pair**: $\lambda_2=\bar\lambda_1$, $\mathbf v_2=\bar{\mathbf v}_1$, and the real solutions are
$$\mathbf Y(t)=C\mathbf v_1e^{\operatorname{Re}(\lambda_1)t}e^{i\operatorname{Im}(\lambda_1)t}+\text{c.c.},$$
where $C$ is a complex constant and c.c. denotes the complex conjugate of the first term.
   - (a) $\operatorname{Re}(\lambda_1)>0$: **unstable spiral** (spirals outwards).
   - (b) $\operatorname{Re}(\lambda_1)<0$: **stable spiral** (spirals inwards).
   - (c) $\operatorname{Re}(\lambda_1)=0$: **centre**. $\mathbf Y(t)$ is periodic, giving closed elliptical trajectories.

   *Direction of rotation:* determine $\dot{\mathbf Y}$ at one point. If $\dot y_2>0$ at $\mathbf Y=\begin{pmatrix}1\\0\end{pmatrix}$, the rotation is anticlockwise.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,scale=0.9]
  % saddle
  \draw[->] (-2,0) -- (2.1,0) node[right] {$y_1$}; \draw[->] (0,-1.8) -- (0,1.9) node[above] {$y_2$};
  \draw[blue] (-1.7,-1.3) -- (1.7,1.3) node[above right] {$v_1$};
  \draw[blue] (-1.7,1.3) -- (1.7,-1.3) node[below right] {$v_2$};
  \draw[blue,->] (0,0) -- (1.2,0.92); \draw[blue,->] (0,0) -- (-1.2,-0.92);
  \draw[blue,->] (-1.5,1.15) -- (-0.7,0.54); \draw[blue,->] (1.5,-1.15) -- (0.7,-0.54);
  \foreach \s in {1,-1} {
    \draw[red,->] plot[smooth] coordinates {(-1.3*\s,1.25*\s) (-0.35*\s,0.55*\s) (0.6*\s,0.75*\s) (1.5*\s,1.45*\s)};
    \draw[red,->] plot[smooth] coordinates {(1.3*\s,-0.95*\s) (0.45*\s,-0.15*\s) (0.85*\s,0.4*\s) (1.75*\s,1.15*\s)};
  }
  \node at (0,-2.3) {\small saddle};
  % unstable node
  \begin{scope}[xshift=5.5cm]
  \draw[->] (-2,0) -- (2.1,0) node[right] {$y_1$}; \draw[->] (0,-1.8) -- (0,1.9) node[above] {$y_2$};
  \draw[blue] (-1.7,-1.3) -- (1.7,1.3) node[above right] {$v_1$};
  \draw[blue] (-1.7,1.3) -- (1.7,-1.3) node[below right] {$v_2$};
  \foreach \a/\b in {1/1,1/-1,-1/1,-1/-1,0.4/1,0.4/-1,-0.4/1,-0.4/-1} {
    \draw[red,->,domain=0:1,samples=20] plot ({0.77*\a*1.6*\x*\x*1.6 - 0.77*\b*1.6*\x},{0.59*\a*1.6*\x*\x*1.6 + 0.59*\b*1.6*\x});
  }
  \node at (0,-2.3) {\small unstable node};
  \end{scope}
\end{tikzpicture}
\end{document}
```
*Left: saddle. Trajectories come in along $\mathbf v_2$ ($\lambda_2<0$) and leave along $\mathbf v_1$ ($\lambda_1>0$). Right: unstable node with $\lambda_1>\lambda_2>0$. Trajectories leave the origin tangent to $\mathbf v_2$ (the slower direction) and turn parallel to $\mathbf v_1$ far away. For a stable node, reverse the arrows.*

> [!note] Explanation
> In the saddle, $A\mathbf v_1e^{\lambda_1t}$ grows and $B\mathbf v_2e^{\lambda_2t}$ decays, so trajectories bend away from $\mathbf v_2$ towards $\mathbf v_1$: hyperbola-like curves. In an unstable node both terms grow. Near $\mathbf 0$ (as $t\to-\infty$) the slower term $e^{\lambda_2t}$ dominates, and far away (as $t\to+\infty$) the faster one $e^{\lambda_1t}$ does. In a stable node both terms decay, and the times are reversed. Trajectories approach $\mathbf 0$ as $t\to+\infty$, where the slower-decaying $e^{\lambda_2t}$ dominates, so they still come in tangent to $\mathbf v_2$. Far away, as $t\to-\infty$, $e^{\lambda_1t}$ dominates.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,scale=0.8]
  \foreach \s/\lab in {0/{unstable spiral},4.2/{stable spiral},8.4/{centre}} {
    \draw[->] (\s-1.6,0) -- (\s+1.7,0) node[right] {\small$y_1$};
    \draw[->] (\s,-1.6) -- (\s,1.7) node[above] {\small$y_2$};
    \node at (\s,-2.1) {\small\lab};
  }
  \draw[blue,thick,domain=0:4.6*pi,samples=200,->] plot ({0.08*exp(0.2*\x)*cos(\x r)},{0.08*exp(0.2*\x)*sin(\x r)});
  \begin{scope}[xshift=4.2cm]
  \draw[blue,thick,domain=0:4.6*pi,samples=200,->] plot ({0.08*exp(0.2*(4.6*pi-\x))*cos(\x r)},{0.08*exp(0.2*(4.6*pi-\x))*sin(\x r)});
  \end{scope}
  \begin{scope}[xshift=8.4cm]
  \draw[blue,thick] (0,0) ellipse (0.5 and 0.8); \draw[blue,thick] (0,0) ellipse (1.0 and 1.4);
  \draw[blue,thick,->] (0.5,-0.05) -- (0.5,0.05); \draw[blue,thick,->] (1.0,-0.05) -- (1.0,0.05);
  \end{scope}
\end{tikzpicture}
\end{document}
```
*Complex eigenvalues (anticlockwise case): trajectories spiral out when $\operatorname{Re}\lambda_1>0$, spiral in when $\operatorname{Re}\lambda_1<0$, and are closed ellipses when $\operatorname{Re}\lambda_1=0$.*

> [!note] Explanation
> $e^{i\operatorname{Im}(\lambda_1)t}$ makes the solution rotate, and $e^{\operatorname{Re}(\lambda_1)t}$ makes its size grow, decay or stay the same. At $\mathbf Y=(1,0)^{\mathsf T}$, the sign of $\dot y_2$ says whether the trajectory is moving up (anticlockwise) or down (clockwise) as it crosses the positive $y_1$-axis.

**Degenerate cases** *(LN V.18, footnote)*. If $\lambda_1=\lambda_2=\lambda$ (real) and $M\ne\lambda I$, there is only one eigenvector $\mathbf v$, and the second solution is $\mathbf Y=e^{\lambda t}(t\mathbf v+\mathbf w)$ with $(M-\lambda I)\mathbf w=\mathbf v$. If one eigenvalue vanishes, $\lambda_1=0$, the general solution is $\mathbf Y=\mathbf v_1+\mathbf v_2e^{\lambda_2t}$.

## 5. Nonlinear dynamical systems

**Aim:** use the techniques for linear systems to investigate the nature of equilibrium points in nonlinear systems. Consider an autonomous system of two nonlinear first-order ODEs
$$\dot x=f(x,y),\qquad\dot y=g(x,y),\tag{$*$}$$
where $f,g$ are general nonlinear functions of $x,y$ with no explicit $t$ dependence.

### Definition — Equilibrium point

An **equilibrium (fixed) point** $(x_0,y_0)$ of the system $(*)$ is a point at which $\dot x=0$ and $\dot y=0$:
$$f(x_0,y_0)=0=g(x_0,y_0).$$
Solve these simultaneously to determine the fixed points.

### Linearisation about a fixed point

Stability comes from perturbation analysis. Write
$$(x(t),y(t))=(x_0+\xi(t),\,y_0+\eta(t))$$
with $\xi,\eta$ small perturbations. Then
$$\dot\xi=f(x_0+\xi,y_0+\eta)\approx\underbrace{f(x_0,y_0)}_{=0}+\xi\frac{\partial f}{\partial x}(x_0,y_0)+\eta\frac{\partial f}{\partial y}(x_0,y_0)+\cdots,$$
and similarly $\dot\eta\approx\xi\frac{\partial g}{\partial x}(x_0,y_0)+\eta\frac{\partial g}{\partial y}(x_0,y_0)+\cdots$. So
$$\begin{pmatrix}\dot\xi\\\dot\eta\end{pmatrix}=\underbrace{\begin{pmatrix}f_x&f_y\\g_x&g_y\end{pmatrix}}_{M\text{, evaluated at }(x_0,y_0)}\begin{pmatrix}\xi\\\eta\end{pmatrix}.$$
This is a linear system of homogeneous ODEs, so the eigenvalues of $M$ determine the stability of the fixed points, as in [[#Classification of the fixed point|§4.2]]. This is reliable when no eigenvalue has zero real part (saddles, nodes and spirals). If an eigenvalue has zero real part, as for a centre, the nonlinear terms can change the behaviour, and higher-order analysis is needed.

> [!note] Explanation
> This is the [[#Taylor series for multivariate functions|multivariate Taylor expansion]] of $f$ and $g$ to first order. The constant terms vanish because $(x_0,y_0)$ is a fixed point. Why centres are delicate: $\dot x=-y+x(x^2+y^2)$, $\dot y=x+y(x^2+y^2)$ linearises at the origin to eigenvalues $\pm i$ (a centre), but in polar coordinates $\dot r=r^3>0$, so the origin is actually unstable.

**Example (predator–prey model).** Prey $x(t)$, predators $y(t)$:
$$\dot x=\alpha x-\beta x^2-\gamma xy,\qquad\dot y=\varepsilon xy-\delta y.$$
For the prey: $\alpha x$ is the excess of births over natural deaths, $-\beta x^2$ is competition for scarce resources, and $-\gamma xy$ is prey killed by predators. For the predators: $\varepsilon xy$ is the birth rate (it increases as prey increases), and $-\delta y$ is the natural death rate. Here $\alpha,\beta,\gamma,\delta,\varepsilon$ are positive constants.

Consider the specific case
$$\dot x=8x-2x^2-2xy=f(x,y),\qquad\dot y=xy-y=g(x,y).$$
Fixed points: $2x(4-x-y)=0$ and $y(x-1)=0$. Either $x=0$, and then $y=0$; or $4-y=x$, and then $y(3-y)=0$, giving $y=0,x=4$ or $y=3,x=1$. So the fixed points are $(0,0)$, $(1,3)$ and $(4,0)$. Here
$$M=\begin{pmatrix}8-4x-2y&-2x\\y&x-1\end{pmatrix}.$$
- $(0,0)$: $M=\begin{pmatrix}8&0\\0&-1\end{pmatrix}$, eigenvalues $8,-1$, eigenvectors $(1,0)^{\mathsf T},(0,1)^{\mathsf T}$: **saddle point**.
- $(4,0)$: $M=\begin{pmatrix}-8&-8\\0&3\end{pmatrix}$, eigenvalues $-8,3$, eigenvectors $(1,0)^{\mathsf T},(8,-11)^{\mathsf T}$: **saddle point**.

  Restricted to $y=0$ (no predators), the prey obey the [[Differential Equations - Chapter 4 First-Order Linear Differential Equations#Logistic equation|logistic equation]], and these two points recover its unstable fixed point $x=0$ and stable fixed point $x=4$ *(LN V.23)*.
- $(1,3)$: $M=\begin{pmatrix}-2&-2\\3&0\end{pmatrix}$, eigenvalues $-1\pm i\sqrt5$ ($\operatorname{Re}\lambda<0$): **stable spiral**. At $(\xi,\eta)=(1,0)$, $(\dot\xi,\dot\eta)=(-2,3)$, so it turns anticlockwise.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,xscale=1.3,yscale=1.0]
  \draw[->] (-0.2,0) -- (5.4,0) node[right] {$x$};
  \draw[->] (0,-0.2) -- (0,5.3) node[above] {$y$};
  \node[below] at (1,0) {\small$1$}; \node[below] at (4,0) {\small$4$}; \node[left] at (0,3) {\small$3$};
  \draw (1,0.06) -- (1,-0.06);
  \fill[red] (0,0) circle (1.6pt); \fill[red] (4,0) circle (1.6pt); \fill[red] (1,3) circle (1.6pt);
  \draw[blue,->] (0.15,0) -- (2.2,0); \draw[blue,->] (5.3,0) -- (4.5,0);
  \draw[blue,->] (0,5.0) -- (0,4.0); \draw[blue,->] (0,2.2) -- (0,1.2);
  \draw[blue,thick,->] plot[smooth] coordinates {(4.60,0.40) (3.90,0.59) (3.54,0.81) (3.26,1.08) (2.99,1.40) (2.70,1.75) (2.41,2.10) (2.12,2.45) (1.84,2.75) (1.60,3.00) (1.39,3.18) (1.22,3.30) (1.09,3.36) (0.99,3.37) (0.92,3.35) (0.87,3.30) (0.84,3.25) (0.83,3.18) (0.83,3.12) (0.85,3.06) (0.87,3.01) (0.90,2.97) (0.93,2.94) (0.96,2.92) (0.98,2.91) (1.01,2.91) (1.03,2.91)};
  \draw[blue,thick,->] plot[smooth] coordinates {(0.30,1.00) (0.56,0.93) (0.98,0.91) (1.53,0.93) (2.05,1.03) (2.40,1.19) (2.53,1.42) (2.48,1.71) (2.32,2.02) (2.11,2.34) (1.88,2.64) (1.65,2.89) (1.45,3.09) (1.28,3.22) (1.14,3.31) (1.03,3.34)};
  \draw[blue,thick,->] plot[smooth] coordinates {(2.50,4.50) (1.33,4.97) (0.81,5.00) (0.56,4.80) (0.42,4.52) (0.35,4.19) (0.32,3.87) (0.32,3.57) (0.34,3.29) (0.38,3.05) (0.45,2.84) (0.53,2.67) (0.65,2.54) (0.78,2.46) (0.93,2.42) (1.07,2.42) (1.19,2.45) (1.27,2.52) (1.31,2.61) (1.32,2.72) (1.29,2.82)};
\end{tikzpicture}
\end{document}
```
*Phase portrait for the predator–prey example, with trajectories computed numerically. Along the $x$-axis, prey alone grows towards $x=4$. Every trajectory with $x,y>0$ spirals anticlockwise into the stable spiral at $(1,3)$, where predators and prey coexist.*

## 6. Partial differential equations (PDEs)

PDEs are differential equations with multiple independent variables. We illustrate some ideas with wave equations.

### 6.1 First-order wave equation

Consider $\psi(x,t)$, with position $x$ and time $t$, satisfying
$$\frac{\partial\psi}{\partial t}-c\frac{\partial\psi}{\partial x}=0,\tag{$*$}$$
where $c$ is a constant with the dimensions of speed.

### Method of characteristics

How does $\psi$ vary along a path $x(t)$, i.e. how does $\psi(x(t),t)$ change? By the chain rule,
$$\frac{d\psi}{dt}=\frac{\partial\psi}{\partial t}+\frac{dx}{dt}\frac{\partial\psi}{\partial x}=\frac{\partial\psi}{\partial x}\Big(c+\frac{dx}{dt}\Big)\qquad\text{using }(*).$$
If we choose $x(t)$ such that $\frac{dx}{dt}=-c$, i.e.
$$x(t)=x_0-ct,$$
where $x_0$ is constant on the path and is used to label paths, then
$$\frac{d\psi}{dt}=0\ \Rightarrow\ \psi=\text{const along the path}.$$
The paths $x=x_0-ct$ are the **characteristics** of $(*)$.

> [!note] Explanation
> Since $\psi$ is constant along each characteristic, it depends only on the label $x_0=x+ct$, so $\psi(x,t)=F(x+ct)$ for some function $F$. Indeed $\partial_t F(x+ct)=cF'$ and $\partial_xF(x+ct)=F'$, so $(*)$ holds. The profile $F$ moves to the left with speed $c$.

So the general solution of $(*)$ is
$$\psi(x,t)=f(x_0)=f(x+ct),$$
where $f$ is an arbitrary function. As $t$ increases, the $x$-dependence of $\psi$ at $t=0$ is translated to the left (the negative $x$-direction) by $ct$: these are **left-moving wave solutions**, and $\psi(x,t)=f(x+ct)$ is the solution with initial condition $\psi(x,0)=f(x)$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,xscale=0.9,yscale=1.6]
  \draw[->] (-0.2,0)--(8.6,0) node[right] {$x$};
  \draw[->] (0,-0.1)--(0,1.4) node[above] {$\psi$};
  \draw[blue,thick,domain=0.2:6.2,samples=80] plot (\x,{exp(-1.5*(\x-3.2)^2)});
  \draw[red,thick,domain=2.2:8.2,samples=80] plot (\x,{exp(-1.5*(\x-5.2)^2)});
  \node[blue,above] at (3.2,1.0) {$\psi(x,t)$};
  \node[red,above] at (5.2,1.0) {$\psi(x,0)$};
  \draw[->] (5.2,-0.25)--(3.2,-0.25) node[midway,below] {$ct$};
\end{tikzpicture}
\end{document}
```
*The profile at time $t$ (blue) is the initial profile (red) shifted left by $ct$.*

**Example (unforced wave equation).** $\dfrac{\partial\psi}{\partial t}-c\dfrac{\partial\psi}{\partial x}=0$ with $\psi(x,0)=x^2-3$. The general solution is $\psi=f(x+ct)$, and at $t=0$, $\psi(x,0)=f(x)=x^2-3$, so
$$\psi(x,t)=(x+ct)^2-3.$$

**Example (forced wave equation).** $\dfrac{\partial\psi}{\partial t}+5\dfrac{\partial\psi}{\partial x}=e^{-t}$ with $\psi(x,0)=e^{-x^2}$. The characteristics have $\frac{dx}{dt}=5$, so $x=x_0+5t$. Along these,
$$\begin{aligned}
\frac{d\psi}{dt}&=\frac{\partial\psi}{\partial t}+\frac{dx}{dt}\frac{\partial\psi}{\partial x}\\
&=e^{-t}-5\frac{\partial\psi}{\partial x}+5\frac{\partial\psi}{\partial x}\\
&=e^{-t},
\end{aligned}$$
so $\psi=f(x_0)-e^{-t}$. At $t=0$, $x=x_0$ and $\psi(x,0)=f(x)-1=e^{-x^2}$, so $f(x)=1+e^{-x^2}$ and, with $x_0=x-5t$,
$$\psi(x,t)=1+e^{-(x-5t)^2}-e^{-t}.$$

> [!note] Explanation
> Check: $\psi_t=10(x-5t)e^{-(x-5t)^2}+e^{-t}$ and $5\psi_x=-10(x-5t)e^{-(x-5t)^2}$, which add to $e^{-t}$. Here the profile moves to the **right** with speed $5$, because the sign of the $\partial_x$ term is opposite to that in $(*)$.

### 6.2 Second-order wave equation

The first-order wave equation only describes waves propagating in one direction. The **second-order wave equation**
$$\frac{\partial^2\psi}{\partial t^2}-c^2\frac{\partial^2\psi}{\partial x^2}=0,$$
where the constant $c$ has the dimensions of speed, allows waves in both directions. It can be factored as
$$\Big(\frac\partial{\partial t}-c\frac\partial{\partial x}\Big)\Big(\frac\partial{\partial t}+c\frac\partial{\partial x}\Big)\psi=0.\tag{$\dagger$}$$

**Aside (waves on a string, non-examinable).** A string under tension $T$ with mass per unit length $\mu$ and small vertical displacement $\psi(x,t)$: the net vertical force on a short piece of length $\delta x$ is $T\psi_x(x+\delta x,t)-T\psi_x(x,t)=T\delta x\,\psi_{xx}+O(\delta x^2)$, and this equals $\mu\delta x\,\psi_{tt}$. Dividing by $\delta x$ and letting $\delta x\to0$ gives $\psi_{tt}=\frac T\mu\psi_{xx}$, a wave equation with speed $c=\sqrt{T/\mu}$. *(LN V.27–28)*

### General solution of the wave equation

The two operators in $(\dagger)$ commute, so both $f(x+ct)$ (nulled by $\frac\partial{\partial t}-c\frac\partial{\partial x}$) and $g(x-ct)$ (nulled by $\frac\partial{\partial t}+c\frac\partial{\partial x}$) are solutions of $(\dagger)$. The general solution is
$$\psi(x,t)=f(x+ct)+g(x-ct),$$
with $f,g$ arbitrary functions: a superposition of left- and right-moving waves.

**This is the most general solution.** Let $\xi=x+ct$ and $\eta=x-ct$. By the chain rule,
$$\frac\partial{\partial x}\Big|_t=\underbrace{\frac{\partial\xi}{\partial x}\Big|_t}_{1}\frac\partial{\partial\xi}\Big|_\eta+\underbrace{\frac{\partial\eta}{\partial x}\Big|_t}_{1}\frac\partial{\partial\eta}\Big|_\xi,\qquad\frac\partial{\partial t}\Big|_x=\underbrace{\frac{\partial\xi}{\partial t}\Big|_x}_{c}\frac\partial{\partial\xi}\Big|_\eta+\underbrace{\frac{\partial\eta}{\partial t}\Big|_x}_{-c}\frac\partial{\partial\eta}\Big|_\xi,$$
so
$$\frac\partial{\partial t}-c\frac\partial{\partial x}=-2c\frac\partial{\partial\eta},\qquad\frac\partial{\partial t}+c\frac\partial{\partial x}=2c\frac\partial{\partial\xi}.$$
Then $(\dagger)$ becomes
$$-4c^2\frac{\partial^2\psi}{\partial\xi\,\partial\eta}=0.$$
Integrating once, $\dfrac{\partial\psi}{\partial\eta}=\tilde g(\eta)$; integrating again,
$$\psi=\int\tilde g(\eta)\,d\eta+f(\xi)=g(\eta)+f(\xi).$$

**Example.** $\dfrac{\partial^2\psi}{\partial t^2}-c^2\dfrac{\partial^2\psi}{\partial x^2}=0$ with $\psi(x,0)=\dfrac1{1+x^2}$ and $\dfrac{\partial\psi}{\partial t}(x,0)=0$ (e.g. a long string displaced and released from rest). The general solution is $\psi=f(x+ct)+g(x-ct)$. At $t=0$:
$$\frac1{1+x^2}=f(x)+g(x),\tag{$\dagger\dagger$}$$
$$\frac{\partial\psi}{\partial t}(x,0)=cf'(x)-cg'(x)=0\ \Rightarrow\ f(x)=g(x)+A.$$
Combining with $(\dagger\dagger)$,
$$f(x)=\frac1{2(1+x^2)}+\frac A2,\qquad g(x)=\frac1{2(1+x^2)}-\frac A2,$$
so
$$\psi(x,t)=\frac12\Big[\frac1{1+(x+ct)^2}+\frac1{1+(x-ct)^2}\Big].$$

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,xscale=0.55,yscale=2.4]
  \draw[->] (-9,0)--(9,0) node[right] {$x$};
  \draw[->] (0,-0.05)--(0,1.25) node[above] {$\psi$};
  \draw[red,thick,domain=-8.5:8.5,samples=150] plot (\x,{1/(1+\x*\x)});
  \draw[blue,thick,domain=-8.5:8.5,samples=200] plot (\x,{0.5/(1+(\x+5.5)^2)+0.5/(1+(\x-5.5)^2)});
  \node[red,right] at (0.6,0.95) {$t=0$};
  \draw (-0.15,1)--(0.15,1) node[left=4pt] {$1$}; \draw (-0.15,0.5)--(0.15,0.5) node[left=4pt] {$\frac12$};
  \draw (-5.5,0.03)--(-5.5,-0.03) node[below] {$-ct$}; \draw (5.5,0.03)--(5.5,-0.03) node[below] {$ct$};
  \draw[blue,->] (-6.3,0.62)--(-7.8,0.62); \draw[blue,->] (6.3,0.62)--(7.8,0.62);
\end{tikzpicture}
\end{document}
```
*The initial bump (red) splits into a left- and a right-moving wave (blue), each of half the height, travelling at speed $c$.*

> [!note] Explanation
> The constant $A$ cancels in $f(x+ct)+g(x-ct)$. The wave equation is second order in $t$, so, like a second-order ODE, it needs two initial conditions: $\psi$ and $\partial\psi/\partial t$ at every $x$.

### 6.3 The diffusion equation

*(Lecturer's notes only, LN V.30–32.)* The temperature $T(x,t)$ of a one-dimensional conductor satisfies the **diffusion equation**
$$\frac{\partial T}{\partial t}=\kappa\frac{\partial^2T}{\partial x^2},$$
where the constant $\kappa>0$ is the (thermal) **diffusion coefficient**.

**Example.** An infinitely long rod $x\ge0$ has $T=1$ at $x=0$ for $t>0$, and $T\to0$ for $x>0$ as $t\to0^+$. Look for a **similarity solution** $T(x,t)=\Theta(\eta)$ with
$$\eta=\frac x{2\sqrt{\kappa t}}\qquad(t>0),$$
motivated by dimensional analysis. By the chain rule,
$$\frac{\partial T}{\partial t}=-\frac\eta{2t}\frac{d\Theta}{d\eta},\qquad\frac{\partial^2T}{\partial x^2}=\frac1{4\kappa t}\frac{d^2\Theta}{d\eta^2},$$
so the diffusion equation becomes the ODE
$$\frac{d^2\Theta}{d\eta^2}+2\eta\frac{d\Theta}{d\eta}=0\ \Rightarrow\ \frac{d\Theta}{d\eta}=Ae^{-\eta^2}\ \Rightarrow\ \Theta(\eta)=A\int_0^\eta e^{-u^2}\,du+B=C\operatorname{erf}(\eta)+B,$$
with $C=\frac{\sqrt\pi}2A$ and the **error function**
$$\operatorname{erf}(x)=\frac2{\sqrt\pi}\int_0^xe^{-u^2}\,du,\qquad\operatorname{erf}(x)\to1\text{ as }x\to\infty.$$
As $t\to0^+$ with $x>0$, $\eta\to\infty$ and $T\to0$, so $B+C=0$; at $x=0$, $\eta=0$ and $T=1$, so $B=1$. Hence
$$T(x,t)=1-\operatorname{erf}\Big(\frac x{2\sqrt{\kappa t}}\Big)\qquad(t>0).$$

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,xscale=1.4,yscale=3]
  \draw[->] (0,0)--(5.3,0) node[right] {$x$};
  \draw[->] (0,0)--(0,1.2) node[above] {$T$};
  \draw (-0.05,1)--(0.05,1) node[left=3pt] {$1$};
  \draw[red,thick] plot[smooth] coordinates {(0.00,1.000) (0.12,0.693) (0.25,0.429) (0.38,0.236) (0.50,0.114) (0.62,0.048) (0.75,0.018) (0.88,0.006) (1.00,0.002) (1.12,0.000) (1.25,0.000) (1.38,0.000) (1.50,0.000) (1.62,0.000) (1.75,0.000) (1.88,0.000) (2.00,0.000) (2.12,0.000) (2.25,0.000) (2.38,0.000) (2.50,0.000) (2.62,0.000) (2.75,0.000) (2.88,0.000) (3.00,0.000) (3.12,0.000) (3.25,0.000) (3.38,0.000) (3.50,0.000) (3.62,0.000) (3.75,0.000) (3.88,0.000) (4.00,0.000) (4.12,0.000) (4.25,0.000) (4.38,0.000) (4.50,0.000) (4.62,0.000) (4.75,0.000) (4.88,0.000) (5.00,0.000)};
  \draw[orange,thick] plot[smooth] coordinates {(0.00,1.000) (0.12,0.860) (0.25,0.724) (0.38,0.596) (0.50,0.480) (0.62,0.377) (0.75,0.289) (0.88,0.216) (1.00,0.157) (1.12,0.112) (1.25,0.077) (1.38,0.052) (1.50,0.034) (1.62,0.022) (1.75,0.013) (1.88,0.008) (2.00,0.005) (2.12,0.003) (2.25,0.001) (2.38,0.001) (2.50,0.000) (2.62,0.000) (2.75,0.000) (2.88,0.000) (3.00,0.000) (3.12,0.000) (3.25,0.000) (3.38,0.000) (3.50,0.000) (3.62,0.000) (3.75,0.000) (3.88,0.000) (4.00,0.000) (4.12,0.000) (4.25,0.000) (4.38,0.000) (4.50,0.000) (4.62,0.000) (4.75,0.000) (4.88,0.000) (5.00,0.000)};
  \draw[green!60!black,thick] plot[smooth] coordinates {(0.00,1.000) (0.12,0.930) (0.25,0.860) (0.38,0.791) (0.50,0.724) (0.62,0.659) (0.75,0.596) (0.88,0.536) (1.00,0.480) (1.12,0.426) (1.25,0.377) (1.38,0.331) (1.50,0.289) (1.62,0.251) (1.75,0.216) (1.88,0.185) (2.00,0.157) (2.12,0.133) (2.25,0.112) (2.38,0.093) (2.50,0.077) (2.62,0.063) (2.75,0.052) (2.88,0.042) (3.00,0.034) (3.12,0.027) (3.25,0.022) (3.38,0.017) (3.50,0.013) (3.62,0.010) (3.75,0.008) (3.88,0.006) (4.00,0.005) (4.12,0.004) (4.25,0.003) (4.38,0.002) (4.50,0.001) (4.62,0.001) (4.75,0.001) (4.88,0.001) (5.00,0.000)};
  \draw[blue,thick] plot[smooth] coordinates {(0.00,1.000) (0.12,0.965) (0.25,0.930) (0.38,0.895) (0.50,0.860) (0.62,0.825) (0.75,0.791) (0.88,0.757) (1.00,0.724) (1.12,0.691) (1.25,0.659) (1.38,0.627) (1.50,0.596) (1.62,0.566) (1.75,0.536) (1.88,0.507) (2.00,0.480) (2.12,0.452) (2.25,0.426) (2.38,0.401) (2.50,0.377) (2.62,0.353) (2.75,0.331) (2.88,0.309) (3.00,0.289) (3.12,0.269) (3.25,0.251) (3.38,0.233) (3.50,0.216) (3.62,0.200) (3.75,0.185) (3.88,0.171) (4.00,0.157) (4.12,0.145) (4.25,0.133) (4.38,0.122) (4.50,0.112) (4.62,0.102) (4.75,0.093) (4.88,0.085) (5.00,0.077)};
  \node[red] at (0.55,0.25) {\small$0.05$}; \node[orange] at (1.2,0.42) {\small$0.25$}; \node[green!60!black] at (2.2,0.5) {\small$1$}; \node[blue] at (3.9,0.3) {\small$\kappa t=4$};
\end{tikzpicture}
\end{document}
```
*Temperature profiles $T=1-\operatorname{erf}\big(x/2\sqrt{\kappa t}\big)$ at increasing times ($\kappa t=0.05,\ 0.25,\ 1,\ 4$): the heat spreads along the rod and $T\to1$ everywhere as $t\to\infty$.*
