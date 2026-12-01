# Problem 1 — Solution

## 1. Problem Statement

Identify the centre and radius of
$$(x-1)^2+(y+2)^2+(z-3)^2=16.$$
Find its intersections with the line $(x,y,z)=(1,-2,t)$.

## 2. Theoretical Background and Concepts

The sphere with centre $(a,b,c)$ and radius $R>0$ is the set of points at distance $R$ from the centre:
$$(x-a)^2+(y-b)^2+(z-c)^2=R^2.$$
To intersect it with a parametrised line, substitute the parametric coordinates; the result is a quadratic equation in the parameter, whose real roots give the intersection points (two, one or none).

## 3. Detailed Step-by-Step Solution

**Centre and radius.** Comparing with the canonical form: centre $\boxed{(1,-2,3)}$, radius $\boxed{R=\sqrt{16}=4}$.

**Intersection.** Substitute $x=1$, $y=-2$, $z=t$:
$$(1-1)^2+(-2+2)^2+(t-3)^2=16\ \Longrightarrow\ (t-3)^2=16\ \Longrightarrow\ t-3=\pm4.$$
So $t=7$ or $t=-1$, giving the points
$$\boxed{(1,-2,7)}\quad\text{and}\quad\boxed{(1,-2,-1)}.$$

## 4. Verification and Consistency Checks

- $(1,-2,7)$: $0+0+4^2=16$ ✓; $(1,-2,-1)$: $0+0+(-4)^2=16$ ✓.
- The line is vertical and passes through the centre (at $t=3$), so it must meet the sphere at the two points directly above and below the centre, at distance $R=4$: $z=3\pm4$ — exactly the result. The two points are endpoints of a diameter; their midpoint is the centre $(1,-2,3)$ ✓.
