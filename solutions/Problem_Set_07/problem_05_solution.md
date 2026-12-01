# Problem 5 — Solution

## 1. Problem Statement

Rewrite
$$x^2+y^2+z^2-4x+2y-6z+5=0$$
in canonical form and identify the surface.

## 2. Theoretical Background and Concepts

An equation $x^2+y^2+z^2+Dx+Ey+Fz+G=0$ is reduced by completing the square in each variable to
$$(x-a)^2+(y-b)^2+(z-c)^2=K.$$
If $K>0$ it is a sphere with centre $(a,b,c)$ and radius $\sqrt K$; if $K=0$ it is a single point; if $K<0$ there are no real points.

## 3. Detailed Step-by-Step Solution

Group and complete the squares:
$$(x^2-4x)+(y^2+2y)+(z^2-6z)+5=0,$$
$$(x-2)^2-4+(y+1)^2-1+(z-3)^2-9+5=0,$$
$$\boxed{(x-2)^2+(y+1)^2+(z-3)^2=9}.$$
Since $9>0$, the surface is a **sphere** with centre $\boxed{(2,-1,3)}$ and radius $\boxed{3}$.

## 4. Verification and Consistency Checks

- Expanding the canonical form: $x^2-4x+4+y^2+2y+1+z^2-6z+9=9$, i.e. $x^2+y^2+z^2-4x+2y-6z+5=0$ ✓.
- The point $(5,-1,3)$ (centre moved by 3 along $x$) satisfies the original equation: $25+1+9-20-2-18+5=0$ ✓.
- Formula check: centre $\left(-\frac D2,-\frac E2,-\frac F2\right)=(2,-1,3)$, $R^2=4+1+9-5=9$ ✓.
