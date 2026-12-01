# Problem 9 — Solution

## 1. Problem Statement

For which $t$ are $a=(1,0,1)$, $b=(0,1,1)$, and $c=(2,3,t)$ coplanar? Verify your answer by a linear combination.

## 2. Theoretical Background and Concepts

Three vectors are **coplanar** exactly when their scalar triple product is zero:
$$[a,b,c]=\det\begin{pmatrix}a\\b\\c\end{pmatrix}=0.$$
Equivalently, if $a$ and $b$ are linearly independent, $c$ is coplanar with them exactly when $c=\alpha a+\beta b$ for some scalars $\alpha,\beta$.

## 3. Detailed Step-by-Step Solution

$$[a,b,c]=\begin{vmatrix}1&0&1\\0&1&1\\2&3&t\end{vmatrix}=1(t-3)-0+1(0-2)=t-5.$$
Coplanarity requires $t-5=0$, so $\boxed{t=5}$.

**Linear combination.** Write $c=\alpha a+\beta b=(\alpha,\ \beta,\ \alpha+\beta)$. Comparing with $(2,3,t)$: $\alpha=2$, $\beta=3$, and then $t=\alpha+\beta=5$. Indeed
$$(2,3,5)=2(1,0,1)+3(0,1,1)=2a+3b.$$

## 4. Verification and Consistency Checks

Both methods give $t=5$. Componentwise: $2\cdot1+3\cdot0=2$, $2\cdot0+3\cdot1=3$, $2\cdot1+3\cdot1=5$ ✓. For any other $t$, e.g. $t=0$, the triple product is $-5\neq0$, so the vectors span a parallelepiped of volume 5 and are not coplanar.
