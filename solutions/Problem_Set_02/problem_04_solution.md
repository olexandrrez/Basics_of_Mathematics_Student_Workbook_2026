# Problem 4 — Solution

## 1. Problem Statement

Solve by Gaussian elimination
$$\begin{cases}x+y+z=4,\\2x-y+z=8,\\x+2y-z=-3.\end{cases}$$
Then independently compute $z$ using Cramer's rule on the $3\times3$ coefficient matrix.

## 2. Theoretical Background and Concepts

**Gaussian elimination** uses elementary row operations on the augmented matrix — swapping rows, multiplying a row by a nonzero number, adding a multiple of one row to another — to reach row-echelon form, without changing the solution set. Back-substitution then gives the unknowns.

**Cramer's rule** (valid when $\Delta=\det A\neq0$): $z=\Delta_z/\Delta$, where $\Delta_z$ is $\det A$ with the third column replaced by the constants.

## 3. Detailed Step-by-Step Solution

**Elimination.**
$$\left[\begin{array}{rrr|r}1&1&1&4\\2&-1&1&8\\1&2&-1&-3\end{array}\right]\xrightarrow{R_2-2R_1,\ R_3-R_1}
\left[\begin{array}{rrr|r}1&1&1&4\\0&-3&-1&0\\0&1&-2&-7\end{array}\right].$$
Swap $R_2$ and $R_3$, then eliminate below the second pivot:
$$\left[\begin{array}{rrr|r}1&1&1&4\\0&1&-2&-7\\0&-3&-1&0\end{array}\right]\xrightarrow{R_3+3R_2}
\left[\begin{array}{rrr|r}1&1&1&4\\0&1&-2&-7\\0&0&-7&-21\end{array}\right].$$

**Back-substitution.** $-7z=-21\Rightarrow z=3$; $y-2(3)=-7\Rightarrow y=-1$; $x+(-1)+3=4\Rightarrow x=2$.

$$\boxed{(x,y,z)=(2,-1,3)}$$

**Cramer's rule for $z$.**
$$\Delta=\begin{vmatrix}1&1&1\\2&-1&1\\1&2&-1\end{vmatrix}=1(1-2)-1(-2-1)+1(4+1)=-1+3+5=7,$$
$$\Delta_z=\begin{vmatrix}1&1&4\\2&-1&8\\1&2&-3\end{vmatrix}=1(3-16)-1(-6-8)+4(4+1)=-13+14+20=21.$$
Since $\Delta\ne0$, $z=\Delta_z/\Delta=21/7=3$.

## 4. Verification and Consistency Checks

Both methods give $z=3$. Substitution of $(2,-1,3)$:
$2-1+3=4$ ✓, $4+1+3=8$ ✓, $2-2-3=-3$ ✓.
The echelon form also confirms $\Delta$: the row swap changes the sign and the pivots are $1,1,-7$, so $\Delta=-(1\cdot1\cdot(-7))=7$.
