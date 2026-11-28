# Problem 6 — Solution

## 1. Problem Statement

For the curve $x^2+xy+y^2=7$, find $dy/dx$ and the tangent at (1,2).

## 2. Theoretical Background and Concepts

Treat y as a differentiable function of x and implicitly differentiate both sides. Terms involving y require the product or chain rule. The tangent slope is the derivative evaluated at the specified point.

## 3. Detailed Step-by-Step Solution

Differentiate term by term:
$$
2x+(x y\'+y)+2y y\'=0.
$$
Collect the y\' terms and solve:
$$
(x+2y)y\'=-(2x+y),\qquad
\frac{dy}{dx}=-\frac{2x+y}{x+2y}.
$$
At (1,2), the slope is $-4/5$. The tangent line is
$$
y-2=-\frac45(x-1),
$$
or $4x+5y=14$.

## 4. Verification and Consistency Checks

The point lies on the curve because $1+2+4=7$. Substituting (1,2) into the derivative gives -4/5, and the line equation passes through (1,2).
