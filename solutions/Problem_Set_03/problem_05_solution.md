# Problem 5 — Solution

## 1. Problem Statement

Calculate the angle between $u=(1,1,0)$ and $v=(1,0,1)$. State whether the vectors are perpendicular.

## 2. Theoretical Background and Concepts

The dot product satisfies $u\cdot v=\|u\|\|v\|\cos\theta$, where $\theta\in[0,\pi]$ is the angle between nonzero vectors. Hence
$$\cos\theta=\frac{u\cdot v}{\|u\|\|v\|}.$$
Nonzero vectors are perpendicular exactly when $u\cdot v=0$.

## 3. Detailed Step-by-Step Solution

$$u\cdot v=1\cdot1+1\cdot0+0\cdot1=1,\qquad\|u\|=\sqrt2,\qquad\|v\|=\sqrt2.$$
$$\cos\theta=\frac{1}{\sqrt2\cdot\sqrt2}=\frac12\quad\Longrightarrow\quad\boxed{\theta=\frac\pi3=60^\circ}.$$
Since $u\cdot v=1\neq0$, the vectors are **not perpendicular**.

## 4. Verification and Consistency Checks

$\cos60^\circ=\tfrac12$ ✓. Geometric check with the law of cosines: $\|u-v\|^2=\|(0,1,-1)\|^2=2$, while $\|u\|^2+\|v\|^2-2\|u\|\|v\|\cos60^\circ=2+2-2=2$ ✓. The three vectors $u$, $v$, $u-v$ all have length $\sqrt2$, so they form an equilateral triangle, whose angles are $60^\circ$.
