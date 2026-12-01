# Problem 2 — Solution

## 1. Problem Statement

Find the plane through $A=(1,0,0)$, $B=(0,2,0)$, and $C=(0,0,3)$. Give general and intercept forms.

## 2. Theoretical Background and Concepts

A plane meeting the coordinate axes at $(a,0,0)$, $(0,b,0)$, $(0,0,c)$ with $a,b,c\neq0$ has the **intercept form**
$$\frac xa+\frac yb+\frac zc=1.$$
Clearing denominators gives the general form $Ax+By+Cz+D=0$. Alternatively, a normal vector is $\overrightarrow{AB}\times\overrightarrow{AC}$.

## 3. Detailed Step-by-Step Solution

The given points are the intercepts $a=1$, $b=2$, $c=3$:
$$\boxed{\frac{x}{1}+\frac{y}{2}+\frac{z}{3}=1}.$$
Multiply by 6 (the least common multiple of the denominators):
$$\boxed{6x+3y+2z-6=0}.$$

![Plane meeting the coordinate axes at A, B, and C](figures/problem_02_plane.svg)

## 4. Verification and Consistency Checks

- $A$: $6-6=0$; $B$: $6-6=0$; $C$: $6-6=0$ ✓.
- Cross-product check: $\overrightarrow{AB}=(-1,2,0)$, $\overrightarrow{AC}=(-1,0,3)$,
$$\overrightarrow{AB}\times\overrightarrow{AC}=(2\cdot3-0\cdot0,\ 0\cdot(-1)-(-1)\cdot3,\ (-1)\cdot0-2\cdot(-1))=(6,3,2),$$
which is exactly the normal of the general form ✓.
