# Problem 4 — Solution

## 1. Problem Statement

Compute $\displaystyle\lim_{x\to0}\frac{\sin(5x)}{2x}$ without using derivatives.

## 2. Theoretical Background and Concepts

Use the fundamental trigonometric limit $\lim_{u\to0}\sin u/u=1$. Rescale the expression so its sine argument and denominator match.

## 3. Detailed Step-by-Step Solution

Factor the constants to create the standard form:
$$
\frac{\sin(5x)}{2x}=\frac52\,\frac{\sin(5x)}{5x}.
$$
Set $u=5x$. When $x\to0$, also $u\to0$, and the sine quotient tends to 1. Hence
$$
\lim_{x\to0}\frac{\sin(5x)}{2x}=\frac52.
$$
## 4. Verification and Consistency Checks

The change of variable sends x approaching zero to the required u approaching zero. The result is positive, as expected because near zero sin(5x) has the same sign as x.
