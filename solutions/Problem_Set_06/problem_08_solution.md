# Problem 8 — Solution

## 1. Problem Statement

Classify the relative position of
$$L:(x,y,z)=(t,0,0),\qquad M:(x,y,z)=(0,1,s).$$
Are they parallel, intersecting, or skew? Find their shortest distance. Also classify
$$N:(x,y,z)=(0,1,0)+r(1,0,0)$$
relative to $L$.

## 2. Theoretical Background and Concepts

Two lines in space are
- **parallel** if their directions are parallel (coincident if they also share a point);
- **intersecting** if they are not parallel and have a common point;
- **skew** if they are neither parallel nor intersecting (equivalently, the triple product $(Q-P)\cdot(d_1\times d_2)\neq0$).

The distance between skew lines through $P$ and $Q$ with directions $d_1,d_2$ is
$$d=\frac{|(Q-P)\cdot(d_1\times d_2)|}{\|d_1\times d_2\|}.$$
The distance between parallel lines is the distance from any point of one line to the other.

## 3. Detailed Step-by-Step Solution

**$L$ and $M$.** $d_L=(1,0,0)$, $d_M=(0,0,1)$ are not parallel. Every point of $L$ has $y=0$, every point of $M$ has $y=1$, so there is no common point. Hence $L$ and $M$ are **skew**.

With $P=(0,0,0)\in L$, $Q=(0,1,0)\in M$:
$$d_L\times d_M=(0\cdot1-0\cdot0,\ 0\cdot0-1\cdot1,\ 1\cdot0-0\cdot0)=(0,-1,0),$$
$$d(L,M)=\frac{|(0,1,0)\cdot(0,-1,0)|}{1}=\boxed{1}.$$

**$N$ and $L$.** $N$ has direction $(1,0,0)=d_L$, so they are parallel. Points of $N$ have $y=1$, points of $L$ have $y=0$, so they do not coincide: $N$ and $L$ are **distinct parallel lines**, at distance 1.

![Skew lines L and M with their common perpendicular, and N parallel to L](figures/problem_08_line_positions.svg)

## 4. Verification and Consistency Checks

- Triple product $(Q-P)\cdot(d_L\times d_M)=-1\neq0$, confirming that $L$ and $M$ are skew ✓.
- The segment from $(0,0,0)\in L$ to $(0,1,0)\in M$ has direction $(0,1,0)$, perpendicular to both $d_L$ and $d_M$, so it is the common perpendicular, and its length is 1 ✓.
- The squared distance between general points, $\|(t,0,0)-(0,1,s)\|^2=t^2+1+s^2$, is minimal ($=1$) at $t=s=0$ ✓.
