# Problem 1 — Solution

## 1. Problem Statement

Find $\displaystyle \lim_{n\to\infty}\frac{3n^2-2n+1}{2n^2+5}$.

## 2. Theoretical Background and Concepts

For a rational function of n, divide numerator and denominator by the highest power of n. Terms with lower powers then vanish as n grows, leaving the ratio of leading coefficients.

## 3. Detailed Step-by-Step Solution

Divide every term by $n^2$:
$$
\frac{3n^2-2n+1}{2n^2+5}
=\frac{3-\frac2n+\frac1{n^2}}{2+\frac5{n^2}}.
$$
As $n\to\infty$, $1/n\to0$ and $1/n^2\to0$. Thus the numerator tends to 3 and denominator to 2, so the limit is $3/2$.

## 4. Verification and Consistency Checks

The denominator limit is 2, which is nonzero, so taking the quotient of the limits is valid. For large n the original quotient is close to 1.5, consistent with the leading-term estimate $3n^2/(2n^2)$.
