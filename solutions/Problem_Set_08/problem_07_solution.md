# Problem 7 — Solution

## 1. Problem Statement

Compute both limits $\displaystyle\lim_{x\to0}\frac{\sin(3x)}x$ and $\displaystyle\lim_{x\to0}\frac{x^2}{\sin(3x)}$. Use $\lim_{u\to0}\sin u/u=1$ and show the transformations before taking limits.

## 2. Theoretical Background and Concepts

Rescale the sine argument to form $\sin u/u$. In the second expression, isolate a factor x that tends to zero and a reciprocal standard sine quotient.

## 3. Detailed Step-by-Step Solution

For the first limit,
$$
\frac{\sin(3x)}x=3\frac{\sin(3x)}{3x}\longrightarrow3\cdot1=3.
$$
For the second,
$$
\frac{x^2}{\sin(3x)}=\frac{x}{3}\,\frac{3x}{\sin(3x)}.
$$
The first factor tends to 0. In the second factor, $\sin(3x)/(3x)\to1$, so its reciprocal tends to 1. The product therefore tends to 0.

## 4. Verification and Consistency Checks

The first quotient is three times the standard limit. The second is asymptotic to x/3 near zero, which independently confirms that it tends to zero. Both limits are two-sided.
