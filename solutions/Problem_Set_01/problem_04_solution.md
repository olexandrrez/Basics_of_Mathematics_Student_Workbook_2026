# Problem 4 — Solution

## 1. Problem Statement

Let
$$A=\begin{pmatrix}1&0&2\\-1&3&1\end{pmatrix},\qquad B=\begin{pmatrix}2&1\\0&-1\\1&2\end{pmatrix}.$$
Calculate $(AB)^T$ and verify $(AB)^T=B^TA^T$.

## 2. Theoretical Background and Concepts

The transpose $M^T$ is obtained by turning rows into columns: $(M^T)_{ij}=m_{ji}$; an $m\times n$ matrix becomes $n\times m$. For a product, the transpose reverses the order of the factors:
$$(AB)^T=B^TA^T.$$
Here $A$ is $2\times3$ and $B$ is $3\times2$, so $AB$ is $2\times2$; also $B^T$ is $2\times3$ and $A^T$ is $3\times2$, so $B^TA^T$ is $2\times2$ as well.

## 3. Detailed Step-by-Step Solution

**Product.**
$$AB=\begin{pmatrix}1\cdot2+0\cdot0+2\cdot1&1\cdot1+0\cdot(-1)+2\cdot2\\(-1)\cdot2+3\cdot0+1\cdot1&(-1)\cdot1+3\cdot(-1)+1\cdot2\end{pmatrix}=\begin{pmatrix}4&5\\-1&-2\end{pmatrix}.$$

**Transpose.**
$$(AB)^T=\boxed{\begin{pmatrix}4&-1\\5&-2\end{pmatrix}}.$$

**Right-hand side.**
$$B^T=\begin{pmatrix}2&0&1\\1&-1&2\end{pmatrix},\qquad A^T=\begin{pmatrix}1&-1\\0&3\\2&1\end{pmatrix},$$
$$B^TA^T=\begin{pmatrix}2+0+2&-2+0+1\\1+0+4&-1-3+2\end{pmatrix}=\begin{pmatrix}4&-1\\5&-2\end{pmatrix}.$$

## 4. Verification and Consistency Checks

The two independently computed matrices coincide entry by entry, so $(AB)^T=B^TA^T$ holds for this example. The dimensions are consistent: both sides are $2\times2$. Note that the "unreversed" product $A^TB^T$ would be $3\times3$, so it could not equal $(AB)^T$ — this is why the order must be reversed.
