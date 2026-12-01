# Problem 8 — Solution

## 1. Problem Statement

Find the intersection points of $y=x^2-2x-3$ and $y=x-3$. Show how the equations lead to a quadratic equation, solve it, and sketch both curves on the same coordinate axes, marking the intersections.

## 2. Theoretical Background and Concepts

At an intersection point both equations give the same $y$, so the $x$-coordinates satisfy $f(x)=g(x)$. For a parabola and a line this is a quadratic equation; the number of real roots (sign of the discriminant) is the number of intersection points.

## 3. Detailed Step-by-Step Solution

Equate the right-hand sides:
$$x^2-2x-3=x-3\ \Longrightarrow\ x^2-3x=0\ \Longrightarrow\ x(x-3)=0.$$
So $x=0$ or $x=3$ (discriminant $9>0$, two points). From $y=x-3$: $y=-3$ and $y=0$.

$$\boxed{(0,-3)}\quad\text{and}\quad\boxed{(3,0)}$$

For the sketch: the parabola $y=(x-1)^2-4$ has vertex $(1,-4)$ and roots $x=-1$, $x=3$; the line has slope 1 and $y$-intercept $-3$.

![Parabola and line with both intersection points marked](figures/problem_08_intersections.svg)

## 4. Verification and Consistency Checks

Parabola: $0-0-3=-3$ ✓ and $9-6-3=0$ ✓, matching the line values at $x=0$ and $x=3$. Between the intersections, at $x=1$, the line ($-2$) lies above the parabola ($-4$), which agrees with the sketch.
