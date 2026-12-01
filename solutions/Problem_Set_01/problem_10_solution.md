# Problem 10 — Solution

## 1. Problem Statement

Let $A,B$ be $3\times3$ matrices with $\det A=-2$ and $\det B=5$. Find $\det(AB)$ and $\det(2A^T)$. A matrix $C$ is formed from $A$ by swapping two rows and then multiplying one row by $3$; find $\det C$.

## 2. Theoretical Background and Concepts

For $n\times n$ matrices:
- product rule: $\det(AB)=\det A\cdot\det B$;
- transpose: $\det(A^T)=\det A$;
- scaling the whole matrix: $\det(kA)=k^n\det A$ (each of the $n$ rows is multiplied by $k$);
- swapping two rows changes the sign of the determinant;
- multiplying one row by $k$ multiplies the determinant by $k$.

## 3. Detailed Step-by-Step Solution

**Product.**
$$\det(AB)=\det A\det B=(-2)(5)=\boxed{-10}.$$

**Scaled transpose** ($n=3$):
$$\det(2A^T)=2^3\det(A^T)=8\det A=8(-2)=\boxed{-16}.$$

**Row operations.** After the swap: $-\det A=2$. After multiplying one row by 3:
$$\det C=3\cdot2=\boxed{6}.$$

## 4. Verification and Consistency Checks

Test with concrete matrices $A=\operatorname{diag}(-2,1,1)$ and $B=\operatorname{diag}(5,1,1)$, which have the given determinants:
- $AB=\operatorname{diag}(-10,1,1)$, determinant $-10$;
- $2A^T=\operatorname{diag}(-4,2,2)$, determinant $-16$;
- swapping rows 1 and 2 of $A$ and tripling row 1 gives rows $(0,3,0)$, $(-2,0,0)$, $(0,0,1)$, whose determinant is $0-3\cdot(-2)\cdot1=6$.

All three values agree with the general rules. Note also that the order of the two row operations does not matter: both multiply the determinant by a constant factor ($-1$ and $3$).
