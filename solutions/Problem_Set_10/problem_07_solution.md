# Problem 7 — Solution

## 1. Problem Statement

Find intervals of concavity and inflection points of $f(x)=x^4-4x^3$.

## 2. Theoretical Background and Concepts

If $f''(x)>0$ on an interval, f is concave up (convex) there; if $f''(x)<0$, f is concave down. An inflection point is a point of the graph where the concavity changes. Candidates are where $f''=0$ or does not exist; a candidate is an inflection point only if $f''$ actually changes sign there.

## 3. Detailed Step-by-Step Solution

The domain is $\mathbb{R}$.
$$
f'(x)=4x^3-12x^2,\qquad f''(x)=12x^2-24x=12x(x-2).
$$
$f''(x)=0$ at $x=0$ and $x=2$.

| interval | $12x$ | $x-2$ | $f''(x)$ | concavity |
|---|---|---|---|---|
| $(-\infty,0)$ | − | − | + | concave up |
| $(0,2)$ | + | − | − | concave down |
| $(2,\infty)$ | + | + | + | concave up |

- Concave up on $(-\infty,0)$ and $(2,\infty)$; concave down on $(0,2)$.
- $f''$ changes sign at both candidates, so both are inflection points:
$$
f(0)=0\;\Rightarrow\;(0,0),\qquad f(2)=16-32=-16\;\Rightarrow\;(2,-16).
$$

## 4. Verification and Consistency Checks

Test values: $f''(-1)=36>0$, $f''(1)=-12<0$, $f''(3)=36>0$, matching the table. At $(0,0)$ we also have $f'(0)=0$: it is a horizontal inflection point (not an extremum), consistent with $f(x)=x^3(x-4)$ changing sign at 0. At $(2,-16)$ the tangent slope is $f'(2)=32-48=-16\neq0$, an ordinary inflection point.
