# Problem 10 — Solution

## 1. Problem Statement

Find the value of $k$ for which the three lines $x+y=4$, $2x-y=2$, and $kx+y=6$ pass through one common point. Give that point.

## 2. Theoretical Background and Concepts

Lines are **concurrent** if they pass through one common point. Two non-parallel lines meet in exactly one point; the third line is concurrent with them exactly when it passes through that point. Equivalently, the $3\times3$ determinant of the coefficients and constants must vanish:
$$\begin{vmatrix}1&1&-4\\2&-1&-2\\k&1&-6\end{vmatrix}=0.$$

## 3. Detailed Step-by-Step Solution

Intersection of the first two lines: adding the equations eliminates $y$,
$$3x=6\ \Longrightarrow\ x=2,\qquad y=4-2=2.$$
The third line must pass through $(2,2)$:
$$2k+2=6\ \Longrightarrow\ \boxed{k=2}.$$
Common point: $\boxed{(2,2)}$.

## 4. Verification and Consistency Checks

- $(2,2)$: $2+2=4$ ✓, $4-2=2$ ✓, $2\cdot2+2=6$ ✓.
- Determinant condition: $\begin{vmatrix}1&1&-4\\2&-1&-2\\k&1&-6\end{vmatrix}=1(6+2)-1(-12+2k)-4(2+k)=8+12-2k-8-4k=12-6k$, which vanishes exactly at $k=2$ ✓.
