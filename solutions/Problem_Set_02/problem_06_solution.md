# Problem 6 — Solution

## 1. Problem Statement

Classify each system and give its solution set when it exists:

**(a)** $\begin{cases}x+2y=3,\\2x+4y=6.\end{cases}$ **(b)** $\begin{cases}x+2y=3,\\2x+4y=7.\end{cases}$

## 2. Theoretical Background and Concepts

A linear system is **consistent** if it has at least one solution and **inconsistent** if it has none. A consistent system is **determined** (one solution) or **dependent/underdetermined** (infinitely many). By the Kronecker–Capelli theorem: if $\operatorname{rank}A=\operatorname{rank}[A|b]$ the system is consistent, with one solution when this rank equals the number of unknowns; if $\operatorname{rank}A<\operatorname{rank}[A|b]$ it is inconsistent. Geometrically, two equations in $x,y$ are two lines: coincident, parallel, or intersecting.

## 3. Detailed Step-by-Step Solution

In both systems the coefficient matrix $\begin{pmatrix}1&2\\2&4\end{pmatrix}$ has determinant $4-4=0$ and rank 1, so a unique solution is impossible.

**(a)** The second equation is exactly twice the first, so $\operatorname{rank}[A|b]=1=\operatorname{rank}A<2$: consistent with infinitely many solutions (the two lines coincide). With $y=t$, $x=3-2t$:
$$\boxed{\{(3-2t,\,t):t\in\mathbb R\}}.$$

**(b)** Twice the first equation gives $2x+4y=6$, but the second says $2x+4y=7$. Subtracting gives $0=1$, a contradiction; $\operatorname{rank}[A|b]=2>\operatorname{rank}A=1$. The system is inconsistent (parallel distinct lines):
$$\boxed{\varnothing}.$$

## 4. Verification and Consistency Checks

(a) For any $t$: $(3-2t)+2t=3$ and $2(3-2t)+4t=6$ ✓. For example $t=0$ gives $(3,0)$ and $t=1$ gives $(1,1)$, both satisfy both equations.
(b) In slope form the lines are $y=\tfrac32-\tfrac x2$ and $y=\tfrac74-\tfrac x2$: equal slopes, different intercepts, so they never meet.
