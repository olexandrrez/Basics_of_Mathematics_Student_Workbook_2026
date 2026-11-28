# Problem 6 — Solution

## 1. Problem Statement

Find $\displaystyle\lim_{x\to0}\frac{1-\cos x}{x^2}$ using a trigonometric identity and the sine limit.

## 2. Theoretical Background and Concepts

The identity $1-\cos x=2\sin^2(x/2)$ converts the numerator into a square of a sine. The standard sine limit then evaluates the quotient.

## 3. Detailed Step-by-Step Solution

Apply the half-angle identity and rearrange:
$$
\frac{1-\cos x}{x^2}
=\frac{2\sin^2(x/2)}{x^2}
=\frac12\left(\frac{\sin(x/2)}{x/2}\right)^2.
$$
As x approaches 0, x/2 also approaches 0, so the expression in parentheses tends to 1. Therefore the limit is $1/2$.

## 4. Verification and Consistency Checks

Squaring the standard limit gives 1, and the remaining factor is 1/2. The expression is nonnegative near zero, matching the positive answer.
