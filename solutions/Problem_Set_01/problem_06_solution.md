# Problem 6 — Solution

## 1. Problem Statement

For which real values of $t$ is
$$A(t)=\begin{pmatrix}t&2\\3&t-1\end{pmatrix}$$
singular?

## 2. Theoretical Background and Concepts

A square matrix is **singular** (not invertible) exactly when its determinant is zero. For a $2\times2$ matrix,
$$\det\begin{pmatrix}a&b\\c&d\end{pmatrix}=ad-bc.$$

## 3. Detailed Step-by-Step Solution

$$\det A(t)=t(t-1)-2\cdot3=t^2-t-6.$$
Factor the quadratic (two numbers with product $-6$ and sum $-1$ are $-3$ and $2$):
$$t^2-t-6=(t-3)(t+2).$$
The determinant vanishes when $t=3$ or $t=-2$.

**Answer:** $A(t)$ is singular for $\boxed{t\in\{-2,\,3\}}$ and invertible for all other real $t$.

## 4. Verification and Consistency Checks

- $t=3$: $A(3)=\begin{pmatrix}3&2\\3&2\end{pmatrix}$ has two equal rows, so $\det=6-6=0$.
- $t=-2$: $A(-2)=\begin{pmatrix}-2&2\\3&-3\end{pmatrix}$; the second row is $-\tfrac32$ times the first, so $\det=6-6=0$.
- For a different value, e.g. $t=0$: $\det=0-6=-6\neq0$, so the matrix is invertible, consistent with the answer.
