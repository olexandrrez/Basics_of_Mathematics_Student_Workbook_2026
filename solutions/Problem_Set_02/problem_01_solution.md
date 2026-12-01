# Problem 1 — Solution

## 1. Problem Statement

Find $A^{-1}$ for
$$A=\begin{pmatrix}3&1\\2&1\end{pmatrix}$$
and verify $AA^{-1}=I$.

## 2. Theoretical Background and Concepts

A square matrix is invertible exactly when $\det A\neq0$. For a $2\times2$ matrix $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ with $ad-bc\ne0$,
$$A^{-1}=\frac1{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}:$$
swap the diagonal entries, change the signs of the off-diagonal entries and divide by the determinant.

## 3. Detailed Step-by-Step Solution

$$\det A=3\cdot1-1\cdot2=1\neq0,$$
so the inverse exists. Applying the formula:
$$A^{-1}=\frac11\begin{pmatrix}1&-1\\-2&3\end{pmatrix}=\boxed{\begin{pmatrix}1&-1\\-2&3\end{pmatrix}}.$$

## 4. Verification and Consistency Checks

$$AA^{-1}=\begin{pmatrix}3&1\\2&1\end{pmatrix}\begin{pmatrix}1&-1\\-2&3\end{pmatrix}=\begin{pmatrix}3-2&-3+3\\2-2&-2+3\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}=I_2.$$
The other order also works: $A^{-1}A=\begin{pmatrix}3-2&1-1\\-6+6&-2+3\end{pmatrix}=I_2$. Moreover $\det A^{-1}=3-2=1=1/\det A$, as required.
