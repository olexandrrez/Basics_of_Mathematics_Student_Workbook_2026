# Problem 4 — Solution

## 1. Problem Statement

Find the scalar component and vector projection of $v=(3,1,2)$ onto the directed axis with direction $u=(1,2,2)$.

## 2. Theoretical Background and Concepts

The **scalar component** (signed projection) of $v$ on the axis with direction $u$ is
$$\operatorname{comp}_u v=\frac{v\cdot u}{\|u\|}=\|v\|\cos\varphi,$$
positive when the angle $\varphi$ between $v$ and $u$ is acute. The **vector projection** is that length times the unit vector $u/\|u\|$:
$$\operatorname{proj}_u v=\frac{v\cdot u}{\|u\|^2}\,u.$$
The remainder $v-\operatorname{proj}_u v$ is perpendicular to $u$.

## 3. Detailed Step-by-Step Solution

$$\|u\|=\sqrt{1+4+4}=3,\qquad v\cdot u=3\cdot1+1\cdot2+2\cdot2=9.$$
$$\operatorname{comp}_u v=\frac93=\boxed{3},$$
$$\operatorname{proj}_u v=\frac{9}{9}(1,2,2)=\boxed{(1,2,2)}.$$

![Vector v and its orthogonal projection onto the direction u](figures/problem_04_projection.svg)

## 4. Verification and Consistency Checks

- The projection is parallel to $u$ and $\|\operatorname{proj}_u v\|=3=\operatorname{comp}_u v$ ✓.
- Remainder: $v-\operatorname{proj}_u v=(2,-1,0)$, and $(2,-1,0)\cdot(1,2,2)=2-2+0=0$, so it is perpendicular to $u$ ✓.
- Pythagoras: $\|v\|^2=14$ and $3^2+\|(2,-1,0)\|^2=9+5=14$ ✓.
