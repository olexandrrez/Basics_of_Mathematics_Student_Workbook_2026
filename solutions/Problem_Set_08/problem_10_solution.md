# Problem 10 — Solution

## 1. Problem Statement

For $a_n=(-1)^n/n$, show that $-1/n\le a_n\le1/n$ and use these bounds to find its limit. Does $b_n=n^2$ tend to +∞? Justify your answer using the behavior of its terms.

## 2. Theoretical Background and Concepts

The absolute value satisfies $|(-1)^n|=1$, so $|a_n|=1/n$, which yields the two-sided bounds. The squeeze theorem applies when both bounds tend to the same limit. To tend to +∞, a sequence must eventually exceed every fixed real threshold.

## 3. Detailed Step-by-Step Solution

Since $(-1)^n$ is either -1 or 1,
$$
-\frac1n\le\frac{(-1)^n}{n}\le\frac1n.
$$
Both outer sequences tend to 0. By the squeeze theorem, $a_n\to0$.

For $b_n=n^2$, let M be any real threshold. Choose a positive integer N greater than $\sqrt{M}$ (if M is negative any sufficiently large positive N also works). Then n≥N implies $n^2\ge N^2>M$. Thus the terms eventually exceed every real bound, and $b_n\to+\infty$.

## 4. Verification and Consistency Checks

The squeeze bounds converge to the same number, 0, and trap every a_n. The definition of divergence to +∞ is met because for every threshold M, all sufficiently late squares n² are larger than M.
