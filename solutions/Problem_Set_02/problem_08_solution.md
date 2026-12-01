# Problem 8 — Solution

## 1. Problem Statement

Find all solutions of
$$\begin{cases}x+2y-z=0,\\2x+4y-2z=0.\end{cases}$$
Express the solution as a linear combination of two vectors.

## 2. Theoretical Background and Concepts

A **homogeneous** system $AX=0$ always has the trivial solution $X=0$. Its solution set is a subspace whose dimension equals (number of unknowns) − $\operatorname{rank}A$. Choosing the free variables as parameters writes every solution as a linear combination of basis vectors of this subspace.

## 3. Detailed Step-by-Step Solution

The second equation is twice the first, so $\operatorname{rank}A=1$ and there are $3-1=2$ free variables. From the first equation, $z=x+2y$. Let $x=s$ and $y=t$:
$$\begin{pmatrix}x\\y\\z\end{pmatrix}=\begin{pmatrix}s\\t\\s+2t\end{pmatrix}=s\begin{pmatrix}1\\0\\1\end{pmatrix}+t\begin{pmatrix}0\\1\\2\end{pmatrix},\qquad s,t\in\mathbb R.$$

**Answer:** $\boxed{(x,y,z)=s(1,0,1)+t(0,1,2)},\ s,t\in\mathbb R$ — a plane through the origin.

## 4. Verification and Consistency Checks

- $(1,0,1)$: $1+0-1=0$ ✓; $(0,1,2)$: $0+2-2=0$ ✓. Both also satisfy the second equation, which is the double of the first.
- The two vectors are linearly independent (neither is a multiple of the other), so they span a 2-dimensional space, matching $3-\operatorname{rank}A=2$.
- Geometrically, the solution set is the plane with normal $(1,2,-1)$; indeed $(1,0,1)\times(0,1,2)=(0-1,\,0-2,\,1-0)=(-1,-2,1)$, which is parallel to that normal.
