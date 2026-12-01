# Problem 1 — Solution

## 1. Problem Statement

Let $A$ be $2\times3$, $B$ be $3\times2$, and $C$ be $2\times2$. State which of $AB$, $BA$, $A+C$, and $AB+C$ are defined and give their dimensions.

## 2. Theoretical Background and Concepts

- **Product.** $XY$ is defined when the number of columns of $X$ equals the number of rows of $Y$. If $X$ is $m\times n$ and $Y$ is $n\times p$, then $XY$ is $m\times p$ (the "outer" dimensions).
- **Sum.** $X+Y$ is defined only when $X$ and $Y$ have exactly the same dimensions; the sum has those dimensions.

## 3. Detailed Step-by-Step Solution

- $AB$: $(2\times\underline{3})(\underline{3}\times2)$. The inner dimensions agree (3 = 3), so $AB$ is defined and is $\boxed{2\times2}$.
- $BA$: $(3\times\underline{2})(\underline{2}\times3)$. The inner dimensions agree (2 = 2), so $BA$ is defined and is $\boxed{3\times3}$.
- $A+C$: $A$ is $2\times3$ and $C$ is $2\times2$. The numbers of columns differ, so $A+C$ is **not defined**.
- $AB+C$: $AB$ is $2\times2$ and $C$ is $2\times2$, so the sum is defined and is $\boxed{2\times2}$.

## 4. Verification and Consistency Checks

Each product was checked by matching the inner dimensions, and each result takes the outer dimensions. The only undefined expression is $A+C$, where the dimensions differ. Note that $AB$ and $BA$ are both defined but have different sizes ($2\times2$ and $3\times3$), so they cannot be equal — a first sign that matrix multiplication is not commutative.
