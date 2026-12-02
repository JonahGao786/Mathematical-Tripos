---
title: Groups - Chapter 9 Platonic Solids
course: Part IA Groups
material_type: lecture notes
chapter: 9
source_file: Ch.9 Platonic Solids.pdf
drive_file_id: 1DI95lqKNiVZed3VucgyRB_uS7KzO0ANX
source_url: https://drive.google.com/file/d/1DI95lqKNiVZed3VucgyRB_uS7KzO0ANX/view
source_pages: 6
tags: [lecture, groups]
---

# Groups — Chapter 9: Platonic Solids

> [!abstract] Overview
> In 2D there are infinitely many regular polygons. In 3D, a convex polyhedron is a Platonic solid when it is regular: its isometry group can move any face–edge–vertex flag to any other. There are five Platonic solids, coming in dual pairs with the same isometry group. The tetrahedron's isometry group is $S_4$, with the rotations forming $A_4$. The cube's has order $48$; acting on the four big diagonals shows it is $S_4\times C_2$, the rotations forming $S_4$. The dodecahedron's (non-examinable) is $A_5\times C_2$, of order $120$, via its five inscribed cubes.
> Prerequisites: [[Groups - Chapter 8 Matrices]] (orthogonal groups, isometries); [[Groups - Chapter 1 Examples and Definitions]] (symmetry groups).

## Results index

