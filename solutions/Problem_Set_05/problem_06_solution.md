# Problem 6 — Solution

## 1. Problem Statement

Find the circle through $(0,0)$, $(4,0)$, and $(0,2)$.

## 2. Theoretical Background and Concepts

Every circle can be written as $x^2+y^2+Dx+Ey+F=0$. Substituting three non-collinear points gives a linear system for $D,E,F$, which has a unique solution (three non-collinear points determine exactly one circle). Completing the square then gives the centre and radius.

## 3. Detailed Step-by-Step Solution

- $(0,0)$: $F=0$.
- $(4,0)$: $16+4D=0\Rightarrow D=-4$.
- $(0,2)$: $4+2E=0\Rightarrow E=-2$.

$$x^2+y^2-4x-2y=0\ \Longrightarrow\ (x-2)^2-4+(y-1)^2-1=0\ \Longrightarrow\ \boxed{(x-2)^2+(y-1)^2=5}.$$
Centre $(2,1)$, radius $\sqrt5$.

## 4. Verification and Consistency Checks

Each point is at distance $\sqrt5$ from $(2,1)$: $\sqrt{4+1}$, $\sqrt{4+1}$, $\sqrt{4+1}$ ✓. Geometric check: the angle at $(0,0)$ between the axes is a right angle, so the segment from $(4,0)$ to $(0,2)$ must be a diameter (Thales' theorem). Its midpoint is $(2,1)$ and half its length is $\frac{\sqrt{20}}2=\sqrt5$ — the same centre and radius.
