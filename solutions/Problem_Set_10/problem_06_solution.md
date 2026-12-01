# Problem 6 — Solution

## 1. Problem Statement

Find the largest and smallest values of $f(x)=x^3-3x$ on $[-2,3]$.

## 2. Theoretical Background and Concepts

By the extreme value theorem, a function continuous on a closed bounded interval attains a global maximum and minimum there. These occur either at critical points inside the interval or at the endpoints (closed-interval method). So it suffices to compare f at those finitely many candidates.

## 3. Detailed Step-by-Step Solution

f is a polynomial, hence continuous on $[-2,3]$, so global extrema exist.

**Critical points.**
$$
f'(x)=3x^2-3=3(x-1)(x+1)=0\quad\Longrightarrow\quad x=-1,\;x=1,
$$
both inside $[-2,3]$.

**Candidate values.**

| x | $f(x)=x^3-3x$ |
|---|---|
| −2 (endpoint) | $-8+6=-2$ |
| −1 (critical) | $-1+3=2$ |
| 1 (critical) | $1-3=-2$ |
| 3 (endpoint) | $27-9=18$ |

**Conclusion.**
- Largest value: $\boxed{18}$, attained at $x=3$.
- Smallest value: $\boxed{-2}$, attained at both $x=-2$ and $x=1$.

## 4. Verification and Consistency Checks

The sign of $f'$ is + on $(-2,-1)$, − on $(-1,1)$, + on $(1,3)$, so f rises from −2 to 2, falls to −2, then rises to 18. The local maximum 2 at $x=-1$ is not global because the right endpoint gives more. The smallest value −2 being attained twice is consistent: $f(x)+2=x^3-3x+2=(x-1)^2(x+2)\ge0$ on $[-2,3]$, with equality exactly at $x=1$ and $x=-2$.
