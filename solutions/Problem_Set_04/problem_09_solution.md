# Problem 9 — Solution

## 1. Problem Statement

The line through $A=(2,-1)$ and $B=(2,5)$ is vertical. Find its general and parametric equations. Explain why it cannot be written as $y=mx+b$, and sketch it on coordinate axes.

## 2. Theoretical Background and Concepts

A vertical line consists of all points with a fixed $x$-coordinate, $x=c$. Its general form is $1\cdot x+0\cdot y-c=0$, and a direction vector is $(0,1)$. The slope $\frac{y_2-y_1}{x_2-x_1}$ is undefined because $x_2-x_1=0$. The form $y=mx+b$ describes $y$ as a function of $x$, which requires exactly one $y$-value for each $x$.

## 3. Detailed Step-by-Step Solution

Both points have $x=2$, so the general equation is
$$\boxed{x-2=0}.$$
Direction vector: $\overrightarrow{AB}=(0,6)$, or the simpler parallel vector $(0,1)$. Parametric form:
$$\boxed{(x,y)=(2,-1)+t(0,1)},\quad\text{i.e. } x=2,\ y=-1+t,\quad t\in\mathbb R.$$

**Why not $y=mx+b$.** The slope would be $\frac{5-(-1)}{2-2}=\frac60$, which is undefined. Moreover, the single value $x=2$ corresponds to infinitely many $y$-values on this line, so $y$ is not a function of $x$ and no choice of $m,b$ works.

![Vertical line x equals 2 through A and B](figures/problem_09_vertical.svg)

## 4. Verification and Consistency Checks

$t=0$ gives $A=(2,-1)$ and $t=6$ gives $B=(2,5)$ ✓. Both points satisfy $x-2=0$ ✓. The normal of the general form, $(1,0)$, is perpendicular to the direction $(0,1)$ ✓.
