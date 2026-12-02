---
title: Study Guide
material_type: study guide
date: 2026-10-22
tags: [index]
---

# Study Guide

> [!abstract] How to use these notes
> Each **lecture note** follows the lecturer's sections and opens with a **Results index**: every definition, lemma, proposition, theorem and corollary has its own heading, so you can jump to it from the index, the Obsidian outline, or a link like `[[Groups - Chapter 1 Examples and Definitions#Lemma 1.6 — Sock and shoe lemma]]`. **Concept notes** are short summaries that link back to the full proofs. `> [!todo]` marks something still to fill in or check.

## Numbers and Sets

| Chapter | Main results |
| --- | --- |
| [[Numbers and Sets - Chapter 0 Proofs]] | proofs vs non-proofs; contrapositive; truth tables; negating quantifiers |
| [[Numbers and Sets - Chapter 1 Elementary Number Theory]] | induction & WOP (Thm 1); primes (Prop 2, Thm 3); Euclid (Prop 5, Thm 6); Bézout (Thm 7, Cor 8); Euclid's lemma (Prop 4); FTA (Thm 9); units mod $n$ (Props 10, 10′, Cor 11); CRT (Thm 12); Euler's $\varphi$, Fermat's little theorem (Thm 13, 13′), Lemma 14, Wilson (Thm 15), $-1$ as a square (Prop 16), RSA |
| [[Numbers and Sets - Chapter 2 The Reals]] | $\sqrt2$ is irrational (Prop 1); axioms of $\mathbb R$, $\sup$ and $\inf$; Archimedes; $\sqrt2\in\mathbb R$; density of $\mathbb Q$ and of the irrationals; sequences, limits, uniqueness of limits; monotone convergence (Thm 5); Props 6–7; series, geometric and harmonic, $\sum\frac1{n^2}$; decimal expansions, periodic $\iff$ rational; Euler's number $e$ irrational (Prop 8); algebraic and transcendental numbers, Liouville (Thm 9); complex numbers, fields |
| [[Numbers and Sets - Chapter 3 Sets, Functions and Relations]] | sets, subsets, union, intersection, difference; distributive laws; families; Cartesian product; power set; Russell's paradox; finite sets, $2^n$ subsets, binomial coefficients, binomial theorem; inclusion–exclusion; functions, injective/surjective/bijective, image, preimage; composition, left and right inverses, invertible iff bijective; relations, equivalence relations and classes, partitions (Thm 5), quotients |
| [[Numbers and Sets - Chapter 4 Countability]] | countable and countably infinite sets; $\mathbb Z$ countable; subsets of $\mathbb N$ (Lemma 1); injection/surjection criteria (Thm 2, Cor 3); $\mathbb N\times\mathbb N$, $\mathbb Z^k$ (Thm 4, Cor 5); countable unions, $\mathbb Q$ (Thm 6); algebraic numbers (Thm 7); $\mathbb R$ uncountable, diagonal argument (Thm 8, Cor 9); $\mathcal P(\mathbb N)$ and $\mathcal P(X)$ (Thms 10, 11); injections vs surjections (Lemma 12); Schröder–Bernstein (Thm 13) |
| [[Numbers and Sets - Bonus Lecture Distribution of Primes]] | Riemann zeta function and the Riemann Hypothesis; Prime Number Theorem; Chebyshev's theorem with both bounds via $\binom{2n}n$ |

Concepts, in order: [[Logical Connectives and Quantifiers]] → [[Proof by Contradiction and Contraposition]] → [[Natural Numbers and Mathematical Induction]] → [[Divisibility and Prime Numbers]] → [[Greatest Common Divisors and Euclid's Algorithm]] → [[Bezout's Identity and Linear Diophantine Equations]] → [[Modular Arithmetic]] → [[Real Numbers and the Least Upper Bound Axiom]] → [[Sequences and Limits]] → [[Sets and Set Operations]] → [[Binomial Coefficients]] → [[Equivalence Relations]] → [[Countable Sets]] · also [[Fibonacci Numbers]]

