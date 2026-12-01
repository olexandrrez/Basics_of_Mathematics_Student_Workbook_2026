# Problem 1 — Solution

## 1. Problem Statement

Let $u=(2,-1,2)$ and $v=(1,3,-2)$. Find $2u-v$, $\|u\|$, and a unit vector in the direction of $u$.

## 2. Theoretical Background and Concepts

Vectors in $\mathbb R^3$ are added and multiplied by scalars componentwise. The Euclidean norm (length) is
$$\|u\|=\sqrt{u_1^2+u_2^2+u_3^2}.$$
For $u\neq0$, the **unit vector** in the direction of $u$ is $\hat u=u/\|u\|$: it has length 1 and is a positive multiple of $u$.

## 3. Detailed Step-by-Step Solution

$$2u-v=(4,-2,4)-(1,3,-2)=\boxed{(3,-5,6)}.$$
$$\|u\|=\sqrt{2^2+(-1)^2+2^2}=\sqrt9=\boxed{3}.$$
$$\hat u=\frac{u}{\|u\|}=\frac13(2,-1,2)=\boxed{\left(\tfrac23,-\tfrac13,\tfrac23\right)}.$$

## 4. Verification and Consistency Checks

- $\|\hat u\|=\sqrt{\tfrac49+\tfrac19+\tfrac49}=\sqrt1=1$ ✓.
- $\hat u=\tfrac13u$ with $\tfrac13>0$, so it has the same direction as $u$ ✓.
- Componentwise check of $2u-v$: $2\cdot2-1=3$, $2(-1)-3=-5$, $2\cdot2-(-2)=6$ ✓.
