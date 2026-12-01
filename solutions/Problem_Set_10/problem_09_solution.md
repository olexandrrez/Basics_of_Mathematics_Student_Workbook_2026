# Problem 9 — Solution

## 1. Problem Statement

For $f(x)=\dfrac{x+1}{x-1}$, rewrite f as $1+\dfrac{2}{x-1}$. Find its domain, vertical asymptote and horizontal asymptote. Calculate $f'(x)$ and use its sign to determine the intervals on which f is increasing or decreasing. Use these results to sketch the two branches of the graph, marking both asymptotes. Do not calculate concavity.

## 2. Theoretical Background and Concepts

A vertical asymptote $x=a$ appears where the function becomes unbounded; a horizontal asymptote $y=L$ appears when $f(x)\to L$ as $x\to\pm\infty$. Monotonicity follows from the sign of $f'$, but only on intervals contained in the domain: a function can be decreasing on each of two separate intervals without being decreasing on their union.

## 3. Detailed Step-by-Step Solution

**Rewriting.**
$$
\frac{x+1}{x-1}=\frac{(x-1)+2}{x-1}=1+\frac{2}{x-1}.
$$

**Domain.** The denominator vanishes at $x=1$, so $D=\mathbb{R}\setminus\{1\}=(-\infty,1)\cup(1,\infty)$.

**Vertical asymptote.** As $x\to1$, $\dfrac2{x-1}$ is unbounded:
$$
\lim_{x\to1^-}f(x)=-\infty,\qquad\lim_{x\to1^+}f(x)=+\infty.
$$
So $x=1$ is the vertical asymptote.

**Horizontal asymptote.** $\dfrac2{x-1}\to0$ as $x\to\pm\infty$, so $f(x)\to1$; the horizontal asymptote is $y=1$.

**Derivative.** From the rewritten form,
$$
f'(x)=\frac{d}{dx}\Bigl(1+2(x-1)^{-1}\Bigr)=-\frac{2}{(x-1)^2}.
$$
Since $(x-1)^2>0$ for all $x\neq1$, $f'(x)<0$ on the whole domain. Hence f is **decreasing on $(-\infty,1)$ and decreasing on $(1,\infty)$**. It has no critical points and no local extrema.

**Points for the sketch.** $f(-1)=0$ (x-intercept), $f(0)=-1$ (y-intercept), $f(2)=3$, $f(3)=2$.

- Left branch ($x<1$): starts just below $y=1$ at $-\infty$, passes through $(-1,0)$ and $(0,-1)$, and falls to $-\infty$ as $x\to1^-$.
- Right branch ($x>1$): comes down from $+\infty$ near $x=1^+$, passes through $(2,3)$ and $(3,2)$, and decreases towards $y=1$ from above.

![Graph of f(x)=(x+1)/(x-1) with both asymptotes](figures/problem_09_graph.svg)

## 4. Verification and Consistency Checks

The quotient rule on the original form gives the same derivative:
$$
f'(x)=\frac{(x-1)-(x+1)}{(x-1)^2}=\frac{-2}{(x-1)^2}.
$$
f is not decreasing on the whole domain: $f(0)=-1<f(2)=3$ although $0<2$. This is consistent because the domain is split by the asymptote. The term $\dfrac2{x-1}$ is negative for $x<1$ and positive for $x>1$, so the left branch lies below $y=1$ and the right branch above it, as in the sketch.