Sheets: [[Numbers and Sets - Introductory Sheet 2026]] · [[Numbers and Sets 0 - Handwritten Attempts]]

## Vectors and Matrices

| Chapter | Main results |
| --- | --- |
| [[Vectors and Matrices - Chapter 1 Complex Numbers]] | modulus & triangle inequality; De Moivre; $e^z$ and Euler's formula; roots of unity; power series; logs and powers; lines, circles, transformations; Riemann sphere |
| [[Vectors and Matrices - Chapter 2 Vectors]] | dot product, Cauchy–Schwarz; orthonormal bases; cross & triple products; lines & planes; index notation, $\varepsilon$ identities; spherical cosine rule; vector spaces, subspaces, linear independence, bases and dimension; complex inner products, orthogonality, function-space inner product |
| [[Vectors and Matrices - Chapter 3 Matrices]] | linear maps; image, kernel; rank–nullity; matrix of a linear map; rotations, reflections, Rodrigues' formula, projections, dilations, shears; matrix product, inverses, transpose, adjoint, (anti-)symmetric and (anti-)Hermitian matrices; trace; orthogonal and unitary matrices; determinants in 2D and 3D; permutations and sign; alternating forms; Leibniz formula and properties of $\det$; volume scaling; minors, cofactors, Laplace expansion, adjugate; linear systems, Cramer's rule, $\mathbf x_0+\ker A$, rank test; square and rectangular systems; computational cost; Gaussian elimination, pivots, $\det$ by elimination; chapter summary |
| [[Vectors and Matrices - Chapter 4 Eigenvalues and Eigenvectors]] | eigenvectors, eigenvalues; characteristic polynomial; trace and determinant from eigenvalues; triangular and diagonal matrices; change of basis, similar matrices; eigenspaces, algebraic and geometric multiplicity, defect; independence of eigenvectors; diagonalisation criterion; constructing $P$, powers and polynomials of matrices; Jordan forms in dimension 2, Jordan blocks and the Jordan canonical form; Hermitian matrices, Gram–Schmidt, spectral theorem; quadratic forms and principal axes; functions of a matrix; Cayley–Hamilton (general proof); general change of basis; quadrics and conics, recipe, foci, eccentricity, polar form; quadric surfaces; conic sections; $O(n)$, $SO(n)$, active vs passive; Minkowski form, Lorentz boosts, time dilation, length contraction |

