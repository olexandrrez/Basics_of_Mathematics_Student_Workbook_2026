# Problem 1 — Solution

## 1. Problem Statement

Check the hypotheses of Rolle's theorem for $f(x)=x^2-4x+3$ on $[1,3]$ and find all guaranteed points c.

## 2. Theoretical Background and Concepts

Rolle's theorem: if f is continuous on $[a,b]$, differentiable on $(a,b)$, and $f(a)=f(b)$, then there is at least one $c\in(a,b)$ with $f'(c)=0$. Geometrically, the graph has a horizontal tangent somewhere strictly between the endpoints.

## 3. Detailed Step-by-Step Solution

**Hypotheses.**

1. f is a polynomial, so it is continuous on all of $\mathbb{R}$, in particular on $[1,3]$.
2. A polynomial is differentiable everywhere, so f is differentiable on $(1,3)$, with $f'(x)=2x-4$.
3. Endpoint values:
$$
f(1)=1-4+3=0,\qquad f(3)=9-12+3=0,
$$
so $f(1)=f(3)$.

All three hypotheses hold.

**Finding c.** Solve $f'(c)=0$:
$$
2c-4=0\quad\Longrightarrow\quad c=2.
$$
Since $1<2<3$, the point lies in the open interval. The only guaranteed point is $\boxed{c=2}$.

## 4. Verification and Consistency Checks

Factoring gives $f(x)=(x-1)(x-3)$, a parabola opening upward with roots 1 and 3; its vertex lies midway between the roots, at $x=2$, where the tangent is horizontal. Indeed $f'(2)=0$ and $f(2)=-1$ is the minimum. Since $f'$ is linear, c=2 is the unique zero of the derivative.
