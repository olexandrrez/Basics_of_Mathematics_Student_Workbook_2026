# Problem 5 — Solution

## 1. Problem Statement

Use the inverse-matrix method to solve
$$\begin{cases}3x+y=11,\\2x+y=8.\end{cases}$$
Compare your answer with direct subtraction.

## 2. Theoretical Background and Concepts

Write the system as $AX=b$. If $A$ is invertible, multiplying on the left by $A^{-1}$ gives the unique solution
$$X=A^{-1}b.$$
For a $2\times2$ matrix, $A^{-1}=\dfrac1{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$.

## 3. Detailed Step-by-Step Solution

$$A=\begin{pmatrix}3&1\\2&1\end{pmatrix},\quad X=\begin{pmatrix}x\\y\end{pmatrix},\quad b=\begin{pmatrix}11\\8\end{pmatrix},\qquad\det A=3-2=1\neq0.$$
$$A^{-1}=\begin{pmatrix}1&-1\\-2&3\end{pmatrix},\qquad
X=A^{-1}b=\begin{pmatrix}11-8\\-22+24\end{pmatrix}=\begin{pmatrix}3\\2\end{pmatrix}.$$
So $\boxed{(x,y)=(3,2)}$.

**Direct subtraction.** $(3x+y)-(2x+y)=11-8$ gives $x=3$; then $2(3)+y=8$ gives $y=2$.

## 4. Verification and Consistency Checks

Both methods give $(3,2)$. Substitution: $3(3)+2=11$ ✓, $2(3)+2=8$ ✓. Check of the inverse: $AA^{-1}=\begin{pmatrix}3-2&-3+3\\2-2&-2+3\end{pmatrix}=I_2$. (This is the same matrix as in Problem 1, so the same inverse appears.)
