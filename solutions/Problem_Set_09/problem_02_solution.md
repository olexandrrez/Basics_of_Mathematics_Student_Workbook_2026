# Problem 2 — Solution

## 1. Problem Statement

Differentiate $f(x)=(x^2+1)e^x$.

## 2. Theoretical Background and Concepts

For a product $u(x)v(x)$, the product rule is $(uv)'=u'v+uv'$. Here the polynomial and exponential are both differentiable for every real x.

## 3. Detailed Step-by-Step Solution

Set $u=x^2+1$ and $v=e^x$. Then $u\'=2x$ and $v\'=e^x$. Applying the product rule,
$$
f\'(x)=2xe^x+(x^2+1)e^x=e^x(x^2+2x+1)=e^x(x+1)^2.
$$
## 4. Verification and Consistency Checks

Differentiating the expanded product $x^2e^x+e^x$ gives the same $2xe^x+x^2e^x+e^x$. The simplified factorization is algebraically identical.
