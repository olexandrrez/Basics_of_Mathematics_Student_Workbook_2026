# Problem 3 — Solution

## 1. Problem Statement

For $f(x)=x^2$ on $[0,2]$, find the equation and slope of the secant line through the two endpoints of the graph. Calculate $f'(x)$, find the point $c\in(0,2)$ where the tangent is parallel to the secant, and determine the tangent-line equation at $x=c$.

## 2. Theoretical Background and Concepts

The secant through $(a,f(a))$ and $(b,f(b))$ has slope $\dfrac{f(b)-f(a)}{b-a}$. Parallel lines have equal slopes, so the required c satisfies $f'(c)=$ secant slope — exactly the conclusion of Lagrange's mean value theorem, whose hypotheses hold because $x^2$ is a polynomial. The tangent at c is $y=f(c)+f'(c)(x-c)$.

## 3. Detailed Step-by-Step Solution

**Endpoints.** $f(0)=0$ and $f(2)=4$, giving the points $(0,0)$ and $(2,4)$.

**Secant.**
$$
m_{\text{sec}}=\frac{4-0}{2-0}=2,\qquad y-0=2(x-0)\;\Longrightarrow\;\boxed{y=2x}.
$$

**Derivative.** $f'(x)=2x$.

**Point c.**
$$
f'(c)=2c=2\quad\Longrightarrow\quad\boxed{c=1}\in(0,2).
$$

**Tangent at c.** $f(1)=1$, slope 2:
$$
y-1=2(x-1)\;\Longrightarrow\;\boxed{y=2x-1}.
$$

## 4. Verification and Consistency Checks

The secant passes through both endpoints: $2\cdot0=0$ and $2\cdot2=4$. The tangent passes through $(1,1)$ since $2\cdot1-1=1$. Both lines have slope 2, so they are parallel; their y-intercepts differ (0 and −1), so they are distinct. For a parabola the MVT point is always the midpoint of the interval, $c=\frac{0+2}{2}=1$, which agrees.
