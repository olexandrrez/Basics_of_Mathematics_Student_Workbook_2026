# Problem 9 — Solution

## 1. Problem Statement

Calculate
$$\det\begin{pmatrix}0&2&0\\1&-1&3\\4&0&2\end{pmatrix}$$
by Laplace expansion along the first row. Check the result by expanding down the first column.

## 2. Theoretical Background and Concepts

**Laplace (cofactor) expansion** along row $i$: $\det A=\sum_j a_{ij}C_{ij}$, and along column $j$: $\det A=\sum_i a_{ij}C_{ij}$, where $C_{ij}=(-1)^{i+j}M_{ij}$. Every row and every column gives the same value, so expanding along two different lines is a built-in check. Zero entries remove terms, so rows or columns with many zeros are convenient.

## 3. Detailed Step-by-Step Solution

**Along row 1** (signs $+,-,+$). Only $a_{12}=2$ is nonzero:
$$\det A=-2\begin{vmatrix}1&3\\4&2\end{vmatrix}=-2(1\cdot2-3\cdot4)=-2(-10)=20.$$

**Down column 1** (entries $0,1,4$; signs $+,-,+$):
$$\det A=0-1\begin{vmatrix}2&0\\0&2\end{vmatrix}+4\begin{vmatrix}2&0\\-1&3\end{vmatrix}=-1(4)+4(6)=-4+24=20.$$

**Answer:** $\boxed{\det A=20}$.

## 4. Verification and Consistency Checks

The two expansions use different minors and both give 20. A third check with Sarrus' rule:
$$(0\cdot(-1)\cdot2+2\cdot3\cdot4+0\cdot1\cdot0)-(0\cdot(-1)\cdot4+0\cdot3\cdot0+2\cdot1\cdot2)=24-4=20.$$
