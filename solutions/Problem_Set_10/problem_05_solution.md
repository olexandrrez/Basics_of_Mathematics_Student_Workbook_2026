# Problem 5 — Solution

## 1. Problem Statement

Find intervals of increase/decrease and local extrema of $f(x)=x^3-3x^2$. Justify the classification using the derivative sign.

## 2. Theoretical Background and Concepts

If $f'(x)>0$ on an interval, f is increasing there; if $f'(x)<0$, f is decreasing. Critical points are where $f'(x)=0$ (or $f'$ does not exist). First-derivative test: if $f'$ changes from + to − at a critical point, it is a local maximum; from − to +, a local minimum; no sign change means no extremum.

## 3. Detailed Step-by-Step Solution

The domain is $\mathbb{R}$. Differentiate and factor:
$$
f'(x)=3x^2-6x=3x(x-2).
$$
Critical points: $x=0$ and $x=2$.

Sign table:

| interval | $3x$ | $x-2$ | $f'(x)$ | f |
|---|---|---|---|---|
| $(-\infty,0)$ | − | − | + | increasing |
| $(0,2)$ | + | − | − | decreasing |
| $(2,\infty)$ | + | + | + | increasing |

- f is **increasing** on $(-\infty,0]$ and on $[2,\infty)$, and **decreasing** on $[0,2]$.
- At $x=0$, $f'$ changes from + to −: **local maximum** $f(0)=0$.
- At $x=2$, $f'$ changes from − to +: **local minimum** $f(2)=8-12=-4$.

## 4. Verification and Consistency Checks

Second-derivative check: $f''(x)=6x-6$, so $f''(0)=-6<0$ (concave down, maximum) and $f''(2)=6>0$ (concave up, minimum), agreeing with the sign table. Sample values are consistent: $f(-1)=-4<f(0)=0$, $f(1)=-2$ lies between $f(0)$ and $f(2)$, and $f(3)=0>f(2)=-4$. Writing $f(x)=x^2(x-3)$ also shows the graph touches the x-axis at the local maximum $(0,0)$.
