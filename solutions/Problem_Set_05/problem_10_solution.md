# Problem 10 — Solution

## 1. Problem Statement

Classify the real curve
$$x^2+y^2-2x+4y+k=0$$
according to $k$. Include the degenerate and empty cases.

## 2. Theoretical Background and Concepts

After completing the square, $x^2+y^2+Dx+Ey+F=0$ becomes $(x-h)^2+(y-k_0)^2=R$. The left side is a sum of squares, so it is $\ge0$, and it equals 0 only at the centre. Hence: $R>0$ gives a circle of radius $\sqrt R$; $R=0$ gives a single point (degenerate circle); $R<0$ gives the empty set (no real points).

## 3. Detailed Step-by-Step Solution

$$(x^2-2x)+(y^2+4y)=-k,$$
$$(x-1)^2-1+(y+2)^2-4=-k,$$
$$\boxed{(x-1)^2+(y+2)^2=5-k}.$$
The centre $(1,-2)$ does not depend on $k$.

- $k<5$: $5-k>0$, a **circle** with centre $(1,-2)$ and radius $\sqrt{5-k}$.
- $k=5$: $(x-1)^2+(y+2)^2=0$, a **single point** $(1,-2)$ (degenerate case).
- $k>5$: a sum of squares would have to equal a negative number; **no real points** (empty set).

## 4. Verification and Consistency Checks

- $k=-20$: $5-k=25$, a circle of radius 5; the point $(6,-2)$ gives $36+4-12-8-20=0$ ✓.
- $k=5$: the point $(1,-2)$ gives $1+4-2-8+5=0$ ✓.
- $k=6$: the minimum of $x^2+y^2-2x+4y$ is $-5$ (at the centre), so the left side is at least $-5+6=1>0$ and never vanishes ✓.

The three cases cover all real $k$.
