# Problem 7 — Solution

## 1. Problem Statement

Discuss the number of solutions of
$$\begin{cases}x+y=2,\\x+ky=k+1\end{cases}$$
for every real $k$, and solve whenever possible.

## 2. Theoretical Background and Concepts

For a $2\times2$ system, if $\Delta=\det A\neq0$ there is exactly one solution. If $\Delta=0$, the system has either infinitely many solutions (the equations are proportional, including the right-hand sides) or none (left sides proportional, right sides not). So the discussion begins by finding the values of the parameter where $\Delta=0$.

## 3. Detailed Step-by-Step Solution

$$\Delta=\begin{vmatrix}1&1\\1&k\end{vmatrix}=k-1.$$
Subtracting the first equation from the second eliminates $x$:
$$(k-1)y=k-1.$$

**Case $k\neq1$** ($\Delta\ne0$): $y=1$, and then $x=2-y=1$. Exactly one solution, $\boxed{(1,1)}$.

**Case $k=1$** ($\Delta=0$): the second equation becomes $x+y=2$, identical to the first. Infinitely many solutions:
$$\{(2-t,\,t):t\in\mathbb R\}.$$

There is no value of $k$ for which the system is inconsistent.

## 4. Verification and Consistency Checks

$(1,1)$ satisfies $1+1=2$ and $1+k=k+1$ for every $k$, so it is a solution in all cases — which explains why the system is never inconsistent. Cramer's rule for $k\ne1$ agrees: $\Delta_x=\begin{vmatrix}2&1\\k+1&k\end{vmatrix}=2k-k-1=k-1$, $\Delta_y=\begin{vmatrix}1&2\\1&k+1\end{vmatrix}=k-1$, so $x=y=1$.
