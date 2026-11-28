# Problem 5 — Solution

## 1. Problem Statement

Find $\displaystyle\lim_{x\to2}\frac{x^2-x-2}{x^2-4}$, stating the indeterminate form and the restriction used when cancelling.

## 2. Theoretical Background and Concepts

Substitution first identifies whether a limit can be evaluated directly. For a 0/0 form, factor both polynomials and cancel a common factor only at points where it is nonzero.

## 3. Detailed Step-by-Step Solution

At x=2, numerator and denominator are both zero, so the form is $0/0$. Factor:
$$
x^2-x-2=(x-2)(x+1),\qquad x^2-4=(x-2)(x+2).
$$
For x near 2 but x≠2, cancel the common factor:
$$
\frac{x^2-x-2}{x^2-4}=\frac{x+1}{x+2}.
$$
This reduced expression has a limit at 2, giving $3/4$.

## 4. Verification and Consistency Checks

Cancellation is used only on the punctured neighborhood where x≠2; the original quotient itself is undefined at x=2. Since the reduced denominator tends to 4≠0, its limit is valid. Direct numerical values near 2 are consistent with 0.75.
