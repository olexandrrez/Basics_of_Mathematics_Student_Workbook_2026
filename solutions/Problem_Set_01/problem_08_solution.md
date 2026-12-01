# Problem 8 — Solution

## 1. Problem Statement

For
$$A=\begin{pmatrix}2&1&0\\-1&3&2\\1&0&4\end{pmatrix},$$
find the minor $M_{23}$ and cofactor $C_{23}$. Explain their sign difference.

## 2. Theoretical Background and Concepts

The **minor** $M_{ij}$ is the determinant of the submatrix obtained by deleting row $i$ and column $j$. The **cofactor** attaches a position sign:
$$C_{ij}=(-1)^{i+j}M_{ij}.$$
The signs form a checkerboard pattern $\begin{smallmatrix}+&-&+\\-&+&-\\+&-&+\end{smallmatrix}$; when $i+j$ is odd, the cofactor is the negative of the minor.

## 3. Detailed Step-by-Step Solution

Delete row 2 and column 3:
$$\begin{pmatrix}2&1\\1&0\end{pmatrix},\qquad M_{23}=2\cdot0-1\cdot1=-1.$$
Position $(2,3)$ has $i+j=5$, which is odd:
$$C_{23}=(-1)^{5}M_{23}=-(-1)=1.$$

**Answer:** $\boxed{M_{23}=-1,\ C_{23}=1}$. They have opposite signs because the index sum $2+3$ is odd, so the cofactor sign factor is $-1$.

## 4. Verification and Consistency Checks

Use the cofactor in a full expansion along row 2 and compare with the known determinant (30, from Problem 7):
$$C_{21}=-\begin{vmatrix}1&0\\0&4\end{vmatrix}=-4,\quad C_{22}=+\begin{vmatrix}2&0\\1&4\end{vmatrix}=8,\quad C_{23}=1,$$
$$\det A=(-1)(-4)+3\cdot8+2\cdot1=4+24+2=30.$$
The expansion reproduces the determinant, confirming $C_{23}=1$.
