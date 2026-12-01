# Problem 10 — Solution

## 1. Problem Statement

A workshop sells 30 tickets. A standard ticket costs 12 currency units and a student ticket costs 8. Revenue is 304. Form a linear system, solve it, and check that the answer is meaningful.

## 2. Theoretical Background and Concepts

A word problem is translated into a linear system by naming the unknown quantities and writing one equation per condition. After solving, the answer must be checked against the **context**: here the unknowns are numbers of tickets, so they must be nonnegative integers.

## 3. Detailed Step-by-Step Solution

Let $s$ = number of standard tickets and $t$ = number of student tickets.
$$\begin{cases}s+t=30&\text{(number of tickets)},\\12s+8t=304&\text{(revenue)}.\end{cases}$$
Multiply the first equation by 8: $8s+8t=240$. Subtract it from the revenue equation:
$$4s=64\quad\Longrightarrow\quad s=16,\qquad t=30-16=14.$$

**Answer:** $\boxed{16}$ standard tickets and $\boxed{14}$ student tickets.

## 4. Verification and Consistency Checks

- Count: $16+14=30$ ✓.
- Revenue: $12\cdot16+8\cdot14=192+112=304$ ✓.
- Meaningfulness: both values are nonnegative whole numbers, so the answer makes sense.
- Cramer's rule as an independent check: $\Delta=\begin{vmatrix}1&1\\12&8\end{vmatrix}=-4$, $\Delta_s=\begin{vmatrix}30&1\\304&8\end{vmatrix}=240-304=-64$, $s=16$ ✓.
