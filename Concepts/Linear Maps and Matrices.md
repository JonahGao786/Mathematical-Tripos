---
title: Linear Maps and Matrices
course: Part IA Vectors and Matrices
material_type: concept note
tags: [concept, vectors-and-matrices]
---

# Linear Maps and Matrices

> [!abstract] In one paragraph
> A linear map $T:V\to W$ respects linear combinations. Its kernel and image are subspaces, and rank plus nullity equals $\dim V$. Once bases are chosen, $T$ is the same thing as a matrix: column $j$ lists the coordinates of $T(\mathbf e_j)$.

## Definitions

- **Linear map:** $T(\lambda\mathbf x+\mu\mathbf y)=\lambda T\mathbf x+\mu T\mathbf y$. → [[Vectors and Matrices - Chapter 3 Matrices#Definition 3.1.1 — Linear map|lecture]]
- **Image, kernel, rank, nullity:** $\operatorname{Im}T$, $\ker T$, $\operatorname{rank}T=\dim\operatorname{Im}T$, $\operatorname{null}T=\dim\ker T$. Injective $\iff\ker T=\{\mathbf 0\}$; surjective $\iff\operatorname{Im}T=W$. → [[Vectors and Matrices - Chapter 3 Matrices#Definition 3.1.2 — Image, kernel, rank and nullity|lecture]]
- **Matrix of $T$** in bases $B$, $C$: $T(\mathbf e_j)=\sum_iM_{ij}\mathbf f_i$. → [[Vectors and Matrices - Chapter 3 Matrices#Definition — Matrix of a linear map|lecture]]
- **Change of basis:** $[\mathbf v]_{\mathcal B}=P[\mathbf v]_{\mathcal C}$ with $P=S_{\mathcal B}^{-1}S_{\mathcal C}$; the matrix of $T$ changes as $A_{\mathcal C}=P^{-1}A_{\mathcal B}P$ (similar matrices). → [[Vectors and Matrices - Chapter 4 Eigenvalues and Eigenvectors#Change between two arbitrary bases|lecture]] · [[Vectors and Matrices - Chapter 4 Eigenvalues and Eigenvectors#Definition 4.2.3 — Similar matrices|lecture]]
- **General change of basis** for $T:V\to W$: $A'=Q^{-1}AP$, with $P$ changing basis in $V$ and $Q$ in $W$. → [[Vectors and Matrices - Chapter 4 Eigenvalues and Eigenvectors#Proposition 4.9.1 — General change of basis formula|lecture]]

## Key results

- **Rank–nullity.** $\operatorname{rank}T+\operatorname{null}T=\dim V$. *Idea:* extend a basis of $\ker T$ to a basis of $V$; the images of the new vectors form a basis of $\operatorname{Im}T$. → [[Vectors and Matrices - Chapter 3 Matrices#Theorem 3.1.3 — Rank-nullity theorem|proof]]
- **Matrix action.** $[T\mathbf x]_C=M[\mathbf x]_B$. → [[Vectors and Matrices - Chapter 3 Matrices#Definition — Matrix of a linear map|proof]]
- Sums and compositions of linear maps are linear; $\dim\mathcal L(V,W)=\dim V\dim W$. → [[Vectors and Matrices - Chapter 3 Matrices#Linear combinations and composition|lecture]]

## Matrix algebra

- **Product** $(MN)_{ij}=\sum_kM_{ik}N_{kj}$ (row $i$ of $M$ dotted with column $j$ of $N$); $T\circ S$ has matrix $MN$. → [[Vectors and Matrices - Chapter 3 Matrices#Definition — Matrix product|lecture]]
- **Inverses.** $NM=I$ (left), $ML=I$ (right); for square $M$ they agree: $N=N(ML)=(NM)L=L$. $(MN)^{-1}=N^{-1}M^{-1}$. Invertible matrices represent isomorphisms. → [[Vectors and Matrices - Chapter 3 Matrices#Definition — Left, right and two-sided inverses|lecture]]
- **Transpose and adjoint.** $(M^{\mathsf T})_{ij}=M_{ji}$, $M^\dagger=\overline M^{\mathsf T}$; both reverse products. → [[Vectors and Matrices - Chapter 3 Matrices#Definition — Transpose|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Definition — Complex conjugate and adjoint|lecture]]
- **Decompositions.** Real: symmetric + antisymmetric, $\frac12(M\pm M^{\mathsf T})$. Complex: Hermitian + anti-Hermitian, $\frac12(M\pm M^\dagger)$. → [[Vectors and Matrices - Chapter 3 Matrices#Definition — Symmetric and antisymmetric matrices|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Definition — Hermitian and anti-Hermitian matrices|lecture]]

- **Trace** $\operatorname{tr}M=\sum_iM_{ii}$: linear, $\operatorname{tr}I_n=n$, $\operatorname{tr}(MN)=\operatorname{tr}(NM)$; any real square $M=S_0+\frac{\operatorname{tr}M}nI_n+A$ (traceless symmetric + multiple of $I$ + antisymmetric). → [[Vectors and Matrices - Chapter 3 Matrices#Definition — Trace|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Separating the trace|lecture]]
- **Antisymmetric $3\times3$** matrices are $A\mathbf x=\mathbf x\times\mathbf a$, $A_{ij}=\varepsilon_{ijk}a_k$. → [[Vectors and Matrices - Chapter 3 Matrices#Example 3.3.1 — Antisymmetric matrices in 3D|lecture]]
- **Orthogonal / unitary:** $Q^{\mathsf T}Q=I$, $U^\dagger U=I$; exactly the matrices preserving inner products; columns orthonormal. In 2D every orthogonal matrix is a rotation $R(\theta)$ or a reflection $H(\theta/2)$. → [[Vectors and Matrices - Chapter 3 Matrices#Definition — Orthogonal and unitary matrices|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Proposition 3.3.2 — Orthogonal matrices in 2D|proof]]
- **Determinants:** $ad-bc$ (signed area; invertible iff $\ne0$); in 3D $\mathbf a\cdot(\mathbf b\times\mathbf c)$, Sarrus' rule; permutations, sign via inversions or cycles ($(-1)^{n-c}$); alternating forms; Leibniz $\det M=\sum_p\operatorname{sgn}(p)\prod_iM_{ip(i)}$; $\det\ne0\iff$ columns independent; $\det(MN)=\det M\det N$. → [[Vectors and Matrices - Chapter 3 Matrices#Definition — Determinant in 2D|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Definition — Determinant in 3D|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Definition — Permutation and sign|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Proposition 3.4.2 — Alternating forms and linear independence|proof]] · [[Vectors and Matrices - Chapter 3 Matrices#Properties of the determinant|properties]]
- **More on $\det$:** triangular $\Rightarrow$ product of the diagonal; $\det Q=\pm1$ (rotation/reflection), $|\det U|=1$; $|\det M|$ is the volume scale factor, $[M\mathbf v_1,\dots,M\mathbf v_n]=\det M[\mathbf v_1,\dots,\mathbf v_n]$. → [[Vectors and Matrices - Chapter 3 Matrices#Invertibility and special matrices|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Product formula and volume scaling|lecture]]
- **Cofactors:** $C_{ij}=(-1)^{i+j}\det M^{(ij)}$; Laplace expansion along any row or column; adjugate $\tilde M$ with $\tilde MM=(\det M)I$, so $M^{-1}=\tilde M/\det M$. → [[Vectors and Matrices - Chapter 3 Matrices#Laplace expansion|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Definition — Adjugate|lecture]]

## Systems of linear equations

- **$2\times2$, Cramer's rule:** if $\det A\ne0$, $x_i=\frac{\det A_i(\mathbf b)}{\det A}$ ($\mathbf b$ in column $i$); if $\det A=0$, no solution (parallel lines) or infinitely many (same line). → [[Vectors and Matrices - Chapter 3 Matrices#Solving 2×2 systems and Cramer's rule|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#2×2 systems with det A = 0|lecture]]
- **General:** solutions of $A\mathbf x=\mathbf b$ form $\mathbf x_0+\ker A$, of dimension $n-\operatorname{rank}A$; solvable iff $\operatorname{rank}[A\mid\mathbf b]=\operatorname{rank}A$. → [[Vectors and Matrices - Chapter 3 Matrices#General solution of A x = b|lecture]]
- **Square and rectangular systems:** by $r=\operatorname{rank}A$ and whether $\mathbf b\in\operatorname{Im}A$: none, one, or an affine subspace of dimension $n-r$; with more equations than unknowns some $\mathbf b$ always fail. → [[Vectors and Matrices - Chapter 3 Matrices#Square and rectangular systems|lecture]]
- **Cramer's rule** for $n\times n$: $x_i=\det A_i(\mathbf b)/\det A$ (multilinearity in column $i$), equivalent to $\mathbf x=(\operatorname{adj}A)\mathbf b/\det A$; Laplace costs $O(n!)$, Gaussian elimination $O(n^3)$. → [[Vectors and Matrices - Chapter 3 Matrices#Theorem 3.5.3 — Cramer's rule|proof]] · [[Vectors and Matrices - Chapter 3 Matrices#Computational cost|lecture]]
- **Gaussian elimination:** row operations preserve solutions; reduce to row-echelon form; pivots $=\operatorname{rank}A$, free variables $n-r$; solve $U\mathbf y_p=\mathbf d_p-B\mathbf y_f$ when $\mathbf d_0=\mathbf 0$; cost $O(n^3)$. Also $\operatorname{rank}A^{\mathsf T}=\operatorname{rank}A$ and $\det A=(-1)^s\prod_iE_{ii}$, which is $(-1)^sp_1\cdots p_n$ for full rank and $0$ otherwise. → [[Vectors and Matrices - Chapter 3 Matrices#Gaussian elimination|lecture]] · [[Vectors and Matrices - Chapter 3 Matrices#Determinants by elimination|lecture]]

## Geometric examples

- Rotation in the plane $R(\theta)=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}$, with $R(\theta_1)R(\theta_2)=R(\theta_1+\theta_2)$. → [[Vectors and Matrices - Chapter 3 Matrices#Rotations in the plane|lecture]]
- Reflection in the line at angle $\theta$: $H(\theta)=\begin{pmatrix}\cos2\theta&\sin2\theta\\\sin2\theta&-\cos2\theta\end{pmatrix}$; $H(\theta_1)H(\theta_2)=R(2(\theta_1-\theta_2))$. → [[Vectors and Matrices - Chapter 3 Matrices#Reflections in the plane|lecture]]
- Rodrigues' formula: $R(\theta,\mathbf n)\mathbf x=\cos\theta\,\mathbf x+(1-\cos\theta)(\mathbf n\cdot\mathbf x)\mathbf n+\sin\theta\,\mathbf n\times\mathbf x$ (split $\mathbf x$ into parts along and perpendicular to $\mathbf n$). → [[Vectors and Matrices - Chapter 3 Matrices#Rotations in space and Rodrigues' formula|derivation]]
- Reflection in a plane with unit normal $\mathbf n$: $I-2\mathbf n\mathbf n^{\mathsf T}$; dilations and shears. Inverses: $R(\theta)^{-1}=R(-\theta)$, $S(\lambda)^{-1}=S(-\lambda)$, $H^{-1}=H$. → [[Vectors and Matrices - Chapter 3 Matrices#Reflections, dilations and shears in space|lecture]]

## Related

[[Vectors and Linear Span]] · [[Real Inner Products and Cauchy-Schwarz]] · [[Orthonormal Bases and Vector Coordinates]]
