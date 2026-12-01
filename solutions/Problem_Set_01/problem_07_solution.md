# Problem 7 — Solution

## 1. Problem Statement

Calculate
$$\det\begin{pmatrix}2&1&0\\-1&3&2\\1&0&4\end{pmatrix}$$
using Sarrus' rule. State why this rule is applicable.

## 2. Theoretical Background and Concepts

**Sarrus' rule** is valid only for $3\times3$ determinants (it does not generalise to larger sizes). For $A=(a_{ij})$,
$$\det A=a_{11}a_{22}a_{33}+a_{12}a_{23}a_{31}+a_{13}a_{21}a_{32}-a_{13}a_{22}a_{31}-a_{11}a_{23}a_{32}-a_{12}a_{21}a_{33}.$$
The first three products follow the diagonals running down-right, the last three the diagonals running down-left.

## 3. Detailed Step-by-Step Solution

The rule is applicable because the matrix is square of size $3\times3$.

Down-right diagonals:
$$2\cdot3\cdot4+1\cdot2\cdot1+0\cdot(-1)\cdot0=24+2+0=26.$$
Down-left diagonals:
$$0\cdot3\cdot1+2\cdot2\cdot0+1\cdot(-1)\cdot4=0+0-4=-4.$$
Therefore
$$\det A=26-(-4)=\boxed{30}.$$

## 4. Verification and Consistency Checks

Independent check by Laplace expansion along the first row:
$$\det A=2\begin{vmatrix}3&2\\0&4\end{vmatrix}-1\begin{vmatrix}-1&2\\1&4\end{vmatrix}+0=2(12)-1(-4-2)=24+6=30.$$
Both methods give 30.