| Result | Statement in brief | Page |
| --- | --- | --- |
| [[#Definition — Isometry group]] | $\operatorname{Isom}(X)$: bijections of $X$ preserving distances | 1 |
| [[#Definition — Platonic solid]] | convex polyhedron in which any flag $V\in E\subseteq F$ can be moved to any other | 1 |
| [[#Fact 9.3 — Isometries are determined by four points]] | 4 non-coplanar points, no 3 collinear; faces regular, face stabiliser $D_{2n}$ | 1–2 |
| [[#Fact 9.4 — The five Platonic solids]] | tetrahedron, cube, octahedron, dodecahedron, icosahedron | 2 |
| [[#Definition — Dual Platonic solids]] | vertices at face centres | 2 |
| [[#Fact 9.5 — Dual solids have the same isometry group]] | $\operatorname{Isom}(X)\cong\operatorname{Isom}(Y)$ | 3 |
| [[#Isometry group of the tetrahedron]] | $\cong S_4$ (order $24$); rotations form $A_4$ | 3–4 |
| [[#9.3 Symmetries of the cube and octahedron]] | $\lvert G\rvert=48$; action on the $4$ big diagonals | 4 |
| [[#Isometry group of the cube]] | $\ker\varphi=\{\pm I\}$; $G\cong S_4\times C_2$ | 4–5 |
| [[#Isometry group of the dodecahedron]] | $\lvert G\rvert=120$; five inscribed cubes; $G\cong A_5\times C_2$ (non-examinable) | 5–6 |

## 9.1 Regular polyhedra

- **2D:** there are infinitely many regular polygons.
- **3D:** suppose $X\subseteq\mathbb R^3$.

### Definition — Isometry group

$$\operatorname{Isom}(X)=\{f\in\operatorname{Sym}(X):\|f(\mathbf x)-f(\mathbf y)\|=\|\mathbf x-\mathbf y\|\ \text{for all }\mathbf x,\mathbf y\in X\}$$
is called the **isometry group** of $X$.

### Definition — Platonic solid

A **convex polyhedron** is made of flat polygonal faces, with edges glued to edges and vertices to vertices. A convex polyhedron $X\subseteq\mathbb R^3$ is a **Platonic solid** if it is regular, i.e. any triple (face $F$, edge $E$, vertex $V$) with $V\in E\subseteq F$ can be sent to any other by an isometry.

**Example.** A box that is not a cube is not regular.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[scale=0.8]
  \foreach \s/\lab in {0/1,6/2} {
  \begin{scope}[xshift=\s cm]
    \fill[red!12] (0,0) rectangle (3.4,1);
    \draw (0,0) rectangle (3.4,1);
    \draw (0,1) -- (0.8,1.6) -- (4.2,1.6) -- (3.4,1);
    \draw (3.4,0) -- (4.2,0.6) -- (4.2,1.6);
    \draw[dashed,gray] (0,0) -- (0.8,0.6) -- (4.2,0.6); \draw[dashed,gray] (0.8,0.6) -- (0.8,1.6);
    \fill[red] (0,1) circle (2pt);
  \end{scope}}
  \draw[red,very thick] (0,0) -- (0,1);
  \draw[red,very thick] (6,1) -- (9.4,1);
\end{tikzpicture}
\end{document}
```
*Two flags on the same box: the same shaded face and the same vertex (dot), but a short edge on the left and a long edge on the right. No isometry can send one flag to the other.*

> [!note] Explanation
> An isometry preserves lengths, so it cannot send a short edge to a long one. So the flags of this box cannot all be moved to each other, and the box is not regular.

### Fact 9.3 — Isometries are determined by four points

Any $f\in\operatorname{Isom}(X)$ ($X\subseteq\mathbb R^3$) is determined by the images of $4$ points such that
- the $4$ points are not coplanar;
- no $3$ of them are collinear.

**Warning.** The interior of each face is included in a polyhedron (but not the "inside" of the whole shape).

**Remark.** The definition implies that a Platonic solid has the following features:
1. Every face is a regular $n$-gon (edges all the same length and angles all equal, by considering the action of $\operatorname{Isom}(X)$ on a face).
2. If $x\in X$ is the centre of an $n$-gon face, then $\operatorname{Stab}_{\operatorname{Isom}(X)}(x)\cong D_{2n}$ (any isometry of the face extends to an isometry of the whole solid).

### Fact 9.4 — The five Platonic solids

There are (up to similarity) $5$ Platonic solids:

| Solid | Faces | Vertices |
| --- | --- | --- |
| tetrahedron | $4$ triangles | $4$ |
| cube (hexahedron) | $6$ squares | $8$ |
| octahedron | $8$ triangles | $6$ |
| dodecahedron | $12$ pentagons | $20$ |
| icosahedron | $20$ triangles | $12$ |

### Definition — Dual Platonic solids

Two Platonic solids $X,Y$ are **dual** if $Y$ can be constructed by putting vertices at the centres of the faces of $X$ and joining vertices in adjacent faces by edges (and vice versa: you get $X$ back, up to scaling, if you do the same starting with $Y$).

### Fact 9.5 — Dual solids have the same isometry group

If $X$ and $Y$ are dual Platonic solids, then $\operatorname{Isom}(X)\cong\operatorname{Isom}(Y)$, compatibly with the duality (vertices of one $\leftrightarrow$ centres of faces of the other, as described above).

> [!note] Explanation
> From the table, the cube and octahedron are dual ($6$ faces $\leftrightarrow$ $6$ vertices, $8\leftrightarrow8$), as are the dodecahedron and icosahedron ($12\leftrightarrow12$, $20\leftrightarrow20$). The tetrahedron is dual to itself. An isometry of $X$ permutes face centres, so it is also an isometry of the dual built on them.

## 9.2 Symmetries of the tetrahedron

### Isometry group of the tetrahedron

Let $G=\operatorname{Isom}(\text{tetrahedron})$. We know:
- $G$ acts transitively on faces (and so on the centres of faces);
- the stabiliser of the centre of a face is $D_6$.

By [[Groups - Chapter 3 Group Actions#Theorem 3.6 — Orbit-stabiliser theorem|orbit-stabiliser]], $|G|=4\cdot6=24$. Consider the homomorphism
$$\varphi:G\to\operatorname{Sym}(\text{vertices of the tetrahedron})\cong S_4.$$
Suppose $\varphi(g)=\mathrm{id}$. Then $g$ fixes each vertex, so by Fact 9.3, $g=e$. (Alternatively: as $g$ preserves distances, it preserves each edge pointwise, and for the same reason it preserves each face pointwise.) Upshot: $\ker\varphi=1$. So by the [[Groups - Chapter 6 Quotients#Theorem 6.5 — Isomorphism theorem|isomorphism theorem]],
$$G\cong\operatorname{Im}\varphi\le S_4,$$
and as $|G|=|S_4|=24$, we get $G\cong S_4$.

> [!note] Explanation
> The $4$ vertices of a tetrahedron are not coplanar and no $3$ are collinear, so Fact 9.3 applies. $D_6$ is the symmetry group of the triangular face (order $6$), by Remark 2 above.

**Aside: where is $A_4$?** $A_4$ is generated by $3$-cycles. A rotation about the axis $\ell$ through a vertex and the centre of the opposite face, by angle $\frac{2\pi}3$, cycles the other three vertices. We get all $3$-cycles this way.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[>=latex]
  \coordinate (T) at (0,2); \coordinate (A) at (-1.2,0.3); \coordinate (B) at (0.3,0); \coordinate (C) at (1.1,0.55);
  \draw (T) -- (A) -- (B) -- (C) -- (T) -- (B); \draw[dashed] (A) -- (C);
  \draw[blue] (0,2.3) -- (0,-0.9) node[below] {\small$\ell$};
  \draw[red,->] (-1.4,-0.35) arc (200:340:1.45 and 0.5);
  \node[red] at (-1.45,0.2) {\small 1}; \node[red] at (0.35,-0.3) {\small 2}; \node[red] at (1.35,0.7) {\small 3};
\end{tikzpicture}
\end{document}
```
*Rotating by $\frac{2\pi}3$ about the axis $\ell$ through the top vertex permutes the three bottom vertices cyclically.*

**Note.** $A_4$ is the subgroup of symmetries generated by all rotations. These are the symmetries which preserve orientation. (To realise a reflection physically you would need to break open the tetrahedron and reassemble it; the elements of $A_4$ need no such thing.)

## 9.3 Symmetries of the cube and octahedron

Let $G=\operatorname{Isom}(\text{cube})$. Recall that by orbit-stabiliser (looking at centres of faces), $|G|=6\cdot8=48$.

By Example Sheet 3, Q1, $G$ acts on the set of $4$ "big" diagonals of the cube. This gives a homomorphism $\varphi:G\to S_4$.

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}
  \coordinate (A) at (0,0); \coordinate (B) at (2,0); \coordinate (C) at (2,2); \coordinate (D) at (0,2);
  \coordinate (E) at (0.8,0.6); \coordinate (F) at (2.8,0.6); \coordinate (G) at (2.8,2.6); \coordinate (H) at (0.8,2.6);
  \draw (A) -- (B) -- (C) -- (D) -- cycle; \draw (B) -- (F) -- (G) -- (C); \draw (D) -- (H) -- (G);
  \draw[gray,dashed] (A) -- (E) -- (F); \draw[gray,dashed] (E) -- (H);
  \draw[red,thick] (A) -- (G); \draw[blue,thick] (B) -- (H); \draw[orange,thick] (C) -- (E); \draw[green!60!black,thick] (D) -- (F);
\end{tikzpicture}
\end{document}
```
*The four big diagonals of the cube, each joining a vertex to the opposite vertex. Every isometry of the cube permutes them.*

Let $G_0\le G$ be the subgroup generated by the rotational symmetries. Observe that $\operatorname{Im}(\varphi|_{G_0})\le S_4$ contains all transpositions: a rotation through $\pi$ about the axis through the midpoints of two opposite edges swaps two big diagonals and fixes the other two.

### Isometry group of the cube

- By the [[Groups - Chapter 6 Quotients#Theorem 6.5 — Isomorphism theorem|isomorphism theorem]],
$$|\ker\varphi|=\frac{48}{24}=2,$$
so $\ker\varphi\cong C_2$. It must be generated by $-I$ (the **central inversion** $\mathbf x\mapsto-\mathbf x$).
- $-I$ commutes with all the rotations, so the [[Groups - Chapter 5 Finite Groups#Theorem 5.1 — Direct product theorem|direct product theorem]] gives
$$G\cong G_0\times C_2\cong S_4\times C_2.$$

**Exercise.** Translate this argument in terms of the octahedron.

> [!note] Explanation
> The transpositions generate $S_4$, so $\varphi$ is onto and $|\operatorname{Im}\varphi|=24$. The central inversion sends each big diagonal to itself (reversing it), so $-I\in\ker\varphi$, and it is the non-identity element of the kernel. Rotations have determinant $1$ and $\det(-I)=-1$, so $G_0\cap\{\pm I\}=\{I\}$; hence $\varphi$ is injective on $G_0$, and $G_0\cong\varphi(G_0)=S_4$ has order $24$. Then $G_0\{\pm I\}$ has $24\cdot2=48=|G|$ elements, so all three conditions of the direct product theorem hold.

## 9.4 Symmetries of the dodecahedron and icosahedron (non-examinable)

### Isometry group of the dodecahedron

Let $G=\operatorname{Isom}(\text{dodecahedron})$.
- The centre $x$ of a face has $|Gx|=12$ and $|\operatorname{Stab}_G(x)|=10$, so by orbit–stabiliser
$$|G|=12\times10=120.$$
- There are $5$ cubes inscribed in a dodecahedron. Permuting them gives a homomorphism
$$\varphi:G\to S_5.$$
- $\operatorname{Im}\varphi$? Guess $A_5$. It contains all the $3$-cycles: if $\ell$ is the diagonal through a vertex, $\operatorname{Rot}_\ell\big(\frac{2\pi}3\big)$ induces the cycle $(1\,2\,3)$ on the cubes. So
$$A_5\le\operatorname{Im}\varphi\le S_5.$$
- $\ker\varphi$? $C_2\cong\{\pm I\}\le\ker\varphi$. Using the isomorphism theorem, the only possibility is
$$\ker\varphi\cong C_2,\qquad\operatorname{Im}\varphi\cong A_5\cong\varphi(G_0),$$
where $G_0$ is the subgroup of rotational symmetries.
- As $-I$ commutes with everything, by the direct product theorem
$$G\cong G_0\times C_2\cong A_5\times C_2.$$

```tikz
\usepackage{tikz}
\begin{document}
\begin{tikzpicture}[scale=1.1]
  \foreach \k in {0,...,4} {
    \coordinate (P\k) at ({90+72*\k}:1);
  }
  \foreach \j in {0,...,9} {
    \coordinate (Q\j) at ({90+36*\j}:1.8);
  }
  \draw[blue,thick] (P0)--(P1)--(P2)--(P3)--(P4)--cycle;
  \draw[blue,thick] (Q0)--(Q1)--(Q2)--(Q3)--(Q4)--(Q5)--(Q6)--(Q7)--(Q8)--(Q9)--cycle;
  \draw[blue,thick] (P0)--(Q0); \draw[blue,thick] (P1)--(Q2); \draw[blue,thick] (P2)--(Q4); \draw[blue,thick] (P3)--(Q6); \draw[blue,thick] (P4)--(Q8);
\end{tikzpicture}
\end{document}
```
*A dodecahedron seen along the axis through the centre of a face: the front face (inner pentagon) and the five faces around it; the outline is a decagon.*

> [!note] Explanation
> The stabiliser of a face centre is the symmetry group $D_{10}$ of the pentagonal face, of order $10$. Since $|\operatorname{Im}\varphi|=120/|\ker\varphi|$ is $60$ or $120$, and $|\ker\varphi|\ge2$, we get $|\operatorname{Im}\varphi|=60$, so $\operatorname{Im}\varphi=A_5$ and $\ker\varphi=\{\pm I\}$. Each vertex lies on exactly two of the five cubes; the rotation fixes these two and, not being in the kernel, cycles the other three. The central inversion fixes each inscribed cube, which is why it lies in the kernel. By duality ([[#Fact 9.5 — Dual solids have the same isometry group|Fact 9.5]]), the icosahedron has the same isometry group.
