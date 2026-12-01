# Problem 3 — Solution

## 1. Problem Statement

Differentiate $f(x)=(2x+1)/(x^2+1)$ and state its real domain.

## 2. Theoretical Background and Concepts

Use the quotient rule $(u/v)'=(u'v-uv')/v^2$, provided v≠0. The real domain excludes zeros of the denominator.

## 3. Detailed Step-by-Step Solution

Take $u=2x+1$, $u'=2$, $v=x^2+1$, and $v'=2x$. Then
$$
f'(x)=\frac{2(x^2+1)-(2x+1)(2x)}{(x^2+1)^2}
=\frac{-2x^2-2x+2}{(x^2+1)^2}.
$$
For every real x, $x^2+1\ge1>0$, so the denominator never vanishes. The real domain is $\mathbb R$.

## 4. Verification and Consistency Checks

The quotient-rule denominator is positive for all real x, so the derivative exists everywhere on the function’s domain. Numerical check with a symmetric difference quotient:
$$
\frac{f(0.01)-f(-0.01)}{0.02}\approx1.9998,\qquad f'(0)=\frac{2}{1}=2;
$$
$$
\frac{f(1.01)-f(0.99)}{0.02}\approx-0.49995,\qquad f'(1)=\frac{-2-2+2}{4}=-\frac12.
$$
Both values agree with the formula.
