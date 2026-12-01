# Problem 6 — Solution

## 1. Problem Statement

Find the intersection of $2x-y=1$ and $x+2y=8$ by solving the system. Rewrite both lines in slope-intercept form and sketch them on one coordinate plane, marking their intersection.

## 2. Theoretical Background and Concepts

The intersection of two lines is the common solution of their equations. If the slopes differ, the lines meet in exactly one point. Writing each line as $y=mx+b$ gives the slope and intercept needed for the sketch.

## 3. Detailed Step-by-Step Solution

$$2x-y=1\ \Longrightarrow\ y=2x-1,\qquad x+2y=8\ \Longrightarrow\ y=-\tfrac12x+4.$$
Equate the expressions for $y$:
$$2x-1=-\tfrac12x+4\ \Longrightarrow\ \tfrac52x=5\ \Longrightarrow\ x=2,\qquad y=2(2)-1=3.$$
Intersection: $\boxed{(2,3)}$.

![The two lines meet at (2,3)](figures/problem_06_intersection.svg)

## 4. Verification and Consistency Checks

$(2,3)$ satisfies $2(2)-3=1$ ✓ and $2+2(3)=8$ ✓. The slopes are $2$ and $-\frac12$, whose product is $-1$, so the lines are in fact perpendicular, which is visible in the sketch. Cramer's rule gives the same point: $\Delta=\begin{vmatrix}2&-1\\1&2\end{vmatrix}=5$, $x=\frac{1}{5}\begin{vmatrix}1&-1\\8&2\end{vmatrix}=\frac{10}5=2$.
