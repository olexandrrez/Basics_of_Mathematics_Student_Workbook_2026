# Problem 6 — Solution

## 1. Problem Statement

Find the intersection of the line
$$(x,y,z)=(0,1,0)+t(1,-1,2)$$
with the plane $x+y+z=5$.

## 2. Theoretical Background and Concepts

Substituting the parametric equations of a line into the equation of a plane gives one linear equation in $t$. If it has a unique solution, the line meets the plane in one point; if it reduces to a true identity, the line lies in the plane; if it reduces to a contradiction, the line is parallel to the plane and does not meet it. A unique solution occurs exactly when $d\cdot n\neq0$.

## 3. Detailed Step-by-Step Solution

Parametric equations: $x=t$, $y=1-t$, $z=2t$. Substitute:
$$t+(1-t)+2t=5\ \Longrightarrow\ 1+2t=5\ \Longrightarrow\ t=2.$$
Point:
$$\boxed{(x,y,z)=(2,-1,4)}.$$

## 4. Verification and Consistency Checks

- On the plane: $2-1+4=5$ ✓.
- On the line: $(0,1,0)+2(1,-1,2)=(2,-1,4)$ ✓.
- Uniqueness: $d\cdot n=(1,-1,2)\cdot(1,1,1)=2\ne0$, so the line is not parallel to the plane and there is exactly one intersection point ✓.
