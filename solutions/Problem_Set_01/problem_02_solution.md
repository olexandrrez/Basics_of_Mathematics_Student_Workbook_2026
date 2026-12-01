# Problem 2 — Solution

## 1. Problem Statement

Calculate $2A-3B$ for
$$A=\begin{pmatrix}2&-1\\3&4\end{pmatrix},\qquad B=\begin{pmatrix}1&2\\-2&0\end{pmatrix}.$$

## 2. Theoretical Background and Concepts

Multiplying a matrix by a scalar multiplies every entry by that scalar: $(kA)_{ij}=k\,a_{ij}$. Matrices of the same size are added or subtracted entry by entry: $(A-B)_{ij}=a_{ij}-b_{ij}$. Hence $(2A-3B)_{ij}=2a_{ij}-3b_{ij}$.

## 3. Detailed Step-by-Step Solution

Both matrices are $2\times2$, so the expression is defined.

Scalar multiples:
$$2A=\begin{pmatrix}4&-2\\6&8\end{pmatrix},\qquad 3B=\begin{pmatrix}3&6\\-6&0\end{pmatrix}.$$
Subtract entry by entry:
$$2A-3B=\begin{pmatrix}4-3&-2-6\\6-(-6)&8-0\end{pmatrix}=\boxed{\begin{pmatrix}1&-8\\12&8\end{pmatrix}}.$$

## 4. Verification and Consistency Checks

Recompute each entry directly with $2a_{ij}-3b_{ij}$:
- $(1,1)$: $2\cdot2-3\cdot1=1$;
- $(1,2)$: $2(-1)-3\cdot2=-8$;
- $(2,1)$: $2\cdot3-3(-2)=12$;
- $(2,2)$: $2\cdot4-3\cdot0=8$.

All four agree with the result, which is again $2\times2$.