Concepts: [[Complex Numbers]] → [[De Moivre's Theorem]] → [[Triangle Inequality for Complex Numbers]] → [[Fundamental Theorem of Algebra]] → [[Complex Exponential and Trigonometric Functions]] → [[Roots of Unity]] → [[Complex Logarithms and Powers]] → [[Vectors and Linear Span]] → [[Real Inner Products and Cauchy-Schwarz]] → [[Orthonormal Bases and Vector Coordinates]] → [[Cross Products and Scalar Triple Products]] → [[Lines, Planes and Vector Equations]] → [[Kronecker Delta, Levi-Civita Symbol and Einstein Summation - A First-Year Guide]] → [[Linear Maps and Matrices]] → [[Eigenvalues and Eigenvectors]]

## Groups

| Chapter | Main results |
| --- | --- |
| [[Groups - Chapter 1 Examples and Definitions]] | axioms (Def 1.4, Prop 1.5); $\operatorname{Sym}(X)$ (Prop 1.13); subgroups of $\mathbb Z$ (Prop 1.16); $\langle X\rangle$ (Def 1.17); isometries & $D_{2n}$ (Props 1.20, 1.25); homomorphisms, image/kernel (Prop 1.33, Lemma 1.35); cyclic groups (Thm 1.38); recognising $D_{2n}$ (Lemma 1.40, Cor 1.41) |
| [[Groups - Chapter 2 Lagrange's Theorem]] | cosets (Def 2.2, Lemma 2.3, 2.4); index; Lagrange (Thm 2.1, 2.6); $\operatorname{ord}(g)\mid\lvert G\rvert$ (Cor 2.7); $g^{\lvert G\rvert}=e$, prime order (Cor 2.8, 2.9); $\mathbb Z_n^\times$, Fermat–Euler (Def 2.10, Thm 2.11) |
| [[Groups - Chapter 3 Group Actions]] | group actions (Def 3.1); actions $=$ homomorphisms to $\operatorname{Sym}(X)$ (Thm 3.2); Cayley (Thm 3.3); orbits and stabilisers (Def 3.4, Prop 3.5); orbit–stabiliser (Thm 3.6), counting (Cor 3.7), cube symmetries, Cauchy's theorem (Thm 3.8); conjugation, conjugacy classes, centraliser, centre (Defs 3.9–3.12) |
| [[Groups - Chapter 4 The Möbius Group]] | Riemann sphere (Def 4.1); Möbius transformations (Def 4.2); composition as matrix product; the Möbius group (Thm 4.3); fixed points (Def 4.4), three-point lemma (Lemma 4.5, 4.6), conjugacy to dilation/translation (Cor 4.7), generators (Prop 4.8); circles (Def 4.9, Thm 4.10); cross-ratio (Def 4.11, Prop 4.12, Cor 4.13) |
| [[Groups - Chapter 5 Finite Groups]] | groups of small order; direct products, Klein four-group; direct product theorem (Thm 5.1); order 4 (Lemma 5.2), CRT (Thm 5.3), order 6 (Lemma 5.4), quaternion group, order 8 (Lemma 5.6) |
| [[Groups - Chapter 6 Quotients]] | normal subgroups (Def 6.1), $gH=Hg$ (Lemma 6.2), quotient groups (Thm 6.3, Def 6.4); isomorphism theorem (Thm 6.5); simple groups (Def 6.6) |
| [[Groups - Chapter 7 Permutations]] | cycles (Def 7.1, 7.2); disjoint cycle decomposition (Thm 7.3); cycle type, order (Def 7.4); transpositions generate $S_n$ (Thm 7.6); adjacent transpositions (Def 7.7, Lemma 7.8); sign (Lemma 7.9, Thm 7.10); $A_n$ (Def 7.11, Lemma 7.12); conjugacy in $S_n$ (Thm 7.13); centralisers, class sizes in $S_4$, $S_5$; classes in $A_n$ (Lemma 7.14); $A_5$ is simple (Thm 7.15) |
| [[Groups - Chapter 8 Matrices]] | $GL_n$ (Lemma 8.1, Def 8.2); $\det$ a homomorphism (Lemma 8.3); $SL_n$, $GL_n/SL_n\cong\mathbb R^\times$ (Def 8.4); conjugation action and change of basis (Prop 8.5); $\mathcal M\cong GL_2(\mathbb C)/D$ (Prop 8.6); $O(n)$, polarisation, orthogonal matrices (Def 8.7, Lemmas 8.8–8.10); $SO(n)$ (Def 8.11); reflections (Def 8.12, Lemma 8.13); products of reflections (Thm 8.14); $O(2)$, $SO(3)$ (Lemmas 8.15, 8.16) |
| [[Groups - Chapter 9 Platonic Solids]] | isometry groups; Platonic solids (regular convex polyhedra); four-point determination (Fact 9.3); the five solids and duality (Facts 9.4, 9.5); tetrahedron $\cong S_4$, $A_4$; cube $\cong S_4\times C_2$; dodecahedron $\cong A_5\times C_2$ (non-examinable) |

Concepts: [[Groups]] → [[Bijections and Permutations]] → [[Subgroups and Generated Subgroups]] → [[Isometries and Dihedral Groups]] → [[Homomorphisms and Isomorphisms]] → [[Cyclic Groups and Element Orders]] → [[Cosets and Lagrange's Theorem]] → [[Group Actions]] → [[Möbius Transformations]] → [[Direct Products of Groups]] → [[Normal Subgroups and Quotients]] · also [[Latin Squares]]

Sheets: [[Groups - Example Sheet 1 2025]] · [[Groups - Introductory Sheet 2026]] · [[Groups 0 - Handwritten Attempts]]

## Differential Equations

| Chapter | Main results |
| --- | --- |
| [[Differential Equations - Chapter 1 Introduction and Basic Calculus]] | limits; $O$ and $o$; chain/product/Leibniz rules; Taylor's theorem; L'Hôpital |
| [[Differential Equations - Chapter 2 Integration]] | Riemann sums and area; FTC; substitution; by parts |
| [[Differential Equations - Chapter 3 Partial Differentiation]] | partial derivatives, Schwarz; multivariate chain rule; implicit differentiation, cyclic & reciprocal rules; Leibniz integral rule |
| [[Differential Equations - Chapter 4 First-Order Linear Differential Equations]] | $\exp$ as eigenfunction; linear independence; constant-coefficient ODEs; forward Euler; series solutions; forced equations; integrating factor; resonance; separable and exact nonlinear ODEs; solution curves, slope fields, isoclines; fixed points and stability; autonomous equations, phase portraits, logistic equation; discrete fixed points, logistic map, cobweb diagrams |
| [[Differential Equations - Chapter 5 Higher Order Linear ODEs]] | linear operators and superposition; CF + PI; characteristic equation; distinct, complex and repeated roots; detuning; reduction of order; phase space; Wronskian; Abel's theorem; equidimensional ODEs; trial P.I.s; resonance; variation of parameters; damped mass–spring system: light, critical, heavy damping; transient and steady state; impulses, Dirac delta, jump condition; Heaviside step; discrete equations, Fibonacci; series solutions, singular points, Fuchs' theorem, Frobenius series, indicial equation; second solutions and the $\ln$ term |
| [[Differential Equations - Chapter 6 Multivariate Functions Applications]] | gradient, directional derivative, properties of $\nabla f$; stationary points: maximum, minimum, saddle; multivariate Taylor series, Hessian; definiteness, eigenvalues, signature and Sylvester's criterion; contours near stationary points; systems of linear ODEs, matrix methods; phase portraits: saddles, nodes, spirals, centres; nonlinear systems and linearisation, predator–prey; first-order wave equation, characteristics; second-order wave equation, $f(x+ct)+g(x-ct)$; diffusion equation and the error function |

Concepts: [[Limits, Big O and Little o - A First-Year Guide]] → [[Differentiation Rules]] → [[Taylor Series and Taylor's Theorem]] → [[L'Hôpital's Rule]] → [[Riemann Integration and the Fundamental Theorem of Calculus]] → [[Integration by Substitution and by Parts]] → [[Partial Derivatives and the Multivariate Chain Rule]] → [[Implicit Differentiation]] → [[Differentiation Under the Integral Sign]] → [[First-Order Linear Differential Equations]] → [[Forward Euler Method]] → [[Separable and Exact First-Order ODEs]] → [[Fixed Points and Stability]] → [[Second-Order Linear ODEs with Constant Coefficients]] → [[Dirac Delta Function]] → [[Series Solutions of ODEs]] → [[Gradient and Stationary Points]]

Sheets: [[Differential Equations - Examples Sheet 1 2026]] · [[Differential Equations - Examples Sheet 1 Handwritten Proofs]]

## Conventions

- $\mathbb N=\{1,2,3,\dots\}$. Function composition is right to left.
- $\log z$ is the principal complex logarithm, $\operatorname{Log}z$ the set of all logarithms, $\arg z\in(-\pi,\pi]$.
- $f_{xy}=(f_x)_y=\frac{\partial^2f}{\partial y\,\partial x}$ ($x$ first).
- "Proper" subgroup/factor excludes both the trivial and the whole object.
