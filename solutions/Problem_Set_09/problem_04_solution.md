# Problem 4 — Solution

## 1. Problem Statement

Differentiate $f(x)=\sin((x^2+1)^3)$. Show the three layers of the chain rule.

## 2. Theoretical Background and Concepts

For a composition of three functions, differentiate the outer function and multiply by the derivative of each inner layer. The chain rule states $(F(G(x)))'=F'(G(x))G'(x)$.

## 3. Detailed Step-by-Step Solution

Identify the layers: outer $\sin(u)$, middle $u=v^3$, and inner $v=x^2+1$. Their derivatives contribute
$$
\cos(u),\qquad 3v^2,\qquad 2x.
$$
Substitute back and multiply:
$$
f\'(x)=\cos((x^2+1)^3)\cdot3(x^2+1)^2\cdot2x
=6x(x^2+1)^2\cos((x^2+1)^3).
$$
## 4. Verification and Consistency Checks

Each chain layer contributes one factor: cosine from sine, the power-rule factor 3, and the inner derivative 2x. At x=0 the derivative is 0, consistent with the factor x in the result.
