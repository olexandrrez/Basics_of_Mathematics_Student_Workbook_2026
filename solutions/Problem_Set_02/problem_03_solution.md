# Problem 3 — Solution

## 1. Problem Statement

Solve
$$\begin{cases}2x+y=7,\\x-y=2\end{cases}$$
using Cramer's rule. Check the condition for using the rule.

## 2. Theoretical Background and Concepts

**Cramer's rule** applies to a square system $AX=b$ with $\Delta=\det A\neq0$; then the solution is unique and
$$x_i=\frac{\Delta_i}{\Delta},$$
where $\Delta_i$ is the determinant of $A$ with column $i$ replaced by the column of constants $b$.

## 3. Detailed Step-by-Step Solution

Coefficient matrix and condition:
$$A=\begin{pmatrix}2&1\\1&-1\end{pmatrix},\qquad\Delta=2(-1)-1\cdot1=-3\neq0,$$
so the rule is applicable and the solution is unique.

$$\Delta_x=\begin{vmatrix}7&1\\2&-1\end{vmatrix}=-7-2=-9,\qquad x=\frac{-9}{-3}=3.$$
$$\Delta_y=\begin{vmatrix}2&7\\1&2\end{vmatrix}=4-7=-3,\qquad y=\frac{-3}{-3}=1.$$

**Answer:** $(x,y)=\boxed{(3,1)}$.

## 4. Verification and Consistency Checks

Substitution: $2(3)+1=7$ ✓ and $3-1=2$ ✓. Independent check by elimination: adding the equations gives $3x=9$, so $x=3$, and then $y=x-2=1$. Both methods agree.
