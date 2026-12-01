# Problem 2 — Solution

## 1. Problem Statement

Find the inverse of
$$A=\begin{pmatrix}1&1&0\\0&1&1\\0&0&1\end{pmatrix}.$$
Show the row operations or solve $AX=I$.

## 2. Theoretical Background and Concepts

The inverse $X=A^{-1}$ satisfies $AX=I$. Column $j$ of $X$ is the solution of $Ax=e_j$, where $e_j$ is the $j$-th column of $I$. A triangular matrix is invertible when all its diagonal entries are nonzero (its determinant is their product), and the systems $Ax=e_j$ are then solved quickly by **back-substitution** (from the last equation upward).

## 3. Detailed Step-by-Step Solution

$\det A=1\cdot1\cdot1=1\neq0$, so $A^{-1}$ exists. For $x=(x_1,x_2,x_3)^T$ the system $Ax=e_j$ reads
$$x_1+x_2=(e_j)_1,\qquad x_2+x_3=(e_j)_2,\qquad x_3=(e_j)_3.$$

- $e_1=(1,0,0)^T$: $x_3=0$, $x_2=0-x_3=0$, $x_1=1-x_2=1$. Column $(1,0,0)^T$.
- $e_2=(0,1,0)^T$: $x_3=0$, $x_2=1-0=1$, $x_1=0-1=-1$. Column $(-1,1,0)^T$.
- $e_3=(0,0,1)^T$: $x_3=1$, $x_2=0-1=-1$, $x_1=0-(-1)=1$. Column $(1,-1,1)^T$.

Therefore
$$A^{-1}=\boxed{\begin{pmatrix}1&-1&1\\0&1&-1\\0&0&1\end{pmatrix}}.$$

## 4. Verification and Consistency Checks

$$AA^{-1}=\begin{pmatrix}1&1&0\\0&1&1\\0&0&1\end{pmatrix}\begin{pmatrix}1&-1&1\\0&1&-1\\0&0&1\end{pmatrix}
=\begin{pmatrix}1&-1+1&1-1\\0&1&-1+1\\0&0&1\end{pmatrix}=I_3.$$
The inverse of an upper-triangular matrix is again upper triangular with reciprocal diagonal entries (here all 1), which matches the result.
