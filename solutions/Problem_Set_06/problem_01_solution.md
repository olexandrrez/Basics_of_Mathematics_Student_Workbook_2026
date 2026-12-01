# Problem 1 — Solution

## 1. Problem Statement

Find a Cartesian equation of the plane through $P=(1,0,-1)$ with normal $n=(2,-1,3)$.

## 2. Theoretical Background and Concepts

A plane through $P_0=(x_0,y_0,z_0)$ with normal vector $n=(A,B,C)\neq0$ is the set of points $X$ for which $\overrightarrow{P_0X}$ is perpendicular to $n$:
$$n\cdot(X-P_0)=0\iff A(x-x_0)+B(y-y_0)+C(z-z_0)=0.$$
Expanding gives the general form $Ax+By+Cz+D=0$.

## 3. Detailed Step-by-Step Solution

$$2(x-1)-1(y-0)+3(z+1)=0,$$
$$2x-2-y+3z+3=0,$$
$$\boxed{2x-y+3z+1=0}.$$

## 4. Verification and Consistency Checks

- $P$: $2(1)-0+3(-1)+1=0$ ✓.
- The coefficients $(2,-1,3)$ are the given normal ✓.
- Another point of the plane, e.g. $(0,1,0)$: $0-1+0+1=0$; the vector $(0,1,0)-P=(-1,1,1)$ satisfies $(2,-1,3)\cdot(-1,1,1)=-2-1+3=0$, so it is perpendicular to $n$ ✓.
