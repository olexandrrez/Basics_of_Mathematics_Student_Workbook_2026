# Problem 9 — Solution

## 1. Problem Statement

Solve the rectangular system
$$\begin{cases}x+y=3,\\2x-y=0,\\3x=3.\end{cases}$$
Explain why three equations in two unknowns need not be inconsistent.

## 2. Theoretical Background and Concepts

A system with more equations than unknowns (overdetermined) is consistent exactly when $\operatorname{rank}A=\operatorname{rank}[A|b]$ (Kronecker–Capelli theorem). If this common rank equals the number of unknowns, the solution is unique. Geometrically, each equation is a line in the plane; the system is consistent when all lines pass through a common point.

## 3. Detailed Step-by-Step Solution

From the third equation, $x=1$. Substituting into the second: $2-y=0$, so $y=2$. The first equation is then satisfied: $1+2=3$.

$$\boxed{(x,y)=(1,2)}$$

**Why it need not be inconsistent.** Only two independent conditions are needed to fix two unknowns. The third equation is not independent of the others here — it is a linear combination of them: $(x+y)+(2x-y)=3x$ and $3+0=3$. So it adds no new restriction, and the three lines are concurrent at $(1,2)$. A system with three equations would be inconsistent only if the third line missed the intersection point of the other two.

## 4. Verification and Consistency Checks

Substitution: $1+2=3$ ✓, $2-2=0$ ✓, $3\cdot1=3$ ✓. Ranks: $A=\begin{pmatrix}1&1\\2&-1\\3&0\end{pmatrix}$ has rank 2, and since row 3 = row 1 + row 2 also in the augmented matrix, $\operatorname{rank}[A|b]=2$. Equal ranks equal to the number of unknowns confirm a unique solution.
