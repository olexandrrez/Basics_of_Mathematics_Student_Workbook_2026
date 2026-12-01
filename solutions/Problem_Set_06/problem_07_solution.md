# Problem 7 — Solution

## 1. Problem Statement

Find the line of intersection of $x+y+z=3$ and $x-y+z=1$. Verify your direction against both normals.

## 2. Theoretical Background and Concepts

Two non-parallel planes meet in a line. Its direction is perpendicular to both normals, so it is parallel to $n_1\times n_2$. A point of the line is any common solution of the two equations; solving the system with one free parameter gives the parametric form directly.

## 3. Detailed Step-by-Step Solution

Subtract the second equation from the first:
$$2y=2\ \Longrightarrow\ y=1.$$
Then $x+z=2$. Let $x=s$, so $z=2-s$:
$$\boxed{(x,y,z)=(0,1,2)+s(1,0,-1)},\qquad s\in\mathbb R.$$

**Direction against the normals.** $n_1=(1,1,1)$, $n_2=(1,-1,1)$:
$$n_1\cdot(1,0,-1)=1-1=0,\qquad n_2\cdot(1,0,-1)=1-1=0.$$

## 4. Verification and Consistency Checks

- For every $s$: $s+1+(2-s)=3$ ✓ and $s-1+(2-s)=1$ ✓.
- $n_1\times n_2=(1\cdot1-1\cdot(-1),\ 1\cdot1-1\cdot1,\ 1\cdot(-1)-1\cdot1)=(2,0,-2)=2(1,0,-1)$, parallel to the direction found ✓.
