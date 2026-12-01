---
title: Vectors and Matrices - Chapter 4 Eigenvalues and Eigenvectors
course: Part IA Vectors and Matrices
material_type: lecture notes
chapter: 4
source_file: Ch.4 Eigenvalues and Eigenvectors.pdf
drive_file_id: 1u6v1qK4liyDt8u40qnzJ_DjJnNAgfXE6
source_url: https://drive.google.com/file/d/1u6v1qK4liyDt8u40qnzJ_DjJnNAgfXE6/view
source_pages: 36
lecturer_notes: typeset Chapter 4 (LN)
tags: [lecture, vectors-and-matrices]
---

# Vectors and Matrices — Chapter 4: Eigenvalues and Eigenvectors

> [!abstract] Overview
> An eigenvector of $T$ is a non-zero vector that $T$ only rescales. For a matrix $A$, the eigenvalues are the roots of the characteristic polynomial $\chi_A(t)=\det(A-tI)$; their sum is $\operatorname{tr}A$ and their product is $\det A$, and for real $A$ the non-real ones come in conjugate pairs. Triangular and diagonal matrices show their eigenvalues on the diagonal. Then change of basis: a map with matrix $A$ in one basis has matrix $P^{-1}AP$ in another, which leads to similar matrices. Then eigenspaces $E_\lambda$, algebraic and geometric multiplicities $M_\lambda\ge m_\lambda$, and the independence of eigenvectors for distinct eigenvalues. Then diagonalisation: $A$ is diagonalisable iff $\chi_A$ splits and $m_\lambda=M_\lambda$ for every eigenvalue, how to build $P$, and powers $A^k=PD^kP^{-1}$. When there are too few eigenvectors, the Jordan canonical form uses Jordan blocks and chains of generalised eigenvectors. Finally, Hermitian matrices have real eigenvalues and, by the spectral theorem, an orthonormal basis of eigenvectors (built with Gram–Schmidt); applied to quadratic forms this gives principal axes, in which $q(\mathbf x)=\sum\lambda_jy_j^2$. Last: the Cayley–Hamilton theorem, change of basis for maps $V\to W$ ($A'=Q^{-1}AP$), the classification of quadrics and conics with their foci and eccentricity, and the symmetry groups $O(n)$, $SO(n)$ and the Lorentz group, whose boosts give time dilation and length contraction.
> Prerequisite: [[Vectors and Matrices - Chapter 3 Matrices]] (determinants, trace, kernels).
> Page numbers refer to the handwritten notes; "LN" pages refer to the lecturer's typeset notes for this chapter, which were used to complete this note.

## Results index

| Result | Statement in brief | Page |
| --- | --- | --- |
| [[#Definition 4.1.1 — Eigenvector and eigenvalue]] | $T(\mathbf v)=\lambda\mathbf v$, $\mathbf v\ne\mathbf 0$ | 1 |
| [[#Definition — Characteristic polynomial]] | $\chi_A(t)=\det(A-tI)$; eigenvalues are its roots | 1 |
| [[#Definition — Root and multiplicity]] | $(t-\lambda)^k\mid p$ but $(t-\lambda)^{k+1}\nmid p$ | 1 |
| [[#Proposition 4.1.2 — Trace and determinant from eigenvalues]] | $\operatorname{tr}A=\sum\lambda_j$, $\det A=\prod\lambda_j$; conjugate pairs for real $A$ | 2–4 |
| [[#Example 4.1.3 — Triangular and diagonal matrices]] | eigenvalues are the diagonal entries | 4–5 |
| [[#Example 4.1.4 — A complex matrix with real eigenvalues]] | $\begin{pmatrix}2&i\\-i&2\end{pmatrix}$: $\lambda=1,3$ | 5 |
| [[#Definition — Change of basis matrix]] | columns $\mathbf p_j$; $[\mathbf v]_{\mathcal E}=P[\mathbf v]_{\mathcal P}$; $B=P^{-1}AP$ | 6–7 |
| [[#Change between two arbitrary bases]] | $[\mathbf v]_{\mathcal B}=P[\mathbf v]_{\mathcal C}$, $P=S_{\mathcal B}^{-1}S_{\mathcal C}$, $A_{\mathcal C}=P^{-1}A_{\mathcal B}P$ | 8–9 |
| [[#Definition 4.2.3 — Similar matrices]] | $B=P^{-1}AP$, $P$ invertible | 9 |
| [[#Proposition — Similarity is an equivalence relation]] | reflexive, symmetric, transitive | 9 |
| [[#Definition — Eigenspace]] | $E_\lambda=\ker(A-\lambda I)$ | 10 |
| [[#Definition — Algebraic and geometric multiplicity]] | $M_\lambda$: root multiplicity in $\chi_A$; $m_\lambda=\dim E_\lambda=n-\operatorname{rank}(A-\lambda I)$ | 10 |
| [[#Proposition 4.3.2 — Quantities preserved by similarity]] | same $\chi$, trace, det, $M_\lambda$, $m_\lambda$; converse false ($I_2$ vs shear) | 10–11 |
| [[#Proposition 4.3.3 — Geometric multiplicity is at most algebraic multiplicity]] | $1\le m_\lambda\le M_\lambda$ | 11 |
| [[#Definition — Defect]] | $\Delta_\lambda=M_\lambda-m_\lambda\ge0$ | 11 |
| [[#Theorem 4.3.4 — Eigenvectors for distinct eigenvalues are independent]] | bases of distinct eigenspaces together are independent | 11–12 |
| [[#4.3.2 Examples and geometric interpretations]] | $\Delta=0$, $\Delta_{-2}=1$, $\Delta_4=2$ examples | 12–13 |
| [[#Proposition 4.4.1 — Diagonalisable matrices]] | basis of eigenvectors $\iff P^{-1}AP=D$ | 14 |
| [[#Theorem 4.4.2 — Criterion for diagonalisation]] | $\chi_A$ splits and $m_\lambda=M_\lambda$ for all $\lambda$ | 14 |
| [[#4.4.1 Constructing a diagonalising matrix]] | eigenvectors as columns of $P$; check $AP=PD$ | 15 |
| [[#4.4.2 Powers and polynomials of a matrix]] | $A^k=PD^kP^{-1}$, $p(A)=P\,p(D)P^{-1}$ | 16 |
| [[#Proposition 4.5.1 — Jordan forms in dimension 2]] | $\operatorname{diag}(\lambda_1,\lambda_2)$, $\lambda I$ or $\begin{pmatrix}\lambda&1\\0&\lambda\end{pmatrix}$ | 16–18 |
| [[#Definition — Jordan block]] | $J_p(\lambda)$: $\lambda$ on the diagonal, $1$ above | 18 |
| [[#Theorem 4.5.2 — Jordan canonical form]] | $P^{-1}AP=\operatorname{diag}(J_{p_i}(\lambda_i))$; chains, block counts, examples | 18–20 |
| [[#Theorem 4.6.1 — Eigenvalues of Hermitian matrices]] | real eigenvalues; orthogonal eigenvectors; real eigenvectors if real symmetric | 21–22 |
| [[#Proposition 4.6.2 — Gram–Schmidt orthonormalisation]] | independent set $\to$ orthonormal set with the same span | 23 |
| [[#Theorem 4.6.3 — Spectral theorem]] | Hermitian: $U^\dagger AU=D$ real; real symmetric: $Q^{\mathsf T}AQ=D$ | 23 |
| [[#Definition 4.7.1 — Quadratic form]] | $q(\mathbf x)=\mathbf x^{\mathsf T}A\mathbf x$, $A$ real symmetric | 24 |
| [[#Principal axes]] | $q=\sum\lambda_jy_j^2$ in eigenvector coordinates; definiteness by eigenvalue signs | 24 |
| [[#Examples in 2D and 3D]] | ellipse, hyperbola; ellipsoid; hyperboloids and double cone | 25–26 |
| [[#4.7.4 Application to stationary points (non-examinable)]] | Hessian eigenvalues: minimum, maximum, saddle | LN 103 |
| [[#Theorem 4.8.1 — Cayley–Hamilton]] | $\chi_A(A)=0$; proved for $2\times2$ and diagonalisable $A$; general proof; $A^{-1}$ from $\chi_A$ | 27–28, LN 104–105 |
| [[#Proposition 4.9.1 — General change of basis formula]] | $[T]_{\mathcal Q\leftarrow\mathcal P}=Q^{-1}[T]_{\mathcal F\leftarrow\mathcal E}P$; example | 28–30 |
| [[#Definition — Quadric]] | $\mathbf x^{\mathsf T}A\mathbf x+\mathbf b^{\mathsf T}\mathbf x+c=0$; shift to $F(\mathbf y)=k$ | 30 |
| [[#Classification of conics]] | rank 2: ellipse, point, empty, hyperbolas, crossing lines; rank 1: parabola, parallel / repeated lines, empty | 30–32 |
| [[#Recipe — Classifying and sketching a quadric]] | collect coefficients, principal axes, remove linear terms, sketch | 32 |
| [[#Definition — Standard conics and eccentricity]] | ellipse, parabola, hyperbola; foci $(\pm ae,0)$; $r=\ell/(1+e\cos\theta)$ | 33–34 |
| [[#4.10.4 Quadrics in three dimensions (non-examinable)]] | ellipsoid, hyperboloids, cone, cylinder, paraboloids | LN 112 |
| [[#4.10.5 Why they are called conic sections (non-examinable)]] | plane sections of a cone: ellipse, parabola, hyperbola | LN 113 |
| [[#Definition — Orthogonal and special orthogonal groups]] | $O(n)$: $R^{\mathsf T}R=I$, $\det R=\pm1$; $SO(n)$: $\det R=1$; $R$ or $RH$ | 34–35 |
| [[#4.11.2 Active transformations and passive changes of coordinates]] | $\mathbf x'=R\mathbf x$ vs $[\mathbf x]_{B'}=R[\mathbf x]_B$ | 35 |
| [[#Definition — Minkowski bilinear form]] | $g(\mathbf x,\mathbf y)=x_0y_0-x_1y_1$; $M^{\mathsf T}JM=J$; Lorentz group $O(1,1)$ | 35–36 |
| [[#Definition — Proper orthochronous Lorentz group]] | $SO^+(1,1)$: $\det M=1$, $M_{00}>0$ | 36 |
| [[#Proposition 4.11.1 — Boosts in two-dimensional spacetime]] | $B(\theta)$ with $\cosh,\sinh$; rapidities add | 36 |
| [[#4.11.4 Velocity, time dilation and length contraction]] | $\Delta t=\gamma T$, $L=L_0/\gamma$, $v_3=\frac{v_1+v_2}{1+v_1v_2}$ | LN 116–117 |

## 4.1 Eigenvalues and the characteristic polynomial

### Definition 4.1.1 — Eigenvector and eigenvalue

Let $T:V\to V$ be a linear map on a vector space over $\mathbb F$. A non-zero vector $\mathbf v\in V$ is an **eigenvector** if
$$T(\mathbf v)=\lambda\mathbf v$$
for some $\lambda\in\mathbb F$, called the **eigenvalue**.

**Remarks.**
- $\mathbf v$ must be non-zero (otherwise the equation is satisfied for every scalar).
- $\lambda$ may be $0$ (in that case $\mathbf v\in\ker T$).

For a matrix $A\in\mathbb F^{n\times n}$ ($=\operatorname{Mat}_{n\times n}(\mathbb F)$),
$$A\mathbf v=\lambda\mathbf v\iff(A-\lambda I)\mathbf v=\mathbf 0.$$
A non-zero solution exists $\iff$ $A-\lambda I$ is singular $\iff$ $\det(A-\lambda I)=0$.

### Definition — Characteristic polynomial

The **characteristic polynomial** of $A$ is
$$\chi_A(t):=\det(A-tI),$$
and the **characteristic equation** is $\chi_A(t)=0$. To find the eigenvectors of $A$ for an eigenvalue $\lambda$, solve $(A-\lambda I)\mathbf v=\mathbf 0$.

### 4.1.1 Roots, trace and determinant

### Definition — Root and multiplicity

For a polynomial $p(t)$:
- a **root** is $\lambda\in\mathbb F$ with $p(\lambda)=0$;
- its **multiplicity** is the $k\in\mathbb N$ such that $(t-\lambda)^k\mid p(t)$ but $(t-\lambda)^{k+1}\nmid p(t)$.

**Remark.** For $A=(A_{ij})$,
$$A-tI=\begin{pmatrix}A_{11}-t&A_{12}&\cdots&A_{1n}\\A_{21}&A_{22}-t&&\vdots\\\vdots&&\ddots&\\A_{n1}&\cdots&&A_{nn}-t\end{pmatrix}.$$
In $\det(A-tI)$, the only term of degree $n$ in $t$ comes from the product of the $n$ diagonal terms $-t$, so the leading coefficient is $(-1)^n$. By the [[Fundamental Theorem of Algebra]],
$$\chi_A(t)=\prod_{j=1}^n(\lambda_j-t),$$
with $\lambda_1,\dots,\lambda_n\in\mathbb C$ listed with multiplicity.

### Proposition 4.1.2 — Trace and determinant from eigenvalues

Let $A$ be an $n\times n$ real or complex matrix with complex eigenvalues $\lambda_1,\dots,\lambda_n$ (with multiplicity). Then
$$\operatorname{tr}A=\sum_{j=1}^n\lambda_j,\qquad\det A=\prod_{j=1}^n\lambda_j.$$
If $A$ is real, its non-real eigenvalues occur in conjugate pairs.

**Proof.** Throughout, $\chi_A(t)=\det(A-tI)=\prod_{j=1}^n(\lambda_j-t)$.

*Example, $n=2$.* For $A=\begin{pmatrix}A_{11}&A_{12}\\A_{21}&A_{22}\end{pmatrix}$,
$$\begin{aligned}
\det(A-tI)&=(A_{11}-t)(A_{22}-t)-A_{21}A_{12}\\
&=t^2-\underbrace{(A_{11}+A_{22})}_{\operatorname{tr}A}t+\underbrace{(A_{11}A_{22}-A_{12}A_{21})}_{\det A},
\end{aligned}$$
while $(\lambda_1-t)(\lambda_2-t)=\lambda_1\lambda_2-(\lambda_1+\lambda_2)t+t^2$. Comparing coefficients, $\operatorname{tr}A=\lambda_1+\lambda_2$ and $\det A=\lambda_1\lambda_2$.

*Trace (general $n$).* In $A-tI$ the diagonal entries are $A_{ii}-t$, giving the diagonal product $(A_{11}-t)(A_{22}-t)\cdots(A_{nn}-t)$ in the determinant expansion; no other term of the expansion has degree $n-1$ in $t$. To obtain a term of degree $n-1$, pick $A_{11}$ and $(-t)$ from all other factors, or $A_{22}$ and $(-t)$ from all others, and so on:
$$(A_{11}+A_{22}+\dots+A_{nn})(-t)^{n-1}=(-1)^{n-1}\operatorname{tr}A\,t^{n-1}.\tag{1}$$
Similarly, in $\prod_{j=1}^n(\lambda_j-t)=(\lambda_1-t)(\lambda_2-t)\cdots(\lambda_n-t)$, the term in $t^{n-1}$ has coefficient
$$(-1)^{n-1}(\lambda_1+\dots+\lambda_n).\tag{2}$$
Comparing (1) and (2), $\operatorname{tr}A=\sum_{j=1}^n\lambda_j$.

*Determinant.*
$$\det A=\det(A-0I)=\chi_A(0)=\prod_{j=1}^n(\lambda_j-0)=\prod_{j=1}^n\lambda_j.$$

*$A$ real.* Then $\chi_A$ has real coefficients, so $\chi_A(\bar t)=\overline{\chi_A(t)}$, and $\chi_A(\lambda)=0\Rightarrow\chi_A(\bar\lambda)=0$. With multiplicities: write $\chi_A(t)=(t-\lambda)^kq(t)$ with $q(\lambda)\ne0$, so $\lambda$ has multiplicity $k$. Then
$$\chi_A(t)=\overline{\chi_A(\bar t)}=(t-\bar\lambda)^k\,\overline{q(\bar t)},$$
and at $t=\bar\lambda$ the second factor is $\overline{q(\lambda)}\ne0$, so $\bar\lambda$ also has multiplicity $k$. For eigenvectors: $A\mathbf v=\lambda\mathbf v$ gives $A\bar{\mathbf v}=\bar\lambda\bar{\mathbf v}$, since $\bar A=A$.

> [!note] Explanation
> Why no other term has degree $n-1$: any other term of the Leibniz expansion leaves out at least two diagonal entries, so it contains at most $n-2$ factors of the form $(A_{ii}-t)$ and has degree at most $n-2$ in $t$.

**Consequences.**
- $A$ is invertible exactly when $0$ is not an eigenvalue (since $\det A=\prod_j\lambda_j$).
- A real matrix of odd size has at least one real eigenvalue, since the non-real roots come in conjugate pairs.

### 4.1.2 First examples

### Example 4.1.3 — Triangular and diagonal matrices

If $A$ is upper triangular, then $A-tI$ is also upper triangular, so
$$\chi_A(t)=\det\begin{pmatrix}A_{11}-t&A_{12}&\cdots&A_{1n}\\0&A_{22}-t&&\vdots\\\vdots&&\ddots&\\0&\cdots&&A_{nn}-t\end{pmatrix}=\prod_{j=1}^n(A_{jj}-t).$$
So the diagonal entries of $A$ are its eigenvalues, with possible repetitions.

For a diagonal matrix $D=\operatorname{diag}(d_1,\dots,d_n)$, the equation $(D-\lambda I)\mathbf v=\mathbf 0$ reads
$$(d_j-\lambda)v_j=0\qquad\text{for every }j,$$
so the solutions span $\{\mathbf e_j:d_j=\lambda\}$.

### Example 4.1.4 — A complex matrix with real eigenvalues

$$A=\begin{pmatrix}2&i\\-i&2\end{pmatrix},\qquad\chi_A(t)=\det(A-tI)=\det\begin{pmatrix}2-t&i\\-i&2-t\end{pmatrix}=(2-t)^2-1=(t-1)(t-3).$$
So $A\mathbf v_1=\lambda_1\mathbf v_1$ with $\lambda_1=1$, and $A\mathbf v_2=\lambda_2\mathbf v_2$ with $\lambda_2=3$.
- $A\mathbf v_1=\mathbf v_1\iff(A-I)\mathbf v_1=\mathbf 0$, i.e. $\begin{pmatrix}1&i\\-i&1\end{pmatrix}\mathbf v_1=\mathbf 0$, so $\mathbf v_1=\alpha\begin{pmatrix}1\\i\end{pmatrix}$.
- $A\mathbf v_2=3\mathbf v_2\iff\mathbf v_2=\beta\begin{pmatrix}1\\-i\end{pmatrix}$.

> [!note] Explanation
> $A$ is Hermitian ($A^\dagger=A$), which is why its eigenvalues come out real even though its entries are complex. Check: $\operatorname{tr}A=4=1+3$ and $\det A=4-1=3=1\cdot3$, as the Proposition predicts.

**Example 4.1.5 (a shear with too few eigenvectors).** For
$$S=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad\chi_S(t)=(1-t)^2,$$
the only eigenvalue is $1$, and $(S-I)(x,y)^{\mathsf T}=(y,0)^{\mathsf T}=\mathbf 0\iff y=0$. So the eigenvectors are $\alpha(1,0)^{\mathsf T}$, $\alpha\ne0$: a repeated root need not give that many independent eigenvectors.

**Example 4.1.6 (plane rotations and the choice of field).** For the [[Vectors and Matrices - Chapter 3 Matrices#Rotations in the plane|rotation matrix]]
$$R(\theta)=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix},\qquad\chi_{R(\theta)}(t)=t^2-2t\cos\theta+1.$$
Over $\mathbb C$ the roots are $e^{i\theta}$ and $e^{-i\theta}$, with eigenvectors $(1,-i)^{\mathsf T}$ and $(1,i)^{\mathsf T}$.
- If $\theta\notin\pi\mathbb Z$, the roots are distinct and non-real, so there are no real eigenvectors (a quarter-turn has eigenvalues $\pm i$).
- If $\theta\in2\pi\mathbb Z$, $R=I$ and every non-zero vector is an eigenvector with eigenvalue $1$.
- If $\theta\in\pi+2\pi\mathbb Z$, $R=-I$ and every non-zero vector has eigenvalue $-1$.

## 4.2 Similarity and change of basis

### Definition — Change of basis matrix

Let $T$ be a linear map represented by $A$ in the standard basis $\mathcal E=\{\mathbf e_1,\dots,\mathbf e_n\}$, and choose a new basis $\mathcal P=\{\mathbf p_1,\dots,\mathbf p_n\}$. The **change of basis matrix** $P$ has as its columns the coordinates of the new basis vectors in the original basis:
$$\mathbf p_j=\sum_{i=1}^nP_{ij}\mathbf e_i,\qquad P=\begin{pmatrix}|&|&&|\\\mathbf p_1&\mathbf p_2&\cdots&\mathbf p_n\\|&|&&|\end{pmatrix},\qquad(P)_{ij}=P_{ij}.\tag{$*$}$$
Conversely, $\mathbf e_j=\sum_i(P^{-1})_{ij}\mathbf p_i$.

Write a vector $\mathbf v$ in both bases:
$$\mathbf v=\underbrace{\sum_{i=1}^nx_i\mathbf e_i}_{\text{basis }\mathcal E}=\underbrace{\sum_{j=1}^ny_j\mathbf p_j}_{\text{basis }\mathcal P}\overset{(*)}=\sum_{i=1}^n\Big(\sum_{j=1}^nP_{ij}y_j\Big)\mathbf e_i.$$
Comparing coefficients in $\mathcal E$,
$$\mathbf x=P\mathbf y\iff\mathbf y=P^{-1}\mathbf x,\qquad\text{where }\mathbf x=[\mathbf v]_{\mathcal E},\ \mathbf y=[\mathbf v]_{\mathcal P}.$$
So $P$ converts **new coordinates to original coordinates**, and $P^{-1}$ converts **original to new**.

> [!note] Explanation
> The formula for $\mathbf e_j$: substituting $(*)$, $\sum_i(P^{-1})_{ij}\mathbf p_i=\sum_k\big(\sum_iP_{ki}(P^{-1})_{ij}\big)\mathbf e_k=\sum_k(PP^{-1})_{kj}\mathbf e_k=\mathbf e_j$. $P$ is invertible because its columns $\mathbf p_1,\dots,\mathbf p_n$ form a basis.

**Example 4.2.1.** $\mathbf v=(3,1)^T$, with new basis $\mathbf p_1=(1,1)^T=\mathbf e_1+\mathbf e_2$ and $\mathbf p_2=(1,-1)^T=\mathbf e_1-\mathbf e_2$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,scale=0.9]
  \draw[->] (-0.5,0) -- (3.6,0); \draw[->] (0,-0.5) -- (0,2.2);
  \draw[->,very thick,red] (0,0) -- (1,0) node[below] {$e_1$};
  \draw[->,very thick,red] (0,0) -- (0,1) node[left] {$e_2$};
  \draw[->,thick,blue] (0,0) -- (3,1) node[above] {$v$};
  \node at (1.8,-1.9) {original basis $\mathcal{E}$};
  \begin{scope}[xshift=5.5cm]
  \draw[->] (-0.5,0) -- (3.6,0); \draw[->] (0,-1.4) -- (0,2.2);
  \draw[->,very thick,red] (0,0) -- (1,1) node[above left] {$p_1$};
  \draw[->,very thick,red] (0,0) -- (1,-1) node[below right] {$p_2$};
  \draw[->,thick,blue] (0,0) -- (3,1) node[above] {$v$};
  \node at (1.8,-1.9) {new basis $\mathcal{P}$};
  \end{scope}
\end{tikzpicture}
\end{document}
```
*The same vector $\mathbf v$ against the standard basis and against the new basis $\mathbf p_1,\mathbf p_2$.*

Here
$$P=\begin{pmatrix}1&1\\1&-1\end{pmatrix},\qquad\mathbf v=3\mathbf e_1+\mathbf e_2=2\mathbf p_1+\mathbf p_2,\qquad\underbrace{\begin{pmatrix}3\\1\end{pmatrix}}_{[\mathbf v]_{\mathcal E}}=P\underbrace{\begin{pmatrix}2\\1\end{pmatrix}}_{[\mathbf v]_{\mathcal P}}.$$

**The matrix of $T$ in the new basis.** To apply $T$ when the input is in new coordinates, convert to original coordinates, apply $A$, and convert back:
$$\mathbf y\ \xrightarrow{\;P\;}\ \mathbf x=P\mathbf y\ \xrightarrow{\;A\;}\ A\mathbf x=AP\mathbf y\ \xrightarrow{\;P^{-1}\;}\ P^{-1}AP\mathbf y.$$
So
$$[T(\mathbf v)]_{\mathcal P}=B[\mathbf v]_{\mathcal P},\qquad B=P^{-1}AP\iff PB=AP.$$
$A$ and $B$ describe the same map; the $j$th column of $B$ contains the coefficients of $T(\mathbf p_j)$ in the new basis.

### Change between two arbitrary bases

Let $\mathcal B=\{\mathbf b_1,\dots,\mathbf b_n\}$ and $\mathcal C=\{\mathbf c_1,\dots,\mathbf c_n\}$ be bases. The change of basis matrix is defined by
$$\mathbf c_j=\sum_{i=1}^nP_{ij}\mathbf b_i,\qquad P=\begin{pmatrix}|&&|\\{[\mathbf c_1]_{\mathcal B}}&\cdots&{[\mathbf c_n]_{\mathcal B}}\\|&&|\end{pmatrix}:$$
the columns of $P$ are the coordinates of the $\mathbf c_j$ relative to $\mathcal B$. For $\mathbf v\in V$,
$$\mathbf v=\sum_{j=1}^ny_j\mathbf c_j=\sum_{i=1}^n\Big(\sum_{j=1}^nP_{ij}y_j\Big)\mathbf b_i,$$
so
$$[\mathbf v]_{\mathcal B}=P[\mathbf v]_{\mathcal C},\qquad[\mathbf v]_{\mathcal C}=P^{-1}[\mathbf v]_{\mathcal B}.\tag{2}$$

Now represent $\mathcal B$ and $\mathcal C$ in terms of the standard basis $\mathcal E$:
$$S_{\mathcal B}=\begin{pmatrix}|&&|\\\mathbf b_1&\cdots&\mathbf b_n\\|&&|\end{pmatrix},\qquad S_{\mathcal C}=\begin{pmatrix}|&&|\\\mathbf c_1&\cdots&\mathbf c_n\\|&&|\end{pmatrix},\qquad S_{\mathcal B}[\mathbf v]_{\mathcal B}=S_{\mathcal C}[\mathbf v]_{\mathcal C}.\tag{1}$$
Comparing (1) and (2),
$$P=S_{\mathcal B}^{-1}S_{\mathcal C}.$$

> [!note] Explanation
> Both sides of (1) equal $\mathbf v$ in standard coordinates. Substituting (2) into (1) gives $S_{\mathcal B}P[\mathbf v]_{\mathcal C}=S_{\mathcal C}[\mathbf v]_{\mathcal C}$ for every $\mathbf v$, so $S_{\mathcal B}P=S_{\mathcal C}$.

**Example 4.2.2.**
$$\mathcal B=\Big(\underbrace{\begin{pmatrix}1\\1\end{pmatrix}}_{\mathbf b_1},\underbrace{\begin{pmatrix}1\\-1\end{pmatrix}}_{\mathbf b_2}\Big),\qquad\mathcal C=\Big(\underbrace{\begin{pmatrix}2\\0\end{pmatrix}}_{\mathbf c_1},\underbrace{\begin{pmatrix}1\\3\end{pmatrix}}_{\mathbf c_2}\Big).$$
Then $\mathbf c_1=\mathbf b_1+\mathbf b_2$ and $\mathbf c_2=2\mathbf b_1-\mathbf b_2$, so
$$P=\begin{pmatrix}1&2\\1&-1\end{pmatrix}.$$
Take $\mathbf v=(3,3)^T=\mathbf c_1+\mathbf c_2=3\mathbf b_1$: $\mathbf v$ has coordinates $(1,1)^T$ in $\mathcal C$ and $(3,0)^T$ in $\mathcal B$. Indeed
$$P\begin{pmatrix}1\\1\end{pmatrix}=\begin{pmatrix}3\\0\end{pmatrix},$$
and in standard coordinates $\mathbf v=(3,3)^T$.

**Matrices of a map.** If $T:V\to V$ is represented by $A_{\mathcal B}$ in $\mathcal B$ and by $A_{\mathcal C}$ in $\mathcal C$, then
$$[T(\mathbf v)]_{\mathcal C}=P^{-1}A_{\mathcal B}P[\mathbf v]_{\mathcal C},\qquad A_{\mathcal C}=P^{-1}A_{\mathcal B}P.$$

### Definition 4.2.3 — Similar matrices

$A,B\in\mathbb F^{n\times n}$ are **similar** over $\mathbb F$ if $B=P^{-1}AP$ for some invertible $P\in\mathbb F^{n\times n}$.

### Proposition — Similarity is an equivalence relation

Similarity of matrices is reflexive, symmetric and transitive.

**Proof.**
- *Reflexivity:* $I^{-1}AI=A$.
- *Symmetry:* if $A$ is similar to $B$, then $B=P^{-1}AP$, so $A=PBP^{-1}$. With $Q=P^{-1}$ this is $A=Q^{-1}BQ$ ($P,Q$ invertible).
- *Transitivity:* if $A$ is similar to $B$, $B=P^{-1}AP$; if $B$ is similar to $C$, $C=Q^{-1}BQ$. Then
$$C=Q^{-1}BQ=\underbrace{Q^{-1}P^{-1}}_{(PQ)^{-1}}APQ=(PQ)^{-1}A(PQ).$$

## 4.3 Eigenspaces, multiplicity and independence

### Definition — Eigenspace

For $\lambda\in\mathbb F$ an eigenvalue of $A\in\mathbb F^{n\times n}$, define the **eigenspace** associated with $\lambda$:
$$E_\lambda:=\ker(A-\lambda I)\subseteq\mathbb F^n.$$
The non-zero elements of $E_\lambda$ are the eigenvectors of $\lambda$.

### Definition — Algebraic and geometric multiplicity

- The **algebraic multiplicity** $M_\lambda$ of $\lambda$ is the multiplicity of $\lambda$ as a root of $\chi_A$.
- The **geometric multiplicity** of $\lambda$ is the dimension of $E_\lambda$:
$$m_\lambda:=\dim E_\lambda=n-\operatorname{rank}(A-\lambda I).$$

> [!note] Explanation
> The second equality is the rank–nullity theorem applied to $A-\lambda I$: $\dim\ker+\operatorname{rank}=n$.

### Proposition 4.3.2 — Quantities preserved by similarity

Similar matrices have the same characteristic polynomial, trace and determinant. For each eigenvalue, they also have the same algebraic and geometric multiplicities.

**Proof.** If $B=P^{-1}AP$, then
$$B-tI=P^{-1}AP-tP^{-1}P=P^{-1}(A-tI)P,$$
so
$$\underbrace{\det(B-tI)}_{\chi_B(t)}=\det\big(P^{-1}(A-tI)P\big)=\det(P^{-1})\underbrace{\det(A-tI)}_{\chi_A(t)}\det(P)=\chi_A(t).$$

> [!note] Explanation
> The rest follows from $\chi_B=\chi_A$ and $B-\lambda I=P^{-1}(A-\lambda I)P$. The trace and determinant are, up to sign, coefficients of $\chi$ (they are the sum and product of its roots, by the [[#Proposition 4.1.2 — Trace and determinant from eigenvalues|earlier proposition]]), and the algebraic multiplicities are multiplicities of its roots. For the geometric multiplicity: $(B-\lambda I)\mathbf v=\mathbf 0\iff(A-\lambda I)P\mathbf v=\mathbf 0$, so $\mathbf v\mapsto P\mathbf v$ maps $E_\lambda(B)$ bijectively onto $E_\lambda(A)$ ($P$ is invertible), and the two eigenspaces have the same dimension.

**Remark.** The converse is false: equality of the characteristic polynomials does not imply similarity.

**Example ($\mathbb R^{2\times2}$): identity and shear.**
$$I_2=\begin{pmatrix}1&0\\0&1\end{pmatrix},\qquad S_\lambda=\begin{pmatrix}1&\lambda\\0&1\end{pmatrix},\quad\lambda\ne0.$$
Both have characteristic polynomial $(1-t)^2$, but they are not similar: $P^{-1}I_2P=M\Rightarrow M=I_2$ for any invertible $P$.

**Remark.** The sum of the algebraic multiplicities is $n$ over $\mathbb C$, by the [[Fundamental Theorem of Algebra]]; also over $\mathbb R$ if all roots of $\chi_A$ are real.

### Proposition 4.3.3 — Geometric multiplicity is at most algebraic multiplicity

For every eigenvalue $\lambda\in\mathbb F$,
$$1\le m_\lambda\le M_\lambda.$$

**Proof.** Let $r=m_\lambda=\dim E_\lambda$. Since $\lambda$ is an eigenvalue, $E_\lambda$ contains a non-zero vector, so $r\ge1$. We show that $(t-\lambda)^r$ divides $\chi_A$.
1. *Choose a basis starting with the eigenspace.* Take a basis $\mathbf v_1,\dots,\mathbf v_r$ of $E_\lambda$, extend it to a basis $\mathbf v_1,\dots,\mathbf v_n$ of $\mathbb F^n$, and put $P=(\mathbf v_1\ \cdots\ \mathbf v_n)$, $\tilde A=P^{-1}AP$.
2. *The first $r$ columns.* For $j\le r$, $\tilde A\mathbf e_j=P^{-1}A\mathbf v_j=\lambda P^{-1}\mathbf v_j=\lambda\mathbf e_j$. So
$$\tilde A=\begin{pmatrix}\lambda I_r&C\\0&B\end{pmatrix},\qquad C\in\mathbb F^{r\times(n-r)},\ B\in\mathbb F^{(n-r)\times(n-r)}.$$
(If $r=n$, then $\tilde A=\lambda I_n$ and $M_\lambda=n=r$.)
3. *Extract a factor for each of these columns.* Similar matrices have the same characteristic polynomial, so
$$\chi_A(t)=\det\begin{pmatrix}(\lambda-t)I_r&C\\0&B-tI_{n-r}\end{pmatrix}=(\lambda-t)^r\det(B-tI_{n-r}),$$
expanding $r$ times down the first column (each time the only non-zero entry is $\lambda-t$, with sign $(-1)^{1+1}=1$).

So $(t-\lambda)^r$ divides $\chi_A(t)$, and $M_\lambda\ge r=m_\lambda$. The factor $\det(B-tI)$ may contain further factors $t-\lambda$, which is why the inequality can be strict.

### Definition — Defect

The **defect** of an eigenvalue $\lambda$ is
$$\Delta_\lambda:=M_\lambda-m_\lambda\ge0.$$
An eigenvalue with algebraic multiplicity $1$ necessarily has a one-dimensional eigenspace.

### 4.3.1 Independent eigenvectors from different eigenspaces

### Theorem 4.3.4 — Eigenvectors for distinct eigenvalues are independent

Eigenvectors corresponding to distinct eigenvalues are linearly independent. More generally, the union of a basis from each of several distinct eigenspaces is linearly independent.

**Proof (idea, two eigenvectors).** Let $\lambda_1\ne\lambda_2$, and let $\mathbf v_1,\mathbf v_2\ne\mathbf 0$ be eigenvectors associated to $\lambda_1,\lambda_2$ respectively. Suppose $\mathbf v_1,\mathbf v_2$ are linearly dependent:
$$a_1\mathbf v_1+a_2\mathbf v_2=\mathbf 0\qquad\text{for some }a_1,a_2\text{ not both }0.$$
Then $a_2\ne0$ (otherwise $a_1\mathbf v_1=\mathbf 0$ with $a_1\ne0$). Apply $A-\lambda_1I$:
$$(A-\lambda_1I)(a_1\mathbf v_1+a_2\mathbf v_2)=a_2(\lambda_2-\lambda_1)\mathbf v_2=\mathbf 0\ \Rightarrow\ \lambda_1=\lambda_2,$$
a contradiction.

> [!note] Explanation
> For $k$ eigenvectors with distinct eigenvalues, the same idea works by induction on $k$. Take a shortest dependence $\sum_ia_i\mathbf v_i=\mathbf 0$ with every $a_i\ne0$ and apply $A-\lambda_1I$. This kills the $\mathbf v_1$ term and leaves $\sum_{i\ge2}a_i(\lambda_i-\lambda_1)\mathbf v_i=\mathbf 0$, a shorter dependence with non-zero coefficients, which contradicts minimality. For the version with bases: in a dependence among the basis vectors, group the terms by eigenspace. Each group is a vector in $E_{\lambda_i}$, and these vectors sum to $\mathbf 0$. By the first part, every group is $\mathbf 0$, and then each group's coefficients vanish because they come from a basis.

Consequently,
$$\dim\operatorname{span}(\text{all eigenvectors})=\sum_\lambda m_\lambda,$$
and each vector in the span has a unique decomposition as a sum of vectors from the distinct eigenspaces.

### 4.3.2 Examples and geometric interpretations

**Example 4.3.5.**
$$A=\begin{pmatrix}-2&2&-3\\2&1&-6\\-1&-2&0\end{pmatrix},\qquad\chi_A(t)=\det(A-tI)=(5-t)(t+3)^2.$$
- $\lambda=5$: $M_5=1=m_5$. Solving $(A-5I)\mathbf v=\mathbf 0$,
$$\begin{pmatrix}-7&2&-3\\2&-4&-6\\-1&-2&-5\end{pmatrix}\begin{pmatrix}x\\y\\z\end{pmatrix}=\begin{pmatrix}0\\0\\0\end{pmatrix}\ \Rightarrow\ \begin{cases}y=2x,\\x=-z,\end{cases}\qquad E_5=\operatorname{span}\{(1,2,-1)^{\mathsf T}\}.$$
- $\lambda=-3$: $M_{-3}=2$, so $m_{-3}$ is $1$ or $2$. Solving
$$\begin{pmatrix}1&2&-3\\2&4&-6\\-1&-2&3\end{pmatrix}\begin{pmatrix}x\\y\\z\end{pmatrix}=\begin{pmatrix}0\\0\\0\end{pmatrix}\ \Rightarrow\ x+2y-3z=0,$$
$$E_{-3}=\operatorname{span}\{(3,0,1)^{\mathsf T},(-2,1,0)^{\mathsf T}\},$$
so $m_{-3}=2$: the eigenspace is the plane $x+2y-3z=0$.

**Example 4.3.6.**
$$B=\begin{pmatrix}-3&-1&1\\-1&-3&1\\-2&-2&0\end{pmatrix},\qquad\chi_B(t)=-(t+2)^3.$$
For $\lambda=-2$, every row of $B+2I$ reduces to $z=x+y$, so
$$E_{-2}=\operatorname{span}\{(1,0,1)^{\mathsf T},(0,1,1)^{\mathsf T}\},\qquad M_{-2}=3,\ m_{-2}=2,\ \Delta_{-2}=1.$$

**Example 4.3.6 (continued).**
$$J=\begin{pmatrix}4&1&0\\0&4&1\\0&0&4\end{pmatrix},\qquad\chi_J(t)=(4-t)^3.$$
$(J-4I)\mathbf v=\mathbf 0\Rightarrow y=0,\ z=0$, so $E_4=\operatorname{span}\{\mathbf e_1\}$ and
$$M_4=3,\qquad m_4=1,\qquad\Delta_4=2.$$

**Example 4.3.7 (reflection and spatial rotation).**
- *Reflection* $H$ in a plane through $\mathbf 0$ with unit normal $\mathbf n$: $H\mathbf n=-\mathbf n$ and $H\mathbf u=\mathbf u$ for $\mathbf u\perp\mathbf n$. So $E_{-1}=\operatorname{span}\{\mathbf n\}$ and $E_1=\mathbf n^\perp$, and in a basis of $\mathbf n$ and two vectors in the plane, $H$ becomes $\operatorname{diag}(-1,1,1)$.
- *Rotation* through $\theta$ about the axis $\mathbf n$: in an orthonormal basis with first vector along the axis the matrix has blocks $1$ and $R(\theta)$, so $\chi(t)=(1-t)(t^2-2t\cos\theta+1)$. If $\theta\notin\pi\mathbb Z$, the real eigenspace is exactly the axis (eigenvalue $1$), and over $\mathbb C$ the other eigenvalues are $e^{\pm i\theta}$. If $\theta\in\pi+2\pi\mathbb Z$, the perpendicular plane is $E_{-1}$ and the axis is $E_1$. If $\theta\in2\pi\mathbb Z$, the rotation is the identity and $E_1=\mathbb R^3$.

## 4.4 Diagonalisation

### Proposition 4.4.1 — Diagonalisable matrices

For $A\in\mathbb F^{n\times n}$, the following are equivalent:
1. $\mathbb F^n$ has a basis of eigenvectors $\{\mathbf v_1,\dots,\mathbf v_n\}$ of $A$;
2. there is an invertible $P\in\mathbb F^{n\times n}$ such that $P^{-1}AP=D=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$.

If these hold, $A$ is **diagonalisable** over $\mathbb F$.

**Remark.** In
$$D=\begin{pmatrix}\lambda_1&\cdots&0\\\vdots&\ddots&\vdots\\0&\cdots&\lambda_n\end{pmatrix},$$
$\lambda_1,\dots,\lambda_n$ are the eigenvalues of $A$. The order of the columns of $P$ must agree with the order of the corresponding eigenvalues in $D$.

> [!note] Explanation
> $P^{-1}AP=D\iff AP=PD$. The $j$th column of $AP$ is $A\mathbf v_j$ and the $j$th column of $PD$ is $\lambda_j\mathbf v_j$, where $\mathbf v_j$ is the $j$th column of $P$. So $P^{-1}AP=D$ says exactly that each column $\mathbf v_j$ is an eigenvector with eigenvalue $\lambda_j$. $P$ is invertible exactly when its columns form a basis.

### Theorem 4.4.2 — Criterion for diagonalisation

A matrix $A\in\mathbb F^{n\times n}$ is diagonalisable over $\mathbb F$ if and only if $\chi_A$ splits into linear factors over $\mathbb F$ and $m_\lambda=M_\lambda$ for every eigenvalue $\lambda$.

**Remarks.**
- Over $\mathbb C$ the splitting condition is automatic; over $\mathbb R$ we need the roots to be real.
- If $A$ has $n$ distinct eigenvalues, then $A$ is diagonalisable. This is sufficient but not necessary: $I_n$ is diagonal with only the eigenvalue $1$.
- If a diagonalisable matrix $A$ has only one eigenvalue $\lambda$, then $A=\lambda I$.

> [!note] Explanation
> Why the criterion holds: by the [[#Theorem 4.3.4 — Eigenvectors for distinct eigenvalues are independent|theorem above]], joining bases of the eigenspaces gives $\sum_\lambda m_\lambda$ independent eigenvectors. Also $\sum_\lambda m_\lambda\le\sum_\lambda M_\lambda\le n$, with equality throughout exactly when $\chi_A$ splits and $m_\lambda=M_\lambda$ for every $\lambda$. With $n$ distinct eigenvalues, every $M_\lambda=1$, which forces $m_\lambda=1$. With a single eigenvalue, $P^{-1}AP=\lambda I$ gives $A=P(\lambda I)P^{-1}=\lambda I$. So the shear $S_\lambda$ and $J$ above are not diagonalisable, and neither is $B$.

### 4.4.1 Constructing a diagonalising matrix

Given a matrix $A$:
1. Compute the roots of $\chi_A$ and their multiplicities.
2. Solve each of the homogeneous systems $(A-\lambda I)\mathbf v=\mathbf 0$.
3. Count the basis vectors obtained.
4. If there are $n$ vectors, place them in the columns of $P$, and put their corresponding eigenvalues in the same order on the diagonal of $D$.
5. Checking $AP=PD$ verifies the calculation without computing $P^{-1}$.

**Example 4.4.4.** For the matrix $A$ of the [[#4.3.2 Examples and geometric interpretations|first example above]]: $\mathbf v_1=(1,2,-1)^{\mathsf T}$ is an eigenvector associated to $\lambda=5$, and $\mathbf v_2=(-2,1,0)^{\mathsf T}$, $\mathbf v_3=(3,0,1)^{\mathsf T}$ are eigenvectors associated to $\lambda=-3$. So
$$P=\begin{pmatrix}1&-2&3\\2&1&0\\-1&0&1\end{pmatrix},\qquad D=\begin{pmatrix}5&0&0\\0&-3&0\\0&0&-3\end{pmatrix},$$
and $AP=PD$. With
$$P^{-1}=\frac18\begin{pmatrix}1&2&-3\\-2&4&6\\1&2&5\end{pmatrix},\qquad P^{-1}AP=D=\operatorname{diag}(5,-3,-3).$$

**Example 4.4.5 (diagonalising a real rotation over $\mathbb C$).** For $R(\theta)$ of Example 4.1.6, take the eigenvectors as columns:
$$P=\begin{pmatrix}1&1\\-i&i\end{pmatrix},\qquad P^{-1}=\frac12\begin{pmatrix}1&i\\1&-i\end{pmatrix},\qquad P^{-1}R(\theta)P=\operatorname{diag}(e^{i\theta},e^{-i\theta}).$$
This works for every $\theta$. A **real** diagonalisation is possible exactly when $\theta\in\pi\mathbb Z$, i.e. $R(\theta)=\pm I$.

### 4.4.2 Powers and polynomials of a matrix

If $A$ is diagonalisable, $P^{-1}AP=D$, then $A=PDP^{-1}$ and
$$A^2=(PDP^{-1})^2=PDP^{-1}PDP^{-1}=PD^2P^{-1},$$
where
$$D^2=\begin{pmatrix}d_1&&0\\&\ddots&\\0&&d_n\end{pmatrix}\begin{pmatrix}d_1&&0\\&\ddots&\\0&&d_n\end{pmatrix}=\begin{pmatrix}d_1^2&&0\\&\ddots&\\0&&d_n^2\end{pmatrix}.$$
For a polynomial $p(t)=\sum_{j=0}^da_jt^j$, define
$$p(A):=a_0I+a_1A+\dots+a_dA^d.$$
Then
$$p(A)=P\,p(D)\,P^{-1},\qquad p(D)=\begin{pmatrix}p(d_1)&&0\\&\ddots&\\0&&p(d_n)\end{pmatrix}.$$

> [!note] Explanation
> In $A^k=(PDP^{-1})(PDP^{-1})\cdots(PDP^{-1})$ every inner $P^{-1}P$ cancels, leaving $PD^kP^{-1}$; and $D^k=\operatorname{diag}(d_1^k,\dots,d_n^k)$. Adding up the terms of $p$ gives the formula for $p(A)$.

The formula $A^k=PD^kP^{-1}$ also holds for negative integers $k$ when $A$ is invertible. Even without diagonalisation, $A\mathbf v=\lambda\mathbf v$ implies $p(A)\mathbf v=p(\lambda)\mathbf v$, by applying $A$ repeatedly.

**Remark 4.4.6 (functions defined by power series).** Suppose $f(z)=\sum_{k\ge0}a_kz^k$ has [[Vectors and Matrices - Chapter 1 Complex Numbers#Aside — Power series|radius of convergence]] $R$, and $A=PDP^{-1}$ is diagonalisable with $|\lambda_j|<R$ for every eigenvalue. Then
$$f(A):=\sum_{k=0}^\infty a_kA^k=P\operatorname{diag}\big(f(\lambda_1),\dots,f(\lambda_n)\big)P^{-1},$$
by applying the polynomial formula to each partial sum and taking the limit entry by entry. Each eigenvector of $A$ with eigenvalue $\lambda$ is an eigenvector of $f(A)$ with eigenvalue $f(\lambda)$: $f$ is applied to the eigenvalues, not to the entries of $A$. For example, for any diagonalisable $A$,
$$e^A:=\sum_{k=0}^\infty\frac{A^k}{k!}=P\operatorname{diag}\big(e^{\lambda_1},\dots,e^{\lambda_n}\big)P^{-1}.$$

## 4.5 Canonical form and Jordan blocks

- Diagonalisation requires a basis of eigenvectors.
- If there are too few eigenvectors, we can still seek a basis making the matrix "as simple as possible".

### 4.5.1 The complete 2-dimensional case

### Proposition 4.5.1 — Jordan forms in dimension 2

Every complex $2\times2$ matrix is similar to one of
$$1.\ \begin{pmatrix}\lambda_1&0\\0&\lambda_2\end{pmatrix}\ (\lambda_1\ne\lambda_2),\qquad2.\ \begin{pmatrix}\lambda&0\\0&\lambda\end{pmatrix},\qquad3.\ \begin{pmatrix}\lambda&1\\0&\lambda\end{pmatrix}.$$

**Proof.**
1. $\lambda_1\ne\lambda_2\Rightarrow M_{\lambda_1}=M_{\lambda_2}=1\Rightarrow m_{\lambda_1}=m_{\lambda_2}=1$, so $A$ is diagonalisable with $D=\begin{pmatrix}\lambda_1&0\\0&\lambda_2\end{pmatrix}$.
2. Otherwise there is one eigenvalue $\lambda$ with $M_\lambda=2$, and $m_\lambda=1$ or $m_\lambda=2$. If $m_\lambda=2$, then $A$ is diagonalisable with $D=\begin{pmatrix}\lambda&0\\0&\lambda\end{pmatrix}$.
3. If $m_\lambda=1$, take an eigenvector $\mathbf v$ associated with $\lambda$, so $A\mathbf v=\lambda\mathbf v$, and extend it to a basis $\{\mathbf v,\mathbf w\}$. Write $A\mathbf w=\alpha\mathbf v+\beta\mathbf w$. In this basis
$$A\longmapsto\begin{pmatrix}\lambda&\alpha\\0&\beta\end{pmatrix}\ \Rightarrow\ \beta=\lambda,$$
so $A$ becomes $\begin{pmatrix}\lambda&\alpha\\0&\lambda\end{pmatrix}$ with $\alpha\ne0$. Define $\mathbf u=\alpha\mathbf v$. Then $A\mathbf u=\lambda\mathbf u$ and $A\mathbf w=\mathbf u+\lambda\mathbf w$, so
$$A\ \overset{\{\mathbf u,\mathbf w\}}{\longmapsto}\ \begin{pmatrix}\lambda&1\\0&\lambda\end{pmatrix}.$$

> [!note] Explanation
> $\beta=\lambda$ because the matrix in the new basis is similar to $A$, so it has the same characteristic polynomial $(\lambda-t)^2$; for a triangular matrix that polynomial is $(\lambda-t)(\beta-t)$. And $\alpha\ne0$, since $\alpha=0$ would make $A$ diagonalisable, i.e. $m_\lambda=2$.

### 4.5.2 Jordan blocks and chains

### Definition — Jordan block

The **Jordan block** of size $p$ is
$$J_p(\lambda)=\begin{pmatrix}\lambda&1&&0\\&\lambda&\ddots&\\&&\ddots&1\\0&&&\lambda\end{pmatrix},\qquad J_1(\lambda)=\lambda,$$
with $\lambda$ on the diagonal, $1$'s just above it, and $0$ elsewhere.

### Theorem 4.5.2 — Jordan canonical form

Every $A\in\mathbb C^{n\times n}$ is similar to a block diagonal matrix
$$P^{-1}AP=\operatorname{diag}\big(J_{p_1}(\lambda_1),\dots,J_{p_s}(\lambda_s)\big)=\begin{pmatrix}J_{p_1}(\lambda_1)&&0\\&\ddots&\\0&&J_{p_s}(\lambda_s)\end{pmatrix},\qquad p_1+p_2+\dots+p_s=n.$$

Fix one block, with eigenvalue $\lambda$ and size $p$, and let $\{\mathbf v_1,\dots,\mathbf v_p\}$ be the columns of $P$ belonging to it. Then
$$(A-\lambda I)\mathbf v_1=\mathbf 0,\qquad(A-\lambda I)\mathbf v_j=\mathbf v_{j-1}\quad(2\le j\le p).$$
$\mathbf v_2,\dots,\mathbf v_p$ are **generalised eigenvectors**: they are not eigenvectors, but there is a power $k_j$ such that $(A-\lambda I)^{k_j}\mathbf v_j=\mathbf 0$ for every $j$ between $2$ and $p$.

> [!note] Explanation
> The chain relations are the columns of $AP=P\,J_p(\lambda)$ read off one at a time: column $j$ of $J_p(\lambda)$ has $\lambda$ in row $j$ and $1$ in row $j-1$, so $A\mathbf v_j=\lambda\mathbf v_j+\mathbf v_{j-1}$. Applying $A-\lambda I$ repeatedly walks down the chain $\mathbf v_j\mapsto\mathbf v_{j-1}\mapsto\dots\mapsto\mathbf v_1\mapsto\mathbf 0$, so $k_j=j$ works.

The block sizes and eigenvalues are unique up to the order of the blocks, and an eigenvalue may occur in several blocks. The existence theorem is stated without proof; the [[#Proposition 4.5.1 — Jordan forms in dimension 2|argument above]] proves it for $n=2$.

**Chain vectors are independent.** Put $N=A-\lambda I$ and suppose $c_1\mathbf v_1+\dots+c_p\mathbf v_p=\mathbf 0$. Each application of $N$ moves one step down the chain, so $N^{p-1}\mathbf v_j=\mathbf 0$ for $j<p$ while $N^{p-1}\mathbf v_p=\mathbf v_1$. Applying $N^{p-1}$ to the relation gives $c_p\mathbf v_1=\mathbf 0$, so $c_p=0$ (as $\mathbf v_1\ne\mathbf 0$). Then applying $N^{p-2}$ gives $c_{p-1}=0$, and so on down to $c_1=0$. A full collection of chains gives $AP=PJ$.

**Conclusions.**
- The sum of the sizes of the blocks for $\lambda$ is $M_\lambda$.
- The number of blocks for $\lambda$ is $m_\lambda=\dim E_\lambda$.
- $A$ is diagonalisable exactly when every block has size $1$.

**Example.** The matrices
$$J_3(\lambda)=\begin{pmatrix}\lambda&1&0\\0&\lambda&1\\0&0&\lambda\end{pmatrix},\qquad\operatorname{diag}(J_2(\lambda),\lambda)=\begin{pmatrix}\lambda&1&0\\0&\lambda&0\\0&0&\lambda\end{pmatrix},\qquad\lambda I_3=\begin{pmatrix}\lambda&0&0\\0&\lambda&0\\0&0&\lambda\end{pmatrix}$$
all have the same characteristic polynomial $(\lambda-t)^3$, but they are **not similar**.

> [!note] Explanation
> Their geometric multiplicities differ: $m_\lambda=1$, $2$ and $3$ respectively (one eigenvector per block), and similar matrices have the same $m_\lambda$ by the [[#Proposition 4.3.2 — Quantities preserved by similarity|proposition above]].

**Example 4.5.4.** In the standard basis $\{\mathbf e_1,\dots,\mathbf e_6\}$,
$$A=\begin{pmatrix}2&0&1&0&0&0\\0&2&0&1&0&0\\0&0&2&0&1&0\\0&0&0&2&0&0\\0&0&0&0&2&0\\0&0&0&0&0&-1\end{pmatrix}.$$
The eigenvalues are $\{2,-1\}$, with $M_2=5$ and $M_{-1}=1$. To find the blocks of $2$, apply $A-2I$ to the basis vectors:
$$\left.\begin{aligned}(A-2I)\mathbf e_5&=\mathbf e_3\\(A-2I)\mathbf e_3&=\mathbf e_1\\(A-2I)\mathbf e_1&=\mathbf 0\end{aligned}\right\}\text{size }3,\qquad\left.\begin{aligned}(A-2I)\mathbf e_4&=\mathbf e_2\\(A-2I)\mathbf e_2&=\mathbf 0\end{aligned}\right\}\text{size }2.$$
So $P^{-1}AP=\operatorname{diag}\big(J_3(2),J_2(2),J_1(-1)\big)$ with
$$P=\big(\,\mathbf e_1\ \mathbf e_3\ \mathbf e_5\ \big|\ \mathbf e_2\ \mathbf e_4\ \big|\ \mathbf e_6\,\big).$$

**Example 4.5.3 (finding the missing vector).** Let
$$A=\begin{pmatrix}2&1\\-1&4\end{pmatrix},\qquad A-3I=\begin{pmatrix}-1&1\\-1&1\end{pmatrix}.$$
The only eigenvalue is $3$, with eigenspace spanned by $\mathbf v_1=(1,1)^{\mathsf T}$. Taking $\mathbf v_2=(0,1)^{\mathsf T}$ gives $(A-3I)\mathbf v_2=\mathbf v_1$, so
$$P=\begin{pmatrix}1&0\\1&1\end{pmatrix},\qquad P^{-1}AP=\begin{pmatrix}3&1\\0&3\end{pmatrix}.$$
The second column of $P$ is a generalised eigenvector, not an eigenvector.

## 4.6 Hermitian and symmetric matrices

Recall $A^\dagger=\bar A^{\mathsf T}$ and $\langle\mathbf v,\mathbf w\rangle=\mathbf v^\dagger\mathbf w$. $A$ is [[Vectors and Matrices - Chapter 3 Matrices#Definition — Hermitian and anti-Hermitian matrices|Hermitian]] when $A=A^\dagger$; for a real matrix this means $A=A^{\mathsf T}$ (symmetric).

### Theorem 4.6.1 — Eigenvalues of Hermitian matrices

Let $A\in\mathbb C^{n\times n}$ be Hermitian.
- Every eigenvalue of $A$ is real.
- In particular, if $A$ has $n$ distinct eigenvalues, choosing one eigenvector for each gives an orthogonal basis of $\mathbb C^n$.
- If $A$ is real symmetric, each eigenvalue has a non-zero real eigenvector.

**Proof.** Let $A\mathbf v=\lambda\mathbf v$ and $A\mathbf w=\mu\mathbf w$ with $\mathbf v,\mathbf w\ne\mathbf 0$. Evaluate $\mathbf v^\dagger A\mathbf w$ in two ways:
$$\mathbf v^\dagger A\mathbf w=\mathbf v^\dagger(\mu\mathbf w)=\mu\,\mathbf v^\dagger\mathbf w,\qquad\mathbf v^\dagger A\mathbf w=(A\mathbf v)^\dagger\mathbf w=\bar\lambda\,\mathbf v^\dagger\mathbf w,$$
so
$$(\mu-\bar\lambda)\,\mathbf v^\dagger\mathbf w=0.$$
1. Take $\mathbf w=\mathbf v$, so $\mu=\lambda$: then $(\lambda-\bar\lambda)\mathbf v^\dagger\mathbf v=0$. Since $\mathbf v^\dagger\mathbf v=\sum_{j=1}^n|v_j|^2>0$, we get $\lambda=\bar\lambda$, i.e. $\lambda$ is real.
   Now take $\mathbf v\ne\mathbf w$ with $\mu\ne\lambda$. Then $(\mu-\lambda)\mathbf v^\dagger\mathbf w=0$ gives $\mathbf v^\dagger\mathbf w=0$: $\mathbf v$ and $\mathbf w$ are orthogonal.
2. With $n$ distinct eigenvalues $\lambda_1,\dots,\lambda_n$ and eigenvectors $\mathbf v_1,\dots,\mathbf v_n$, we show that $\{\mathbf v_1,\dots,\mathbf v_n\}$ is linearly independent: suppose $\sum_{j=1}^nc_j\mathbf v_j=\mathbf 0$. Multiplying from the left by $\mathbf v_k^\dagger$ ($k=1,\dots,n$),
$$0=\mathbf v_k^\dagger\Big(\sum_{j=1}^nc_j\mathbf v_j\Big)=\sum_{j=1}^nc_j\,\mathbf v_k^\dagger\mathbf v_j=c_k\,\mathbf v_k^\dagger\mathbf v_k\ \Rightarrow\ c_k=0.$$
Repeating for all $k=1,\dots,n$ gives $c_1=\dots=c_n=0$, so $\{\mathbf v_1,\dots,\mathbf v_n\}$ is an orthogonal basis of $\mathbb C^n$.
3. Let $A$ be real symmetric with eigenvalue $\lambda$ (real, by 1) and eigenvector $\mathbf v=\mathbf a+i\mathbf b$, where $\mathbf a,\mathbf b\in\mathbb R^n$. Then
$$A\mathbf a+iA\mathbf b=A\mathbf v=\lambda\mathbf v=\lambda\mathbf a+i\lambda\mathbf b\ \Rightarrow\ A\mathbf a=\lambda\mathbf a,\quad A\mathbf b=\lambda\mathbf b,$$
and since $\mathbf v\ne\mathbf 0$, $\mathbf a$ or $\mathbf b$ is non-zero: that one is a real eigenvector.

> [!note] Explanation
> The second evaluation uses $A=A^\dagger$: $\mathbf v^\dagger A\mathbf w=\mathbf v^\dagger A^\dagger\mathbf w=(A\mathbf v)^\dagger\mathbf w$, and $(\lambda\mathbf v)^\dagger=\bar\lambda\mathbf v^\dagger$. In 3, comparing real and imaginary parts works because $A$ and $\lambda$ are real.

**Remark.** Eigenvectors associated to the same eigenvalue need not be orthogonal.

### Proposition 4.6.2 — Gram–Schmidt orthonormalisation

Every linearly independent set $\{\mathbf w_1,\dots,\mathbf w_k\}$ in a real or complex inner-product space can be replaced by an orthonormal set $\{\mathbf u_1,\dots,\mathbf u_k\}$ with $\operatorname{span}\{\mathbf w_1,\dots,\mathbf w_k\}=\operatorname{span}\{\mathbf u_1,\dots,\mathbf u_k\}$. Define
$$\mathbf u_1=\frac{\mathbf w_1}{\|\mathbf w_1\|},\qquad\mathbf u_2=\frac{\mathbf w_2-\langle\mathbf u_1,\mathbf w_2\rangle\mathbf u_1}{\|\mathbf w_2-\langle\mathbf u_1,\mathbf w_2\rangle\mathbf u_1\|},\qquad\dots,\qquad\mathbf u_k=\frac{\mathbf w_k-\sum_{i=1}^{k-1}\langle\mathbf u_i,\mathbf w_k\rangle\mathbf u_i}{\big\|\mathbf w_k-\sum_{i=1}^{k-1}\langle\mathbf u_i,\mathbf w_k\rangle\mathbf u_i\big\|}.$$

> [!note] Explanation
> At each step, subtracting $\langle\mathbf u_i,\mathbf w_k\rangle\mathbf u_i$ removes the component of $\mathbf w_k$ along each earlier $\mathbf u_i$, so what is left is orthogonal to $\mathbf u_1,\dots,\mathbf u_{k-1}$. It is non-zero because the $\mathbf w$'s are independent, so it can be normalised. This is how an [[Vectors and Matrices - Chapter 2 Vectors#Definition — Orthonormal basis|orthonormal basis]] can be chosen inside each eigenspace in the next theorem.

### Theorem 4.6.3 — Spectral theorem

Every Hermitian matrix $A\in\mathbb C^{n\times n}$ has an orthonormal basis of eigenvectors. Equivalently, there is a unitary matrix $U$ such that
$$U^\dagger AU=D=\operatorname{diag}(\lambda_1,\dots,\lambda_n),\qquad\lambda_j\in\mathbb R.$$
For a real symmetric matrix, the eigenbasis can be chosen real, giving an orthogonal matrix $Q$ with
$$Q^{\mathsf T}AQ=D.$$

**Proof.** Induction on $n$; the case $n=1$ is immediate. The characteristic polynomial has a complex root, so choose a unit eigenvector $\mathbf u$ with (real) eigenvalue $\lambda$, and let
$$W=\{\mathbf w:\langle\mathbf u,\mathbf w\rangle=0\}.$$
Every vector decomposes uniquely as $\mathbf x=\langle\mathbf u,\mathbf x\rangle\mathbf u+\mathbf w$ with $\mathbf w\in W$, so $\dim W=n-1$. For $\mathbf w\in W$,
$$\langle\mathbf u,A\mathbf w\rangle=\langle A\mathbf u,\mathbf w\rangle=\lambda\langle\mathbf u,\mathbf w\rangle=0,$$
so $A$ maps $W$ into itself ($W$ is an **invariant subspace**). In an orthonormal basis of $W$ (Gram–Schmidt) the restriction of $A$ to $W$ has a Hermitian matrix, so by induction $W$ has an orthonormal eigenbasis; adjoining $\mathbf u$ gives one for $\mathbb C^n$. For real symmetric $A$, the [[#Theorem 4.6.1 — Eigenvalues of Hermitian matrices|previous theorem]] gives a real $\mathbf u$, and the same argument runs in the real orthogonal complement. Finally, a matrix with orthonormal columns is unitary (orthogonal in the real case), so $U^{-1}=U^\dagger$ and the matrix identities follow from the [[#Proposition 4.4.1 — Diagonalisable matrices|diagonalisation criterion]].

**Remarks.**
- The induction shows that the eigenvectors span the whole space even when eigenvalues repeat; orthogonality alone would not prove this. In particular, every defect of a Hermitian matrix is zero.
- Conversely, if $A=UDU^\dagger$ with $U$ unitary and $D$ real diagonal, then $A^\dagger=UD^\dagger U^\dagger=A$.
- **Spectral decomposition.** If $\mathbf u_j$ are the columns of $U$, then
$$A=\sum_{j=1}^n\lambda_j\mathbf u_j\mathbf u_j^\dagger,\qquad I=\sum_{j=1}^n\mathbf u_j\mathbf u_j^\dagger,$$
where each $\mathbf u_j\mathbf u_j^\dagger$ projects onto the direction of $\mathbf u_j$ (check both sides on the orthonormal basis $\mathbf u_k$).

**Example 4.6.4 (a unitary diagonalisation).** For the Hermitian matrix of the [[#Example 4.1.4 — A complex matrix with real eigenvalues|complex example]], normalising its orthogonal eigenvectors gives
$$U=\frac1{\sqrt2}\begin{pmatrix}1&1\\i&-i\end{pmatrix},\qquad U^\dagger U=I,\qquad U^\dagger AU=\begin{pmatrix}1&0\\0&3\end{pmatrix}.$$
The eigenvectors are complex although both eigenvalues are real.

## 4.7 Quadratic forms and principal axes

### Definition 4.7.1 — Quadratic form

A **quadratic form** on $\mathbb R^n$ is a function
$$q(\mathbf x)=\mathbf x^{\mathsf T}A\mathbf x=\sum_iA_{ii}x_i^2+2\sum_{i<j}A_{ij}x_ix_j,$$
where $\mathbf x=(x_1,\dots,x_n)$ and $A=(A_{ij})$ is a real symmetric matrix.

The factor $2$ matters: the coefficient of $x_ix_j$ is $2A_{ij}$. Any real matrix $M$ defines the same form as its symmetric part $\frac12(M+M^{\mathsf T})$, since $\mathbf x^{\mathsf T}(M-M^{\mathsf T})\mathbf x=0$ (this scalar equals its own transpose, which is its negative). So restricting to symmetric matrices loses no quadratic forms.

### Principal axes

By the spectral theorem, choose an orthogonal matrix $Q=(\mathbf u_1\ \cdots\ \mathbf u_n)$ (columns the orthonormal eigenvectors) so that $Q^{\mathsf T}AQ=D$. Set coordinates $\mathbf y=Q^{\mathsf T}\mathbf x$, or $\mathbf x=Q\mathbf y$. Then
$$q(\mathbf x)=\mathbf x^{\mathsf T}A\mathbf x=\mathbf x^{\mathsf T}QDQ^{\mathsf T}\mathbf x=\mathbf y^{\mathsf T}D\mathbf y=\sum_{j=1}^n\lambda_jy_j^2,\qquad y_j=\mathbf u_j\cdot\mathbf x.$$
The eigenvector directions are the **principal axes**. Since
$$\mathbf x=\sum_jx_j\mathbf e_j=\sum_jy_j\mathbf u_j\ \Rightarrow\ \|\mathbf x\|^2=\sum_jx_j^2=\sum_jy_j^2,$$
the new coordinates measure lengths in the same way.

| Type (quadratic form $\leftrightarrow$ matrix) | Eigenvalue signs |
| --- | --- |
| positive definite | $\lambda_j>0$ for all $j$ |
| positive semidefinite | $\lambda_j\ge0$ for all $j$ |
| negative definite | $\lambda_j<0$ for all $j$ |
| negative semidefinite | $\lambda_j\le0$ for all $j$ |
| indefinite | at least one positive and one negative eigenvalue |

When eigenvalues repeat, any orthonormal basis of the eigenspace supplies principal axes. For a general invertible change $\mathbf x=S\mathbf y$ the form has matrix $S^{\mathsf T}AS$, a **congruence transformation**; it agrees with the similarity $S^{-1}AS$ when $S$ is orthogonal, but not in general. The eigenvalue tests above follow from $q=\sum_j\lambda_jy_j^2$, and conversely $q(\mathbf u_j)=\lambda_j$. The same holds for a Hermitian form $\mathbf z^\dagger A\mathbf z=\sum_j\lambda_j|w_j|^2$ with $\mathbf w=U^\dagger\mathbf z$.

### Examples in 2D and 3D

**Example 4.7.2.** $A=\begin{pmatrix}\alpha&\beta\\\beta&\alpha\end{pmatrix}$, $q(\mathbf x)=\alpha x_1^2+2\beta x_1x_2+\alpha x_2^2$. The eigenvalues are
$$\alpha+\beta\ \text{ with }\ \mathbf u_1=\tfrac1{\sqrt2}\begin{pmatrix}1\\1\end{pmatrix},\qquad\alpha-\beta\ \text{ with }\ \mathbf u_2=\tfrac1{\sqrt2}\begin{pmatrix}-1\\1\end{pmatrix}.$$
Then
$$\begin{pmatrix}y_1\\y_2\end{pmatrix}=\begin{pmatrix}\frac1{\sqrt2}&\frac1{\sqrt2}\\-\frac1{\sqrt2}&\frac1{\sqrt2}\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}\ \Rightarrow\ y_1=\frac{x_1+x_2}{\sqrt2},\quad y_2=\frac{-x_1+x_2}{\sqrt2},$$
and
$$q(\mathbf x)=(\alpha+\beta)y_1^2+(\alpha-\beta)y_2^2.$$
- $\alpha=\frac32$, $\beta=-\frac12$ $\Rightarrow$ $q(\mathbf x)=y_1^2+2y_2^2$. Taking $q(\mathbf x)=1$ gives an ellipse with semi-axes $1$ and $\frac1{\sqrt2}$.
- $\alpha=-\frac12$, $\beta=\frac32$ $\Rightarrow$ $q(\mathbf x)=y_1^2-2y_2^2$. Taking $q(\mathbf x)=1$ gives a hyperbola with asymptotes $y_1=\pm\sqrt2\,y_2$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,scale=1.1]
  \draw[->] (-1.7,0) -- (1.8,0) node[right] {$x_1$};
  \draw[->] (0,-1.7) -- (0,1.8) node[above] {$x_2$};
  \draw[blue,->] (-1.2,-1.2) -- (1.3,1.3) node[above right] {$y_1$};
  \draw[blue,->] (1.2,-1.2) -- (-1.3,1.3) node[above left] {$y_2$};
  \draw[red,thick,rotate=45] (0,0) ellipse (1 and 0.707);
  \node at (0.1,-2.1) {\small $y_1^2+2y_2^2=1$};
  \begin{scope}[xshift=5cm]
  \draw[->] (-1.9,0) -- (1.9,0) node[right] {$x_1$};
  \draw[->] (0,-1.9) -- (0,1.9) node[above] {$x_2$};
  \draw[blue,->] (-1.4,-1.4) -- (1.5,1.5) node[above right] {$y_1$};
  \draw[blue,->] (1.4,-1.4) -- (-1.5,1.5) node[above left] {$y_2$};
  \begin{scope}[rotate=45]
    \draw[red,thick,domain=-1.05:1.05,samples=40] plot ({cosh(\x)},{sinh(\x)/sqrt(2)});
    \draw[red,thick,domain=-1.05:1.05,samples=40] plot ({-cosh(\x)},{sinh(\x)/sqrt(2)});
    \draw[gray,dashed] (-1.9,-1.34) -- (1.9,1.34); \draw[gray,dashed] (-1.9,1.34) -- (1.9,-1.34);
  \end{scope}
  \node at (1.1,-2.2) {\small $y_1^2-2y_2^2=1$};
  \end{scope}
\end{tikzpicture}
\end{document}
```
*The level set $q(\mathbf x)=1$ in the two cases, drawn against the principal axes $y_1,y_2$ (the diagonals). Left: an ellipse with semi-axes $1$ along $y_1$ and $\frac1{\sqrt2}$ along $y_2$. Right: a hyperbola crossing the $y_1$-axis at $\pm1$, with asymptotes $y_1=\pm\sqrt2\,y_2$ (dashed).*

**Example 4.7.3.** Let $\lambda_1,\lambda_2,\lambda_3>0$ and $\mathbf x=(x_1,x_2,x_3)^{\mathsf T}\in\mathbb R^3$, with
$$q(\mathbf x)=\frac{\lambda_1+\lambda_2}2(x_1^2+x_2^2)+(\lambda_1-\lambda_2)x_1x_2+\lambda_3x_3^2.$$
With $y_1=\frac{x_1+x_2}{\sqrt2}$, $y_2=\frac{-x_1+x_2}{\sqrt2}$, $y_3=x_3$, the surface $q(\mathbf x)=1$ becomes
$$\lambda_1y_1^2+\lambda_2y_2^2+\lambda_3y_3^2=1,$$
an ellipsoid with semi-axes $\frac1{\sqrt{\lambda_1}},\frac1{\sqrt{\lambda_2}},\frac1{\sqrt{\lambda_3}}$ along the $y_1$, $y_2$, $y_3$ axes.

**Example 4.7.4.**
$$A=\begin{pmatrix}0&1&1\\1&0&1\\1&1&0\end{pmatrix},\qquad q(\mathbf x)=2x_1x_2+2x_2x_3+2x_1x_3.$$
The eigenvalues are $-1$ (multiplicity $2$) and $2$, with orthonormal eigenvectors
$$\mathbf u_1=\tfrac1{\sqrt2}(1,-1,0)^{\mathsf T},\qquad\mathbf u_2=\tfrac1{\sqrt6}(1,1,-2)^{\mathsf T},\qquad\mathbf u_3=\tfrac1{\sqrt3}(1,1,1)^{\mathsf T},$$
so $q(\mathbf x)=-y_1^2-y_2^2+2y_3^2$.
- $q(\mathbf x)=1$ $\Rightarrow$ hyperboloid of two sheets.
- $q(\mathbf x)=-1$ $\Rightarrow$ connected hyperboloid of one sheet.
- $q(\mathbf x)=0$ $\Rightarrow$ double cone.

> [!note] Explanation
> $\mathbf u_1,\mathbf u_2$ span the $(-1)$-eigenspace (the plane $x_1+x_2+x_3=0$) and were chosen orthonormal inside it, as Gram–Schmidt allows. For $q=1$: $2y_3^2=1+y_1^2+y_2^2\ge1$, so $|y_3|\ge\frac1{\sqrt2}$ and the surface has two separate pieces. For $q=-1$: $y_1^2+y_2^2=1+2y_3^2$, a circle for every $y_3$, which forms one connected tube.

### 4.7.4 Application to stationary points (non-examinable)

Let $f:\mathbb R^n\to\mathbb R$ be twice continuously differentiable near a stationary point $\mathbf a$ ($\nabla f(\mathbf a)=\mathbf 0$), with [[Differential Equations - Chapter 6 Multivariate Functions Applications|Hessian]] $H_{ij}=\dfrac{\partial^2f}{\partial x_i\partial x_j}(\mathbf a)$. Taylor's theorem gives
$$f(\mathbf a+\mathbf h)=f(\mathbf a)+\tfrac12\mathbf h^{\mathsf T}H\mathbf h+o(\|\mathbf h\|^2),$$
so the quadratic form has matrix $\frac12H$. Its principal axes give the second-derivative test:
- all eigenvalues of $H$ positive: strict local minimum;
- all negative: strict local maximum;
- both signs: saddle point.

If $H$ is semidefinite with a zero eigenvalue the test is inconclusive: $x^2+y^4$ and $x^2-y^4$ both have Hessian $\operatorname{diag}(2,0)$ at the origin, but the first has a strict minimum and the second a saddle. For $2\times2$ Hessians, $\det H>0,\ \operatorname{tr}H>0$ gives a minimum; $\det H>0,\ \operatorname{tr}H<0$ a maximum; $\det H<0$ a saddle; $\det H=0$ is inconclusive.

> [!note] Explanation
> In the positive case let $\mu>0$ be the smallest eigenvalue, so $\mathbf h^{\mathsf T}H\mathbf h\ge\mu\|\mathbf h\|^2$. For small $\mathbf h\ne\mathbf 0$ the remainder is at most $\mu\|\mathbf h\|^2/4$ in size, so $f(\mathbf a+\mathbf h)>f(\mathbf a)$. The $2\times2$ table holds because $\det H$ and $\operatorname{tr}H$ are the product and sum of the two real eigenvalues.

## 4.8 The Cayley–Hamilton theorem

### Theorem 4.8.1 — Cayley–Hamilton

Let $A\in\mathbb F^{n\times n}$ with
$$\chi_A(t)=\det(A-tI)=\sum_{j=0}^nc_jt^j.$$
Then $A$ satisfies its own characteristic polynomial:
$$\chi_A(A)=c_0I+c_1A+\dots+c_nA^n=0.$$

**Proof (two cases).**

*Case $2\times2$.* For $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$,
$$\chi_A(t)=\det\begin{pmatrix}a-t&b\\c&d-t\end{pmatrix}=t^2-\underbrace{(a+d)}_{\operatorname{tr}A}t+\underbrace{(ad-bc)}_{\det A},$$
and
$$\chi_A(A)=A^2-(a+d)A+(ad-bc)I=0.$$

*Case diagonalisable.* Write $A=PDP^{-1}$ with $D=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$. For each integer $r\ge1$, $A^r=(PDP^{-1})^r=PD^rP^{-1}$, so
$$\chi_A(A)=\sum_{r=0}^nc_rA^r=\sum_{r=0}^nc_rPD^rP^{-1}=P\Big(\underbrace{\sum_{r=0}^nc_rD^r}_{\chi_A(D)}\Big)P^{-1}\ \Rightarrow\ \chi_A(A)=P\,\chi_A(D)\,P^{-1}.$$
Since $D$ is diagonal, $\chi_A(D)=\operatorname{diag}\big(\chi_A(\lambda_1),\dots,\chi_A(\lambda_n)\big)$. Since $\lambda_1,\dots,\lambda_n$ are roots of $\chi_A(t)$, $\chi_A(\lambda_1)=\dots=\chi_A(\lambda_n)=0$. So $\chi_A(D)=0$, and hence $\chi_A(A)=0$.

> [!note] Explanation
> The $2\times2$ case can be checked directly: $A^2=\begin{pmatrix}a^2+bc&b(a+d)\\c(a+d)&d^2+bc\end{pmatrix}$, and subtracting $(a+d)A$ leaves $\begin{pmatrix}bc-ad&0\\0&bc-ad\end{pmatrix}=-(ad-bc)I$. The handwritten lecture proves only these two cases; the general proof follows.

**Proof for an arbitrary square matrix (non-examinable).** By the [[Vectors and Matrices - Chapter 3 Matrices#Definition — Adjugate|adjugate identity]],
$$\operatorname{adj}(A-tI)\,(A-tI)=\chi_A(t)I.$$
Each entry of $\operatorname{adj}(A-tI)$ is a determinant of size $n-1$, so a polynomial of degree at most $n-1$ in $t$: write $\operatorname{adj}(A-tI)=\sum_{j=0}^{n-1}B_jt^j$ with constant matrices $B_j$. Comparing coefficients of $t^j$,
$$c_0I=B_0A,\qquad c_jI=B_jA-B_{j-1}\ \ (1\le j\le n-1),\qquad c_nI=-B_{n-1}.$$
Multiply the equation for $c_jI$ on the right by $A^j$ and add:
$$\sum_{j=0}^nc_jA^j=B_0A+\sum_{j=1}^{n-1}\big(B_jA^{j+1}-B_{j-1}A^j\big)-B_{n-1}A^n=0,$$
since the sum telescopes. No diagonalisability is needed.

**Reducing powers and finding inverses (non-examinable).** Since $c_n=(-1)^n\ne0$, Cayley–Hamilton writes $A^n$ as a combination of $I,A,\dots,A^{n-1}$, and hence every higher power too. More generally, if $p=q\chi_A+r$ with $\deg r<n$, then $p(A)=r(A)$. If $A$ is invertible, $c_0=\det A\ne0$, and multiplying $\chi_A(A)=0$ by $A^{-1}$ gives
$$A^{-1}=-\frac1{c_0}\big(c_1I+c_2A+\dots+c_nA^{n-1}\big);\qquad\text{for }2\times2:\quad A^{-1}=\frac{(\operatorname{tr}A)I-A}{\det A}.$$

**Example 4.8.2 (Cayley–Hamilton without diagonalisation).** For $S=\begin{pmatrix}1&1\\0&1\end{pmatrix}$, $\chi_S(t)=(1-t)^2$ gives $S^2-2S+I=0$. So $N=S-I$ has $N^2=0$, and the binomial expansion gives
$$S^k=(I+N)^k=I+kN=\begin{pmatrix}1&k\\0&1\end{pmatrix}\quad(k\ge0),\qquad S^{-1}=2I-S=\begin{pmatrix}1&-1\\0&1\end{pmatrix},$$
although $S$ has no basis of eigenvectors.

## 4.9 Changing basis in general

Let $T:V\to W$ be a linear map between vector spaces, with $\dim V=n$ and $\dim W=m$.

|  | Original bases | New bases |
| --- | --- | --- |
| $V$ | $\mathcal E=\{\mathbf e_1,\dots,\mathbf e_n\}$ | $\mathcal P=\{\mathbf p_1,\dots,\mathbf p_n\}$ |
| $W$ | $\mathcal F=\{\mathbf f_1,\dots,\mathbf f_m\}$ | $\mathcal Q=\{\mathbf q_1,\dots,\mathbf q_m\}$ |

Change bases from $\mathcal E$ to $\mathcal P$ and from $\mathcal F$ to $\mathcal Q$:
$$\mathbf p_j=\sum_{i=1}^nP_{ij}\mathbf e_i,\qquad\mathbf q_b=\sum_{a=1}^mQ_{ab}\mathbf f_a,\qquad P=\big(\cdots\ \mathbf p_j\ \cdots\big),\quad Q=\big(\cdots\ \mathbf q_b\ \cdots\big).$$
For $\mathbf x\in V$ and $\mathbf y\in W$,
$$[\mathbf x]_{\mathcal E}=P[\mathbf x]_{\mathcal P},\qquad[\mathbf y]_{\mathcal F}=Q[\mathbf y]_{\mathcal Q},$$
i.e. in coordinates $x_i=P_{ij}x'_j$ and $y_a=Q_{ab}y'_b$ (summing over repeated indices).

### Proposition 4.9.1 — General change of basis formula

For a linear map $T:V\to W$, with $P$ and $Q$ constructed as above, if $A=[T]_{\mathcal F\leftarrow\mathcal E}$ and $A'=[T]_{\mathcal Q\leftarrow\mathcal P}$, then
$$A'=Q^{-1}AP.$$

**Proof.** For $\mathbf x\in V$, follow the square

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex]
  \node (a) at (0,1.8) {$[x]_{P}$}; \node (b) at (4,1.8) {$[T(x)]_{Q}$};
  \node (c) at (0,0) {$[x]_{E}$}; \node (d) at (4,0) {$[T(x)]_{F}$};
  \draw[->] (a) -- node[above] {\small $A'$ (new bases)} (b);
  \draw[->] (a) -- node[left] {\small $P$ (converts input)} (c);
  \draw[->] (c) -- node[below] {\small $A$ (original bases)} (d);
  \draw[->] (d) -- node[right] {\small $Q^{-1}$ (converts output)} (b);
\end{tikzpicture}
\end{document}
```
*Going across the top in new coordinates equals going down, across in original coordinates, and back up.*

$$[T(\mathbf x)]_{\mathcal Q}=Q^{-1}[T(\mathbf x)]_{\mathcal F}=Q^{-1}A[\mathbf x]_{\mathcal E}=Q^{-1}AP[\mathbf x]_{\mathcal P}.$$

**Example 4.9.2.** $\dim V=2$, $\dim W=3$, $\mathcal E=\{\mathbf e_1,\mathbf e_2\}$, $\mathcal F=\{\mathbf f_1,\mathbf f_2,\mathbf f_3\}$, $\mathcal P=\{\mathbf p_1,\mathbf p_2\}$, $\mathcal Q=\{\mathbf q_1,\mathbf q_2,\mathbf q_3\}$. Let $T:V\to W$ with
$$T(\mathbf e_1)=\mathbf f_1+2\mathbf f_2-\mathbf f_3,\qquad T(\mathbf e_2)=-\mathbf f_1+2\mathbf f_2+\mathbf f_3,\qquad A=\begin{pmatrix}1&-1\\2&2\\-1&1\end{pmatrix}.$$
Take $\mathbf p_1=\mathbf e_1-\mathbf e_2$, $\mathbf p_2=\mathbf e_1+\mathbf e_2$, and $\mathbf q_1=\mathbf f_1-\mathbf f_3$, $\mathbf q_2=\mathbf f_2$, $\mathbf q_3=\mathbf f_1+\mathbf f_3$. Then
$$P=\begin{pmatrix}1&1\\-1&1\end{pmatrix},\qquad Q=\begin{pmatrix}1&0&1\\0&1&0\\-1&0&1\end{pmatrix}\ \Rightarrow\ Q^{-1}=\begin{pmatrix}\frac12&0&-\frac12\\0&1&0\\\frac12&0&\frac12\end{pmatrix},$$
$$AP=\begin{pmatrix}2&0\\0&4\\-2&0\end{pmatrix},\qquad A'=Q^{-1}AP=\begin{pmatrix}2&0\\0&4\\0&0\end{pmatrix}.$$
So $T(\mathbf p_1)=2\mathbf q_1$ and $T(\mathbf p_2)=4\mathbf q_2$. The zero third row says that the image lies in $\operatorname{span}\{\mathbf q_1,\mathbf q_2\}$. For $\mathbf x=\mathbf p_1+2\mathbf p_2$: $[\mathbf x]_{\mathcal P}=(1,2)^{\mathsf T}$, $[\mathbf x]_{\mathcal E}=P(1,2)^{\mathsf T}=(3,1)^{\mathsf T}$, $A(3,1)^{\mathsf T}=(2,8,-2)^{\mathsf T}=[T(\mathbf x)]_{\mathcal F}$, and $Q^{-1}(2,8,-2)^{\mathsf T}=(2,8,0)^{\mathsf T}=A'(1,2)^{\mathsf T}$.

**Example 4.9.3 (changing only the input or only the output basis).** With the same map and bases:
- changing only the input basis ($Q=I_3$) gives $[T]_{\mathcal F\leftarrow\mathcal P}=AP$, whose first column says $T(\mathbf p_1)=2\mathbf f_1-2\mathbf f_3$;
- changing only the output basis ($P=I_2$) gives $[T]_{\mathcal Q\leftarrow\mathcal E}=Q^{-1}A=\begin{pmatrix}1&-1\\2&2\\0&0\end{pmatrix}$, whose first column says $T(\mathbf e_1)=\mathbf q_1+2\mathbf q_2$.

So changing the input basis acts on the right of $A$, and changing the output basis acts on the left.

**Example 4.9.4 (the same basis on both sides: an eigenbasis).** For $A=\begin{pmatrix}2&i\\-i&2\end{pmatrix}$ on $\mathbb C^2$ with eigenvectors $\mathbf v_1=(1,i)^{\mathsf T}$ ($A\mathbf v_1=\mathbf v_1$) and $\mathbf v_2=(1,-i)^{\mathsf T}$ ($A\mathbf v_2=3\mathbf v_2$), take $\mathcal P=\mathcal Q=(\mathbf v_1,\mathbf v_2)$:
$$P=Q=\begin{pmatrix}1&1\\i&-i\end{pmatrix},\qquad P^{-1}=\frac12\begin{pmatrix}1&-i\\1&i\end{pmatrix},\qquad A'=P^{-1}AP=\frac12\begin{pmatrix}1&-i\\1&i\end{pmatrix}\begin{pmatrix}1&3\\i&-3i\end{pmatrix}=\begin{pmatrix}1&0\\0&3\end{pmatrix}.$$
An input $a\mathbf v_1+b\mathbf v_2$ goes to $a\mathbf v_1+3b\mathbf v_2$, so its coordinates change from $(a,b)$ to $(a,3b)$. In general, for an eigenbasis $P^{-1}AP=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$, recovering [[#4.4 Diagonalisation|diagonalisation]].

> [!note] Explanation
> This generalises the [[#Definition — Change of basis matrix|square case]] $B=P^{-1}AP$, where $V=W$ and the same change of basis is used on both sides ($Q=P$). Here the input and output spaces get their own changes of basis. Expanding $T(\mathbf p_j)$ in the original output basis gives the check $AP=QA'$. With independent changes of input and output bases, $Q^{-1}AP$ need not have the same eigenvalues as $A$ (even if $m=n$), but it has the same rank.

## 4.10 Quadrics and conics

### Definition — Quadric

A **quadric** in $\mathbb R^n$ is the set of points satisfying
$$Q(\mathbf x)=\mathbf x^{\mathsf T}A\mathbf x+\mathbf b^{\mathsf T}\mathbf x+c=0,$$
where $A$ is a real (symmetric) $n\times n$ matrix, $\mathbf b\in\mathbb R^n$ and $c\in\mathbb R$. In coordinates,
$$Q(\mathbf x)=\sum_{i,j}A_{ij}x_ix_j+\sum_ib_ix_i+c=0.$$
If $A$ is invertible, set $\mathbf y:=\mathbf x+\frac12A^{-1}\mathbf b$, and write $F(\mathbf y)=\mathbf y^{\mathsf T}A\mathbf y$ (a [[#Definition 4.7.1 — Quadratic form|quadratic form]]). Then
$$Q(\mathbf x)=0\iff F(\mathbf y)=k,\qquad k=\tfrac14\mathbf b^{\mathsf T}A^{-1}\mathbf b-c.$$

> [!note] Explanation
> Expanding with $A$ symmetric: $\mathbf y^{\mathsf T}A\mathbf y=\mathbf x^{\mathsf T}A\mathbf x+\mathbf b^{\mathsf T}\mathbf x+\frac14\mathbf b^{\mathsf T}A^{-1}\mathbf b$, which is $Q(\mathbf x)-c+\frac14\mathbf b^{\mathsf T}A^{-1}\mathbf b$. Shifting the origin like this "completes the square" and removes the linear term.

### Classification of conics

A quadric in $\mathbb R^2$ is called a **conic**:
$$Q(x,y)=A_{11}x^2+2A_{12}xy+A_{22}y^2+b_1x+b_2y+c=0,\qquad A=\begin{pmatrix}A_{11}&A_{12}\\A_{21}&A_{22}\end{pmatrix}.$$
In principal-axis coordinates $(u,v)$ the quadratic part becomes $\lambda_1u^2+\lambda_2v^2$.

**$\operatorname{rank}A=2$** ($\det A\ne0$). The equation reduces to $\lambda_1u^2+\lambda_2v^2=k$. Multiplying by $-1$ if necessary, take both eigenvalues positive when they have the same sign, and $\lambda_1>0>\lambda_2$ otherwise. For an ellipse the semi-axis in direction $j$ is $\sqrt{k/\lambda_j}$ (equal eigenvalues give a circle). For the hyperbola, the sign of $k$ decides which axis meets the branches, and at $k=0$ the equation factors into the two lines $v=\pm\sqrt{\lambda_1/(-\lambda_2)}\,u$.

| | $k>0$ | $k=0$ | $k<0$ |
| --- | --- | --- | --- |
| $\lambda_1,\lambda_2>0$ | ellipse | one point | empty set |
| $\lambda_1>0>\lambda_2$ | hyperbola along $u$ | two intersecting lines | hyperbola along $v$ |

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,scale=0.55]
  \foreach \c/\t in {0/{$k>0$},4.5/{$k=0$},9/{$k<0$}} {
    \node at (\c,4.4) {\small \t};
    \draw[->] (\c-1.6,2.2) -- (\c+1.6,2.2); \draw[->] (\c,1.0) -- (\c,3.5);
    \draw[->] (\c-1.6,-1.4) -- (\c+1.6,-1.4); \draw[->] (\c,-2.7) -- (\c,-0.1);
  }
  \node[left] at (-2,2.2) {\small $\lambda_1,\lambda_2>0$};
  \node[left] at (-2,-1.4) {\small $\lambda_1>0>\lambda_2$};
  \draw[blue,thick] (0,2.2) ellipse (1.0 and 0.6);
  \fill[blue] (4.5,2.2) circle (3pt);
  \node[red] at (9,1.3) {\scriptsize empty};
  \draw[blue,thick,domain=-1:1,samples=30] plot ({0.55*cosh(\x)},{-1.4+0.6*sinh(\x)});
  \draw[blue,thick,domain=-1:1,samples=30] plot ({-0.55*cosh(\x)},{-1.4+0.6*sinh(\x)});
  \draw[blue,thick] (3.4,-2.5) -- (5.6,-0.3); \draw[blue,thick] (3.4,-0.3) -- (5.6,-2.5);
  \draw[blue,thick,domain=-1.1:1.1,samples=30] plot ({9+0.6*sinh(\x)},{-1.4+0.55*cosh(\x)});
  \draw[blue,thick,domain=-1.1:1.1,samples=30] plot ({9+0.6*sinh(\x)},{-1.4-0.55*cosh(\x)});
\end{tikzpicture}
\end{document}
```
*The six rank-2 cases of $\lambda_1u^2+\lambda_2v^2=k$, with $u$ horizontal and $v$ vertical.*

**$\operatorname{rank}A=1$** (one eigenvalue is zero). The equation becomes
$$\lambda u^2+d_1u+d_2v+c=0.$$
With $u'=u+\frac{d_1}{2\lambda}$ and $c'=c-\frac{d_1^2}{4\lambda}$, this is
$$\lambda u'^2+d_2v+c'=0.$$
- If $d_2\ne0$, put $v'=v+\frac{c'}{d_2}$: then $\lambda u'^2+d_2v'=0$, a **parabola** (e.g. $(x-1)^2=y$).
- If $d_2=0$ (taking $\lambda>0$): $c'<0$ gives **two parallel lines** (e.g. $x^2-1=0$); $c'=0$ a **repeated line** ($x^2=0$); $c'>0$ the **empty set** ($x^2+1=0$).

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,scale=0.6]
  \draw[->] (-0.3,0) -- (2.6,0); \draw[->] (0,-0.3) -- (0,2.4);
  \draw[blue,thick,domain=-0.4:2.4,samples=30] plot (\x,{(\x-1)^2});
  \node at (1.1,-0.8) {\small parabola};
  \begin{scope}[xshift=5cm]
  \draw[->] (-1.6,1) -- (1.6,1); \draw[->] (0,-0.3) -- (0,2.4);
  \draw[blue,thick] (-1,-0.3) -- (-1,2.3); \draw[blue,thick] (1,-0.3) -- (1,2.3);
  \node at (0,-0.8) {\small two parallel lines};
  \end{scope}
  \begin{scope}[xshift=9.5cm]
  \draw[->] (-1.6,1) -- (1.6,1); \draw[->] (0,-0.3) -- (0,2.4);
  \draw[blue,very thick] (0,-0.3) -- (0,2.3);
  \node at (0,-0.8) {\small repeated line};
  \end{scope}
  \begin{scope}[xshift=14cm]
  \draw[->] (-1.6,1) -- (1.6,1); \draw[->] (0,-0.3) -- (0,2.4);
  \node[red] at (0.8,1.6) {\scriptsize empty};
  \node at (0,-0.8) {\small empty set};
  \end{scope}
\end{tikzpicture}
\end{document}
```
*Rank-one conics: $(x-1)^2=y$, $x^2-1=0$, $x^2=0$ and $x^2+1=0$.*

> [!note] Explanation
> Completing the square in $u$: $\lambda u^2+d_1u=\lambda\big(u+\frac{d_1}{2\lambda}\big)^2-\frac{d_1^2}{4\lambda}$. In the case $d_2=0$, the equation is $u'^2=-c'/\lambda$, which has two, one or no solutions $u'$ according to the sign of $-c'/\lambda$. Each solution is a whole line $u'=\text{const}$, since $v$ is free.

**$\operatorname{rank}A=0$** ($A=0$). The equation $\mathbf b^{\mathsf T}\mathbf x+c=0$ is linear: a line if $\mathbf b\ne\mathbf 0$, all of $\mathbb R^2$ if $\mathbf b=\mathbf 0$ and $c=0$, and the empty set if $\mathbf b=\mathbf 0$ and $c\ne0$.

### Recipe — Classifying and sketching a quadric

1. **Collect the coefficients.** Write the equation as $\mathbf x^{\mathsf T}A\mathbf x+\mathbf b^{\mathsf T}\mathbf x+c=0$. Put each square coefficient on the diagonal of $A$, and split the coefficient of $x_ix_j$ ($i\ne j$) equally between $A_{ij}$ and $A_{ji}$. If $A=0$, solve the remaining linear equation.
2. **Find the principal axes.** Find the eigenvalues of $A$ and choose orthonormal eigenvectors as the columns of $P$. The number of non-zero eigenvalues is the rank.
3. **Remove the linear terms.** If $A$ is invertible, put $\mathbf x=-\frac12A^{-1}\mathbf b+P\mathbf y$; the equation becomes $\sum_j\lambda_jy_j^2=k$ with $k=\frac14\mathbf b^{\mathsf T}A^{-1}\mathbf b-c$. If $A$ is singular, put $\mathbf x=P\mathbf y$ (the linear coefficients become $P^{\mathsf T}\mathbf b$) and complete the square wherever $\lambda_j\ne0$.
4. **Identify the shape and sketch it.** Check the signs of the squared terms and of the level (level $0$ separately). Use the translation to place the new origin and the eigenvectors to orient the axes.

**Example 4.10.1 (a translated and rotated ellipse).** $3x^2+2xy+3y^2-8x-8y+4=0$. Here
$$A=\begin{pmatrix}3&1\\1&3\end{pmatrix},\qquad\mathbf b=\begin{pmatrix}-8\\-8\end{pmatrix},\qquad c=4.$$
Since $A(-2,-2)^{\mathsf T}=\mathbf b$, $A^{-1}\mathbf b=(-2,-2)^{\mathsf T}$, so the centre is $-\frac12A^{-1}\mathbf b=(1,1)^{\mathsf T}$ and $k=\frac14(16+16)-4=4$. The eigenvectors are $(1,1)^{\mathsf T}$ (eigenvalue $4$) and $(-1,1)^{\mathsf T}$ (eigenvalue $2$). Projecting the displacement $(x-1,y-1)$ onto the unit eigenvectors gives
$$4\Big(\frac{x+y-2}{\sqrt2}\Big)^2+2\Big(\frac{y-x}{\sqrt2}\Big)^2=4,\qquad\text{i.e.}\qquad2(x+y-2)^2+(y-x)^2=4.$$
This is an ellipse centred at $(1,1)$ with semi-axis $\sqrt{4/4}=1$ along $y=x$ and $\sqrt{4/2}=\sqrt2$ along $x+y=2$.

### 4.10.3 Standard forms, foci and eccentricity

### Definition — Standard conics and eccentricity

The non-degenerate conics have Cartesian standard forms, distinguished by the **eccentricity** $e$:

| Conic | Standard form | Eccentricity | Foci |
| --- | --- | --- | --- |
| ellipse | $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1$, $a\ge b>0$, $b^2=a^2(1-e^2)$ | $0\le e<1$ | $(\pm ae,0)$ |
| parabola | $y^2=4ax$, $a>0$ | $e=1$ | $(a,0)$; directrix $x=-a$ |
| hyperbola | $\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=1$, $a,b>0$, $b^2=a^2(e^2-1)$ | $e>1$ | $(\pm ae,0)$ |

For the ellipse and hyperbola, $a$ is the distance from the centre $(0,0)$ to the vertices $(\pm a,0)$; $e=0$ is a circle. The hyperbola has asymptotes $y=\pm\frac bax$.

**Focus–directrix property.** For the ellipse ($e>0$) and hyperbola, the focus $(ae,0)$ is paired with the directrix $x=a/e$ (and $(-ae,0)$ with $x=-a/e$), and
$$\text{distance to the focus}=e\times\text{distance to the directrix}.$$
Squaring $(x-ae)^2+y^2=e^2(x-a/e)^2$ gives $(1-e^2)x^2+y^2=a^2(1-e^2)$, an ellipse or hyperbola according to the sign of $1-e^2$. For the parabola, $(x-a)^2+y^2=(x+a)^2$ gives $y^2=4ax$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,scale=0.62]
  \begin{scope}
    \draw[->] (-3.2,0)--(3.4,0) node[right] {\small$x$}; \draw[->] (0,-2.3)--(0,2.5) node[above] {\small$y$};
    \draw[blue,thick] (0,0) ellipse (2.5 and 1.5);
    \fill[red] (2,0) circle (2.5pt) node[below] {\small$ae$}; \fill[red] (-2,0) circle (2.5pt);
    \node[below right] at (2.5,0) {\small$a$};
    \node at (0,-3) {\small Ellipse: $0\le e<1$};
  \end{scope}
  \begin{scope}[xshift=8cm]
    \draw[->] (-2.2,0)--(3.4,0) node[right] {\small$x$}; \draw[->] (0,-2.3)--(0,2.5) node[above] {\small$y$};
    \draw[blue,thick,domain=-2.2:2.2,samples=60] plot ({\x*\x/2},{\x});
    \fill[red] (0.5,0) circle (2.5pt) node[below right] {\small$a$};
    \draw[dashed] (-0.5,-2.2) node[below] {\small$x=-a$}--(-0.5,2.2);
    \node at (0.5,-3.2) {\small Parabola: $e=1$};
  \end{scope}
  \begin{scope}[xshift=16cm]
    \draw[->] (-3.4,0)--(3.4,0) node[right] {\small$x$}; \draw[->] (0,-2.3)--(0,2.5) node[above] {\small$y$};
    \draw[dotted] (-3,-2.25)--(3,2.25); \draw[dotted] (-3,2.25)--(3,-2.25);
    \draw[blue,thick,domain=-1.3:1.3,samples=60] plot ({1.2*cosh(\x)},{0.9*sinh(\x)});
    \draw[blue,thick,domain=-1.3:1.3,samples=60] plot ({-1.2*cosh(\x)},{0.9*sinh(\x)});
    \fill[red] (1.5,0) circle (2.5pt) node[below right] {\small$ae$}; \fill[red] (-1.5,0) circle (2.5pt);
    \node at (0,-3) {\small Hyperbola: $e>1$};
  \end{scope}
\end{tikzpicture}
\end{document}
```
*Standard conics with their foci (red). The parabola's focus and directrix are at equal distances from every point of the curve; the hyperbola approaches its dotted asymptotes.*

**Polar coordinates about a focus.** Put a focus at the origin and its directrix at $x=d>0$. On the part of the conic with $x<d$, the focus–directrix condition $r=e(d-r\cos\theta)$ gives
$$r=\frac{\ell}{1+e\cos\theta},\qquad\ell=ed>0,$$
where $\ell$ is the **semi-latus rectum** (the distance from the focus to the curve at $\theta=\frac\pi2$). In terms of the Cartesian parameters:

| Conic | $e$ | $\ell$ |
| --- | --- | --- |
| ellipse | $0\le e<1$ | $a(1-e^2)=b^2/a$ |
| parabola | $e=1$ | $2a$ |
| hyperbola | $e>1$ | $a(e^2-1)=b^2/a$ |

> [!note] Explanation
> At $\theta=\frac\pi2$ the point lies directly above the focus, at distance $d$ from the directrix, so its distance from the focus is $ed=\ell$. For a circle ($e=0$) there is no finite directrix and $r=\ell=a$. For the hyperbola, $r\ge0$ needs $1+e\cos\theta>0$, which gives the branch nearer the focus; the other branch is $r=\ell/(e\cos\theta-1)$.

### 4.10.4 Quadrics in three dimensions (non-examinable)

Translations add arbitrary centres; singular quadratic parts add cylinders and paraboloids. With $a,b,c>0$:

| Equation | Surface |
| --- | --- |
| $x^2/a^2+y^2/b^2+z^2/c^2=1$ | ellipsoid |
| $x^2/a^2+y^2/b^2-z^2/c^2=1$ | hyperboloid of one sheet |
| $z^2/c^2-x^2/a^2-y^2/b^2=1$ | hyperboloid of two sheets |
| $x^2/a^2+y^2/b^2-z^2/c^2=0$ | elliptic double cone |
| $x^2/a^2+y^2/b^2=1$ | elliptic cylinder |
| $z=x^2/a^2+y^2/b^2$ | elliptic paraboloid |
| $z=x^2/a^2-y^2/b^2$ | hyperbolic paraboloid |

The cylinder does not involve $z$, so moving along the $z$-axis stays on the surface. The paraboloids have no $z^2$ term but keep a linear $z$ term. Definite forms at level $0$ give a point, and at a level of the wrong sign the empty set.

### 4.10.5 Why they are called conic sections (non-examinable)

A circular cone with apex $\mathbf c$, unit axis $\mathbf n$ and half-angle $0<\alpha<\frac\pi2$ is, after squaring,
$$\big((\mathbf x-\mathbf c)\cdot\mathbf n\big)^2=\|\mathbf x-\mathbf c\|^2\cos^2\alpha,$$
a quadratic equation, so its intersection with any plane is a conic. Take $\mathbf c=h\mathbf e_3$ ($h>0$) and $\mathbf n=\cos\beta\,\mathbf e_1-\sin\beta\,\mathbf e_3$ ($0\le\beta\le\frac\pi2$), so the axis makes angle $\beta$ with the plane $x_3=0$. On that plane,
$$(\cos^2\alpha-\cos^2\beta)x_1^2+\cos^2\alpha\,x_2^2-2h\sin\beta\cos\beta\,x_1=h^2(\sin^2\beta-\cos^2\alpha).$$
The coefficient of $x_2^2$ is positive, so the sign of the coefficient of $x_1^2$ decides the type:
- $\beta>\alpha$: an ellipse (a circle when $\beta=\frac\pi2$);
- $\beta=\alpha$: a parabola (the linear term in $x_1$ is non-zero);
- $\beta<\alpha$: a hyperbola.

A plane through the apex gives instead a point, a line or two crossing lines.

> [!note] Explanation
> On the plane $x_3=0$, $\mathbf x-\mathbf c=(x_1,x_2,-h)$, so $(\mathbf x-\mathbf c)\cdot\mathbf n=x_1\cos\beta+h\sin\beta$ and $\|\mathbf x-\mathbf c\|^2=x_1^2+x_2^2+h^2$. Expanding $(x_1\cos\beta+h\sin\beta)^2=(x_1^2+x_2^2+h^2)\cos^2\alpha$ and collecting terms gives the displayed equation. The plane is "steeper" than the cone's side exactly when $\beta>\alpha$.

## 4.11 Symmetries and transformation groups

A **symmetry** preserves the structure being studied. Composing two symmetries, doing nothing, and undoing a symmetry all give symmetries, so symmetries form a [[Groups - Chapter 1 Examples and Definitions|group]]; for matrices the operation is matrix multiplication.

### 4.11.1 The orthogonal group

### Definition — Orthogonal and special orthogonal groups

The **orthogonal group** and the **special orthogonal group** are
$$O(n)=\{R\in\mathbb R^{n\times n}:R^{\mathsf T}R=I\},\qquad SO(n)=\{R\in O(n):\det R=1\}.$$

$O(n)$ is a group: $I\in O(n)$, and for $R,S\in O(n)$,
$$(RS)^{\mathsf T}(RS)=S^{\mathsf T}R^{\mathsf T}RS=S^{\mathsf T}S=I,\qquad R^{-1}=R^{\mathsf T}\in O(n).$$
For $R\in O(n)$,
$$\det(R^{\mathsf T}R)=\det I=1\iff\det(R^{\mathsf T})\det R=(\det R)^2=1\iff\det R=\pm1.$$
By the product and inverse rules for determinants, $SO(n)$ is a subgroup of $O(n)$.

**Remarks.**
- Both $O(n)$ and $SO(n)$ preserve lengths, angles and absolute volume.
- The extra condition $\det R=1$ also preserves orientation. In dimensions $2$ and $3$ the elements of $SO(n)$ are exactly the rotations.

**Reflections.** For a hyperplane through the origin with unit normal $\mathbf n$, the reflection $H=I-2\mathbf n\mathbf n^{\mathsf T}$ has $\det H=-1$. Fix such an $H$. Then every orthogonal matrix has the form
$$R\quad\text{or}\quad RH,\qquad R\in SO(n).$$

> [!note] Explanation
> If $S\in O(n)$ has $\det S=-1$, then $R:=SH$ has $\det R=(-1)(-1)=1$, so $R\in SO(n)$, and $S=RH$ because $H^2=I$. This does not say that every orientation-reversing orthogonal map is itself a reflection. The complex analogue is the **unitary group** $U(n)=\{U:U^\dagger U=I\}$, which is a group by the same argument.

### 4.11.2 Active transformations and passive changes of coordinates

Let $R=R(\varphi)\in SO(2)$ be the anticlockwise rotation through $\varphi$. The same equation $\mathbf x'=R\mathbf x$ has two readings.
- **Active rotation.** The basis stays fixed and the vector moves: $\mathbf x'=R\mathbf x$ is $\mathbf x$ rotated anticlockwise through $\varphi$, with $\|\mathbf x'\|=\|\mathbf x\|$.
- **Passive change of coordinates.** The vector stays fixed and the basis changes from $B=\{\mathbf e_1,\mathbf e_2\}$ to $B'=\{\mathbf e_1',\mathbf e_2'\}$, the axes turned **clockwise** through $\varphi$. Then
$$[\mathbf x]_{B'}=R[\mathbf x]_B.$$

> [!note] Explanation
> By the [[#Definition — Change of basis matrix|change of basis rule]], $[\mathbf x]_{B'}=P^{-1}[\mathbf x]_B$, where $P$ has the new basis vectors as columns. Turning the axes clockwise through $\varphi$ gives $P=R(-\varphi)=R^{-1}$, so the coordinates transform by $R$. For example, for the vector with coordinates $(2,1)$, an anticlockwise quarter-turn of the vector gives $(-1,2)$, whereas an anticlockwise quarter-turn of the axes gives coordinates $(1,-2)$.

### 4.11.3 Minkowski space and Lorentz transformations

### Definition — Minkowski bilinear form

On $\mathbb R^2$, label components $0,1$, so $\mathbf x=(x_0,x_1)$, $\mathbf y=(y_0,y_1)$, and set
$$J=\begin{pmatrix}1&0\\0&-1\end{pmatrix},\qquad g(\mathbf x,\mathbf y)=\mathbf x^{\mathsf T}J\mathbf y=x_0y_0-x_1y_1.$$
This is the **Minkowski bilinear form**. It is symmetric but **not positive definite**: $g(\mathbf x,\mathbf x)=x_0^2-x_1^2$, and
$$g(\mathbf e_0,\mathbf e_0)=1,\qquad g(\mathbf e_1,\mathbf e_1)=-1,\qquad g(\mathbf e_0,\mathbf e_1)=0.$$
So $g$ is not an [[Vectors and Matrices - Chapter 2 Vectors#Definition 2.2.1 — Inner product|inner product]]; e.g. $(1,1)\ne\mathbf 0$ has $g=0$.

A matrix $M$ **preserves** $g$ if $g(M\mathbf x,M\mathbf y)=g(\mathbf x,\mathbf y)$ for all $\mathbf x,\mathbf y$. Since $g(M\mathbf x,M\mathbf y)=\mathbf x^{\mathsf T}M^{\mathsf T}JM\mathbf y$ and $g(\mathbf x,\mathbf y)=\mathbf x^{\mathsf T}J\mathbf y$,
$$M\text{ preserves }g\iff M^{\mathsf T}JM=J.$$
These matrices form the **Lorentz group** $O(1,1)$, with $M^{-1}=JM^{\mathsf T}J$.

### Definition — Proper orthochronous Lorentz group

$$SO^+(1,1)=\{M:\ M^{\mathsf T}JM=J,\ \det M=1,\ M_{00}>0\},\qquad M=\begin{pmatrix}M_{00}&M_{01}\\M_{10}&M_{11}\end{pmatrix}.$$
"Proper" means $\det M=1$; "orthochronous" ($M_{00}>0$) means that $M$ preserves the future-pointing timelike cone.

### Proposition 4.11.1 — Boosts in two-dimensional spacetime

Every element of $SO^+(1,1)$ has a unique expression
$$B(\theta)=\begin{pmatrix}\cosh\theta&\sinh\theta\\\sinh\theta&\cosh\theta\end{pmatrix},\qquad\theta\in\mathbb R.$$
Moreover,
$$B(\theta_1)B(\theta_2)=B(\theta_1+\theta_2),\qquad B(\theta)^{-1}=B(-\theta).$$
The parameter $\theta$ is the **rapidity**.

**Proof.** The first column $(a,c)^{\mathsf T}$ of $M$ satisfies $g=1$, i.e. $a^2-c^2=1$. Since $a=M_{00}>0$, there is a unique $\theta\in\mathbb R$ with $a=\cosh\theta$, $c=\sinh\theta$. The second column is $g$-orthogonal to the first, so it is a multiple $s(c,a)^{\mathsf T}$; it has $g=-1$, so $s=\pm1$, and $\det M=1$ forces $s=1$. Conversely $B(\theta)^{\mathsf T}JB(\theta)=J$ by $\cosh^2\theta-\sinh^2\theta=1$. The product rule follows from the addition formulas for $\cosh$ and $\sinh$, and gives the inverse.

**Present curves.** The sign of $g(\mathbf x,\mathbf x)=x_0^2-x_1^2$ distinguishes **timelike** vectors ($+$), **null** vectors ($0$) and **spacelike** vectors ($-$). Boosts preserve each hyperbola $x_0^2-x_1^2=\text{const}\ne0$ and each null line $x_0=\pm x_1$; they do not exchange the future and past branches. The Euclidean length of a vector generally changes.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex,scale=0.9]
  \draw[->] (-2.8,0)--(2.9,0) node[right] {\small$x_1$};
  \draw[->] (0,-2.8)--(0,2.9) node[above] {\small$x_0$};
  \draw[gray,dashed] (-2.5,-2.5)--(2.5,2.5); \draw[gray,dashed] (-2.5,2.5)--(2.5,-2.5);
  \node[gray,right] at (2.5,2.5) {\small$x_0^2-x_1^2=0$};
  \draw[blue,thick,domain=-1.6:1.6,samples=60] plot ({sinh(\x)},{cosh(\x)});
  \draw[blue,thick,domain=-1.6:1.6,samples=60] plot ({sinh(\x)},{-cosh(\x)});
  \draw[red,thick,domain=-1.6:1.6,samples=60] plot ({cosh(\x)},{sinh(\x)});
  \draw[red,thick,domain=-1.6:1.6,samples=60] plot ({-cosh(\x)},{sinh(\x)});
  \node[blue] at (-1.2,2.75) {\small$x_0^2-x_1^2=1$};
  \node[red] at (2.6,-1.0) {\small$x_0^2-x_1^2=-1$};
  \draw[->,thick] (0,0)--(0,1) node[midway,left] {\small$\mathbf e_0$};
  \draw[->,thick] (0,0)--(0.888,1.337) node[midway,right] {\small$B(\theta)\mathbf e_0$};
\end{tikzpicture}
\end{document}
```
*Boosts move points along the hyperbolas $x_0^2-x_1^2=\text{const}$ and preserve the null lines (dashed). The blue upper and lower branches are future and past timelike vectors; e.g. $B(\theta)\mathbf e_0=(\cosh\theta,\sinh\theta)$ stays on the future branch.*

### 4.11.4 Velocity, time dilation and length contraction

Work in units where the speed of light is $1$, with $x_0=t$, $x_1=x$. Put
$$v=\tanh\theta\quad(|v|<1),\qquad\gamma(v)=\frac1{\sqrt{1-v^2}}=\cosh\theta,\qquad\text{so}\qquad B(\theta)=\gamma\begin{pmatrix}1&v\\v&1\end{pmatrix}.$$
For a frame $S'$ whose origin moves with velocity $v$ relative to $S$, the passive change uses $B(-\theta)$:
$$t'=\gamma(t-vx),\qquad x'=\gamma(x-vt);\qquad t=\gamma(t'+vx'),\qquad x=\gamma(x'+vt').$$
Indeed $x'=0$ corresponds to $x=vt$. In ordinary units, $t'=\gamma(t-vx/c^2)$, $x'=\gamma(x-vt)$ with $\gamma=(1-v^2/c^2)^{-1/2}$.

- **Time dilation.** Two ticks of a clock at rest in $S'$ have $\Delta x'=0$ and $\Delta t'=T$ (its proper time). Then $\Delta t=\gamma T$: the time between them in $S$ is longer by the factor $\gamma$.
- **Length contraction.** A rod at rest in $S'$ has length $L_0=\Delta x'$ there. Measuring its length $L$ in $S$ means recording both ends at the same time, $\Delta t=0$, so $L_0=\Delta x'=\gamma\Delta x=\gamma L$, i.e. $L=L_0/\gamma$.
- **Composition of velocities.** Boosts add rapidities, so with $v_j=\tanh\theta_j$,
$$v_3=\tanh(\theta_1+\theta_2)=\frac{v_1+v_2}{1+v_1v_2},\qquad1-v_3^2=\frac{(1-v_1^2)(1-v_2^2)}{(1+v_1v_2)^2}>0,$$
so $|v_3|<1$ whenever $|v_1|,|v_2|<1$.

> [!note] Explanation
> $\sinh\theta=\gamma v$ because $\tanh\theta=v$ and $\cosh\theta=\gamma$. In the length measurement the two endpoint events are simultaneous in $S$ but not in $S'$ ($\Delta t'=-\gamma vL$), which is why a length and a pair of clock ticks give different factors.
