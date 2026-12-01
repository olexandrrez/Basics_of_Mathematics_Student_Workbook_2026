# Problem 9 — Solution

## 1. Problem Statement

Consider the circle $(x-1)^2+(y+2)^2=25$ and the point $P=(4,2)$. Verify that $P$ lies on the circle and determine its centre. Find the vector from the centre to $P$, then use the fact that the tangent is perpendicular to this radius to derive the tangent-line equation in the form $Ax+By+C=0$. Calculate where the tangent intersects each coordinate axis.

## 2. Theoretical Background and Concepts

The tangent to a circle at a point $P$ is perpendicular to the radius $CP$. Therefore $\overrightarrow{CP}$ is a **normal vector** of the tangent, and the tangent is the set of points $X$ with $\overrightarrow{CP}\cdot(X-P)=0$.

## 3. Detailed Step-by-Step Solution

Centre $C=(1,-2)$, radius 5. Check of $P$:
$$(4-1)^2+(2+2)^2=9+16=25\ \checkmark.$$
Radius vector:
$$\overrightarrow{CP}=(4-1,\ 2-(-2))=(3,4).$$
Tangent:
$$3(x-4)+4(y-2)=0\ \Longrightarrow\ \boxed{3x+4y-20=0}.$$
Axis intercepts:
- $y=0$: $3x=20$, point $\boxed{\left(\tfrac{20}3,0\right)}$;
- $x=0$: $4y=20$, point $\boxed{(0,5)}$.

![Radius CP is perpendicular to the tangent at P; axis intercepts are shown](figures/problem_09_tangent.svg)

## 4. Verification and Consistency Checks

- $P$ on the tangent: $12+8-20=0$ ✓.
- Direction of the tangent $(4,-3)$ is perpendicular to $(3,4)$: $12-12=0$ ✓.
- Distance from $C$ to the tangent: $\dfrac{|3-8-20|}{\sqrt{9+16}}=\dfrac{25}{5}=5=r$, which confirms tangency ✓.
