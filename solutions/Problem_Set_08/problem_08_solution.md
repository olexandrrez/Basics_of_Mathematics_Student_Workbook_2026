# Problem 8 — Solution

## 1. Problem Statement

Choose a and b so that $f(x)=x+1$ for x<1, $f(1)=b$, and $f(x)=ax^2$ for x>1 is continuous at x=1.

## 2. Theoretical Background and Concepts

Continuity at x=1 requires the left-hand limit, right-hand limit, and function value all to be equal. Evaluate each using its defining branch.

## 3. Detailed Step-by-Step Solution

From the left branch,
$$
\lim_{x\to1^-}f(x)=1+1=2.
$$
From the right branch,
$$
\lim_{x\to1^+}f(x)=a(1)^2=a.
$$
For the two-sided limit to exist, these must match, so a=2. Continuity also requires f(1)=b to equal this common limit, hence b=2.

## 4. Verification and Consistency Checks

With a=b=2, both one-sided limits and the value f(1) equal 2. If either parameter differed, at least one continuity condition would fail.
