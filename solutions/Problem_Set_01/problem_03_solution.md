# Problem 3 — Solution

## 1. Problem Statement

For
$$A=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad B=\begin{pmatrix}3&0\\2&1\end{pmatrix},$$
find $AB$ and $BA$. Does multiplication commute for this pair?

## 2. Theoretical Background and Concepts

The entry $(AB)_{ij}$ is the dot product of row $i$ of $A$ with column $j$ of $B$: $(AB)_{ij}=\sum_k a_{ik}b_{kj}$. Matrix multiplication is generally **not commutative**: even when both $AB$ and $BA$ are defined and have the same size, they may differ. Two matrices commute only if $AB=BA$.

## 3. Detailed Step-by-Step Solution

$$AB=\begin{pmatrix}1\cdot3+1\cdot2&1\cdot0+1\cdot1\\0\cdot3+1\cdot2&0\cdot0+1\cdot1\end{pmatrix}=\boxed{\begin{pmatrix}5&1\\2&1\end{pmatrix}}.$$
Reversing the order:
$$BA=\begin{pmatrix}3\cdot1+0\cdot0&3\cdot1+0\cdot1\\2\cdot1+1\cdot0&2\cdot1+1\cdot1\end{pmatrix}=\boxed{\begin{pmatrix}3&3\\2&3\end{pmatrix}}.$$
Since $AB\ne BA$, multiplication does **not** commute for this pair.

## 4. Verification and Consistency Checks

Both products are $2\times2$, as expected for two $2\times2$ factors. Their $(1,1)$ entries already differ (5 versus 3), which is enough to conclude $AB\neq BA$. Determinants give an independent check: $\det A=1$, $\det B=3$, and $\det(AB)=5-2=3=\det(BA)=9-6=3=\det A\det B$, so both products are consistent with the product rule for determinants.
