# Problem 10 — Solution

## 1. Problem Statement

A rectangle has perimeter 20 m. Use calculus to determine its largest possible area. State the domain and explain why the extremum is a maximum.

## 2. Theoretical Background and Concepts

An optimisation problem is reduced to one variable using the constraint, then the critical points of the objective function are found from $A'(x)=0$. The second-derivative test ($A''<0$ means local maximum) together with the behaviour at the ends of the domain shows that a critical point is the global maximum.

## 3. Detailed Step-by-Step Solution

Let the side lengths be x and y metres. The perimeter condition is
$$
2x+2y=20\quad\Longrightarrow\quad y=10-x.
$$
The area as a function of one variable:
$$
A(x)=x(10-x)=10x-x^2.
$$

**Domain.** Both sides must be positive: $x>0$ and $10-x>0$, so $x\in(0,10)$.

**Critical point.**
$$
A'(x)=10-2x=0\quad\Longrightarrow\quad x=5,
$$
which lies in $(0,10)$. Then $y=10-5=5$.

**Why it is a maximum.**
- $A''(x)=-2<0$ for every x, so A is concave down on the whole domain and the critical point is a maximum.
- Sign of $A'$: positive on $(0,5)$ (area increasing), negative on $(5,10)$ (area decreasing), so $x=5$ is the global maximum on the domain.
- At the ends, $A(x)\to0$ as $x\to0^+$ or $x\to10^-$ (degenerate rectangles), which is less than the value at the critical point.

**Maximum area.**
$$
A(5)=5\cdot5=\boxed{25\ \text{m}^2},
$$
attained by the square with side 5 m.

## 4. Verification and Consistency Checks

Perimeter: $2\cdot5+2\cdot5=20$ m. Nearby rectangles have less area: $4\times6=24$, $4.5\times5.5=24.75$, $1\times9=9$. Algebraically, $A(x)=25-(x-5)^2\le25$ with equality only at $x=5$, confirming the calculus result independently.
