# Problem 6 — Solution

## 1. Problem Statement

For $u=(1,2,0)$ and $v=(0,1,3)$, compute $u\times v$ and check that the result is perpendicular to both vectors.

## 2. Theoretical Background and Concepts

The cross product of vectors in $\mathbb R^3$ is
$$u\times v=\begin{vmatrix}\mathbf i&\mathbf j&\mathbf k\\u_1&u_2&u_3\\v_1&v_2&v_3\end{vmatrix}=(u_2v_3-u_3v_2,\ u_3v_1-u_1v_3,\ u_1v_2-u_2v_1).$$
It is perpendicular to both $u$ and $v$, and its length equals the area of the parallelogram spanned by $u$ and $v$.

## 3. Detailed Step-by-Step Solution

$$u\times v=(2\cdot3-0\cdot1,\ 0\cdot0-1\cdot3,\ 1\cdot1-2\cdot0)=\boxed{(6,-3,1)}.$$

Perpendicularity:
$$u\cdot(u\times v)=1\cdot6+2(-3)+0\cdot1=0,\qquad v\cdot(u\times v)=0\cdot6+1(-3)+3\cdot1=0.$$
Both dot products vanish, so $u\times v$ is perpendicular to $u$ and to $v$.

## 4. Verification and Consistency Checks

Lagrange's identity checks the length: $\|u\times v\|^2=36+9+1=46$, and $\|u\|^2\|v\|^2-(u\cdot v)^2=5\cdot10-2^2=46$ ✓. Anticommutativity: $v\times u=(1\cdot0-3\cdot2,\ 3\cdot1-0\cdot0,\ 0\cdot2-1\cdot1)=(-6,3,-1)=-(u\times v)$ ✓.
