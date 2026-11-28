# Problem 3 — Solution

## 1. Problem Statement

Calculate (a) $\displaystyle\lim_{n\to\infty}(1+2/n)^{3n}$ and (b) $\displaystyle\lim_{n\to\infty}(1-1/n)^{4n}$. Rewrite each as a power of $(1+c/n)^n$ and show the final exponent.

## 2. Theoretical Background and Concepts

The standard exponential limit is $\lim_{n\to\infty}(1+c/n)^n=e^c$, for fixed real c. If the original exponent is a multiple of n, factor that multiple outside as a fixed power.

## 3. Detailed Step-by-Step Solution

(a) Write
$$
(1+2/n)^{3n}=\bigl((1+2/n)^n\bigr)^3.
$$
The inner expression tends to $e^2$, so continuity of the third power gives limit $(e^2)^3=e^6$.

(b) Similarly,
$$
(1-1/n)^{4n}=\bigl((1-1/n)^n\bigr)^4.
$$
Here c=-1, so the inner expression tends to $e^{-1}$, and the full limit is $(e^{-1})^4=e^{-4}$.

## 4. Verification and Consistency Checks

The exponents are obtained by multiplying the standard-limit exponent c by the outer fixed power: 2·3=6 and (-1)·4=-4. In (b), n>1 makes the base positive, and this holds for all sufficiently large n, which is enough for the limit.
