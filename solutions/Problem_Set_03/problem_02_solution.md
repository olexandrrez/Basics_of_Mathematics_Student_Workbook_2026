# Problem 2 — Solution

## 1. Problem Statement

In $\mathbb R^2$, let $b_1=(1,1)$ and $b_2=(1,-1)$. Show that they form a basis and find the coordinates of $w=(4,2)$ in this basis.

## 2. Theoretical Background and Concepts

A **basis** of $\mathbb R^2$ is a set of two linearly independent vectors; then every vector can be written uniquely as $w=\alpha b_1+\beta b_2$, and $(\alpha,\beta)$ are the **coordinates** of $w$ in this basis. Two vectors in $\mathbb R^2$ are linearly independent exactly when the determinant of the matrix with these vectors as columns is nonzero.

## 3. Detailed Step-by-Step Solution

**Basis.**
$$\det\begin{pmatrix}1&1\\1&-1\end{pmatrix}=-1-1=-2\neq0,$$
so $b_1,b_2$ are linearly independent; two independent vectors in the 2-dimensional space $\mathbb R^2$ form a basis.

**Coordinates.** From $w=\alpha b_1+\beta b_2$:
$$(\alpha+\beta,\ \alpha-\beta)=(4,2)\quad\Longrightarrow\quad\begin{cases}\alpha+\beta=4,\\\alpha-\beta=2.\end{cases}$$
Adding gives $2\alpha=6$, so $\alpha=3$; then $\beta=1$.
$$[w]_{\{b_1,b_2\}}=\boxed{(3,1)},\qquad w=3b_1+b_2.$$

The diagram shows the reconstruction: $3b_1=(3,3)$ followed by $b_2=(1,-1)$ ends at $w=(4,2)$.

![Basis vectors and their linear combination forming w](figures/problem_02_basis.svg)

## 4. Verification and Consistency Checks

$3(1,1)+1\cdot(1,-1)=(4,2)=w$ ✓. Because $b_1\perp b_2$ ($b_1\cdot b_2=1-1=0$), the coordinates can also be found by projections: $\alpha=\dfrac{w\cdot b_1}{\|b_1\|^2}=\dfrac{6}{2}=3$ and $\beta=\dfrac{w\cdot b_2}{\|b_2\|^2}=\dfrac{2}{2}=1$ — the same result.
