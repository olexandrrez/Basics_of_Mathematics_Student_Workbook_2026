# Problem 2 — Solution

## 1. Problem Statement

Find $\displaystyle \lim_{n\to\infty}(\sqrt{n^2+4n}-n)$ by rationalization.

## 2. Theoretical Background and Concepts

Direct substitution has the indeterminate form infinity minus infinity. Multiplying by the conjugate converts the difference of square roots into a quotient that can be evaluated.

## 3. Detailed Step-by-Step Solution

Multiply and divide by the conjugate:
$$
\sqrt{n^2+4n}-n
=\frac{(\sqrt{n^2+4n}-n)(\sqrt{n^2+4n}+n)}{\sqrt{n^2+4n}+n}
=\frac{4n}{\sqrt{n^2+4n}+n}.
$$
Since $n>0$, divide top and bottom by n:
$$
\frac{4}{\sqrt{1+4/n}+1}\longrightarrow\frac4{1+1}=2.
$$
Therefore the limit is 2.

## 4. Verification and Consistency Checks

The conjugate identity is valid for every positive n, and the denominator remains positive. The result is also plausible because $\sqrt{n^2+4n}$ is slightly larger than n, with their difference approaching a finite positive value.
